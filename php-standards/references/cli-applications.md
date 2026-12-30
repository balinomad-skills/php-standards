# CLI Applications

This file owns universal PHP CLI application guidance for command entrypoints, argument parsing, exit codes, standard streams, graceful signal shutdown, and testable command structure. For configuration precedence, see `references/configuration.md`. For exceptions and `finally` cleanup, see `references/error-handling.md`. For log output configuration, correlation IDs, and command spans, see `references/observability.md`. For capability checks, `pcntl` availability, line endings, and operating-system differences, see `references/portability.md`. For untrusted input, shell execution, file paths, and secrets, see `references/security.md`. For JSON and character encoding, see `references/encoding.md`. For test structure and doubles, see `references/testing.md`. For package recommendations and evaluation, see `references/toolchain.md` and `references/packages.md`. For framework-specific console command APIs and testers, see the active framework file under `references/frameworks/`.

## Command entrypoints and argument parsing

- Keep the executable entrypoint thin. Bootstrap autoloading and configuration, construct the command or console application, and exit with the integer code it returns.
- Use the active framework console component or `symfony/console` recommended in `references/toolchain.md` when a command accepts options, subcommands, help, or validation. Evaluate package changes through `references/packages.md`.
- For a script that accepts only fixed positional arguments, read `$argv` directly and validate the argument count and values before any side effect. `$argv[0]` is the script name.
- Validate all arguments and options before any side effect. Reject unknown, missing, or invalid options with exit code 2 and a usage synopsis on stderr. Write help and version output to stdout with exit code 0.
- Support the `--` terminator so values that start with `-` can be passed as operands. Do not abbreviate long options.
- Do not use `getopt()` for strict option validation or subcommands. PHP stops parsing at the first non-option, discards later options, and does not report unknown options.
- Treat command-line arguments as untrusted input. Follow `references/security.md` for shell execution, file paths, database input, and secrets. Do not interpolate arguments into shell command strings.

```php
<?php

declare(strict_types=1);

/**
 * @param list<string> $argv
 */
function parseCliArguments(array $argv): string
{
    $operands = array_slice($argv, 1);

    if (count($operands) !== 1 || $operands[0] === '') {
        throw new \InvalidArgumentException("Usage: app <path>\n");
    }

    return $operands[0];
}

try {
    $path = parseCliArguments($argv);
} catch (\InvalidArgumentException $exception) {
    fwrite(STDERR, $exception->getMessage());
    exit(2);
}

fwrite(STDOUT, "Exporting {$path}.\n");
```

## Exit codes

- Use 0 for success. Use 1 for general runtime failure. Use 2 for command-line usage error. Use named constants for application-specific codes beyond these values.
- Return integer codes in the range 0 to 254. Do not use 255; PHP reserves it.
- Never pass a string to `exit()` or `die()`. A string prints the text and exits with code 0.
- Return an integer from command code and call `exit()` only at the top-level executable boundary. Do not call `exit()` inside commands, services, or domain code because `finally` blocks do not run after `exit()`.
- On PHP 8.4 and later, `exit()` and `die()` are proper functions: normal type juggling and `strict_types` apply, invalid values throw `TypeError`, and named arguments and variable functions work. Pass an integer exit code or string message, not arrays or resources. Example: `exit(status: 2)` and `$exit = 'exit'; $exit(2);` work on PHP 8.4 and later; PHP 8.1-8.3 treat `exit()` as a language construct and reject named arguments and variable functions.
- On PHP 8.4 and later, calling parameterless `exit()` inside a shutdown function or object destructor resets the exit code to 0. Do not call `exit()` there; return normally and let the top-level entrypoint set the exit code.
- Run cleanup in `finally` blocks. Let the top-level CLI entrypoint catch uncaught failures, write diagnostics to stderr, and return exit code 1. Follow `references/error-handling.md` for exception chaining and cleanup and `references/observability.md` for logging.

```php
<?php

declare(strict_types=1);

function runCommand(): int
{
    $handle = fopen('php://temp', 'w+');
    if ($handle === false) {
        return 1;
    }

    try {
        if (fwrite($handle, "result\n") === false) {
            return 1;
        }

        return 0;
    } finally {
        fclose($handle);
    }
}

exit(runCommand());
```

## Standard streams

- Write command results and data intended for pipelines or redirection to stdout. Write diagnostics, progress, prompts, and usage errors to stderr.
- Use `fwrite(STDOUT, ...)` and `fwrite(STDERR, ...)` for stream output. Do not close `STDIN`, `STDOUT`, or `STDERR`; PHP closes them at process shutdown.
- Never write log records or diagnostics to stdout. For log levels, format, destination, and correlation IDs, follow `references/observability.md`.
- Prompt for interactive input only when stdin is a terminal. Check `stream_isatty(STDIN)` and handle EOF from `fgets()` or `stream_get_contents()` instead of blocking in non-interactive runs.
- Follow `references/encoding.md` for JSON and character encoding. Follow `references/portability.md` for line endings and platform differences.

```php
<?php

declare(strict_types=1);

fwrite(STDOUT, "result\n");
fwrite(STDERR, "Processed 1 item.\n");

if (stream_isatty(STDIN)) {
    fwrite(STDERR, 'Continue? [y/N] ');
    $answer = fgets(STDIN);
    if ($answer === false) {
        fwrite(STDERR, "No input received.\n");
    }
}
```

## Signal handling

- Use signal handling only for command lifecycle shutdown in long-running commands. Short commands can rely on normal termination unless they must release resources gracefully.
- Handle `SIGINT` and `SIGTERM` when the signal capability is available. Follow `references/portability.md` for availability and platform behavior.
- Enable asynchronous signal dispatch with `pcntl_async_signals(true)` and install handlers with `pcntl_signal()`.
- Keep the handler minimal. Set a stop flag; do not perform cleanup, write output, or call `exit()` inside the handler. Exit the loop, run cleanup in `finally`, and return a non-zero code when work is interrupted.
- Do not treat signals as available on every platform; follow `references/portability.md` for platform support. `SIGKILL` cannot be caught or handled.

```php
<?php

declare(strict_types=1);

final class GracefulCommand
{
    private bool $stopping = false;

    public function requestStop(int $signal): void
    {
        if ($signal === SIGINT || $signal === SIGTERM) {
            $this->stopping = true;
        }
    }

    public function isStopping(): bool
    {
        return $this->stopping;
    }

    public function run(int $batches): int
    {
        if (!function_exists('pcntl_async_signals') || !function_exists('pcntl_signal')) {
            throw new \RuntimeException('Signal handling is unavailable.');
        }

        pcntl_async_signals(true);
        if (!pcntl_signal(SIGINT, [$this, 'requestStop']) || !pcntl_signal(SIGTERM, [$this, 'requestStop'])) {
            throw new \RuntimeException('Cannot install signal handlers.');
        }

        try {
            for ($batch = 0; $batch < $batches; $batch++) {
                if ($this->stopping) {
                    break;
                }

                usleep(100_000);
            }
        } finally {
            // Release locks and close resources.
        }

        return $this->isStopping() ? 1 : 0;
    }
}
```

## Testable command structure

- Keep the executable entrypoint, argument parsing, command class, and business services separate. The entrypoint constructs dependencies and calls the command; the command returns an integer exit code.
- Inject typed input and output abstractions or the framework console input/output interfaces into the command. Do not read globals or write directly to `STDOUT`, `STDERR`, or `STDIN` in domain code.
- Put parsing and validation in a testable function or command input layer. Test success, usage error, and runtime failure paths.
- Test stdout and stderr separately, stdin EOF and interactive behavior, and the signal stop flag. Use framework console testers where the framework provides them. Follow `references/testing.md` for PHPUnit structure, doubles, and assertions.

```php
<?php

declare(strict_types=1);

namespace App\Cli;

interface Output
{
    public function write(string $message): void;
}

final class ExportCommand
{
    public function __construct(private readonly Output $output) {}

    public function run(string $path): int
    {
        if ($path === '') {
            $this->output->write("Usage: export <path>\n");

            return 2;
        }

        $this->output->write("Exported {$path}.\n");

        return 0;
    }
}
```

```php
<?php

declare(strict_types=1);

namespace Tests\Cli;

use App\Cli\ExportCommand;
use App\Cli\Output;
use PHPUnit\Framework\TestCase;

final class ExportCommandTest extends TestCase
{
    public function testItReturnsUsageErrorWhenPathIsEmpty(): void
    {
        $output = new class implements Output {
            /** @var list<string> */
            public array $messages = [];

            public function write(string $message): void
            {
                $this->messages[] = $message;
            }
        };

        $command = new ExportCommand($output);

        $exitCode = $command->run('');

        $this->assertSame(2, $exitCode);
        $this->assertSame(["Usage: export <path>\n"], $output->messages);
    }
}
```

## Common mistakes

| Mistake                                         | Fix                                                                                              |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| Using `getopt()` for strict validation          | Use a console component or `symfony/console`, or validate fixed positional arguments explicitly. |
| Passing a string to `exit()`                    | Write the diagnostic to stderr and pass an integer exit code.                                    |
| Calling `exit()` inside a command or `try`      | Return an integer to the top-level entrypoint and run cleanup in `finally`.                      |
| Writing logs or progress to stdout              | Write data to stdout and diagnostics to stderr; see `references/observability.md`.               |
| Closing `STDIN`, `STDOUT`, or `STDERR`          | Leave standard streams open; PHP closes them at process shutdown.                                |
| Prompting on stdin in a pipeline or cron job    | Check `stream_isatty(STDIN)` and handle EOF.                                                     |
| Calling `pcntl_*` without an availability check | Follow `references/portability.md` and provide a fallback or clear failure.                      |
| Returning 0 after interrupted work              | Return a non-zero code after cleanup when a stop signal interrupts the command.                  |
