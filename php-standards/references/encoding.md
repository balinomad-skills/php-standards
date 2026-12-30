# JSON and Encoding

This file owns universal PHP JSON handling and character encoding rules. It covers JSON encoding and decoding, error handling, depth limits, UTF-8, numbers, dates, streaming payloads, and JSON boundaries. For exception handling, see `references/error-handling.md`. For package recommendations and evaluation, see `references/toolchain.md` and `references/packages.md`. For secret redaction, see `references/configuration.md` and `references/security.md`. For PHP serialization methods, untrusted deserialization, deprecated encoding functions, and date parsing, see `references/pitfalls.md`. For enum types, see `references/types.md`. For framework-specific JSON APIs, see the active framework file under `references/frameworks/`.

## JSON encoding and decoding

- Pass `JSON_THROW_ON_ERROR` to every `json_encode()` and `json_decode()` call. Example: `json_decode($payload, true, 64, JSON_THROW_ON_ERROR)`.
- Catch `JsonException` at the JSON boundary. Example: catch it in the HTTP action or message handler that receives the payload, not inside a domain service.
- When code wraps `JsonException`, pass the caught exception as `previous`. Example: `throw new \InvalidArgumentException('Invalid JSON payload.', previous: $exception);`.
- Validate the decoded shape after decoding. Check required fields, value types, allowed values, and unknown fields. Example: reject a payload when `is_array($data)` is false or when a required string field is missing.
- On PHP 8.3 and later, use `json_validate()` only when the decoded value is unused. Example: `json_validate($payload)` for a syntax-only check before storing a document.
- Do not call `json_validate()` immediately before `json_decode()`. Example: `json_validate($payload); json_decode($payload, true, 64, JSON_THROW_ON_ERROR);` parses the input twice.
- Do not enable `JSON_PARTIAL_OUTPUT_ON_ERROR` as a validation substitute. It takes precedence over `JSON_THROW_ON_ERROR` and replaces unencodable values with placeholders. Example: reject `json_encode($data, JSON_PARTIAL_OUTPUT_ON_ERROR | JSON_THROW_ON_ERROR)`.

```php
<?php

declare(strict_types=1);

try {
    $data = json_decode($payload, true, 64, JSON_THROW_ON_ERROR);
} catch (\JsonException $exception) {
    throw new \InvalidArgumentException('Invalid JSON payload.', previous: $exception);
}

if (! is_array($data) || ! isset($data['id']) || ! is_string($data['id'])) {
    throw new \InvalidArgumentException('Payload must contain a string id.');
}

$json = json_encode(['id' => $data['id']], JSON_THROW_ON_ERROR);
```

## Depth limits

- Set `depth` explicitly on `json_encode()` and `json_decode()` to the maximum nesting allowed by the payload contract. Example: use `64` for a contract whose deepest allowed object has four levels.
- Do not raise `depth` to accept a payload that violates the contract. Example: reject a payload that fails at `64` instead of retrying it at `512`.
- Use the same `depth` for `json_validate()` and `json_decode()` on the same payload. Example: pass `64` to both calls.
- Document `JsonException` with `JSON_ERROR_DEPTH` for payloads above the depth limit. Example: catch `JsonException` and check `$exception->getCode() === JSON_ERROR_DEPTH` when the response must distinguish nesting errors.
- Validate configured depth values before JSON calls. An out-of-range `depth` throws `ValueError`, not `JsonException`. Example: `json_decode('{}', true, 0, JSON_THROW_ON_ERROR)` throws `ValueError`.

## UTF-8 and Unicode

- Treat PHP strings as byte sequences and JSON text as UTF-8. Example: `strlen('é') === 2`, while `mb_strlen('é', 'UTF-8') === 1`.
- Convert external input at the JSON boundary with an explicit source encoding. Do not guess untrusted source encoding. Example: `mb_convert_encoding($value, 'UTF-8', 'ISO-8859-1')` when the contract declares ISO-8859-1.
- Validate untrusted strings as UTF-8 before use. Example: `mb_check_encoding($value, 'UTF-8')` when `ext-mbstring` is installed, or `preg_match('//u', $value) === 1` with core PCRE.
- Declare and install extensions used for encoding conversion through `references/packages.md`. Example: require `ext-mbstring` when the code calls `mb_check_encoding()` or `mb_convert_encoding()`.
- Document `JSON_UNESCAPED_UNICODE` and control-character escaping. Example: `json_encode(['name' => 'München'], JSON_THROW_ON_ERROR)` escapes non-ASCII text, while `JSON_UNESCAPED_UNICODE` emits literal UTF-8; U+0000 through U+001F remain escaped.
- Limit `JSON_INVALID_UTF8_SUBSTITUTE` and `JSON_INVALID_UTF8_IGNORE` to contracts that permit data loss. Example: `JSON_INVALID_UTF8_SUBSTITUTE` replaces malformed bytes with U+FFFD, and `JSON_INVALID_UTF8_IGNORE` drops them.
- Use `mb_strlen()` and `mb_substr()` with an explicit encoding for character counts and offsets. Example: use `mb_substr($name, 0, 10, 'UTF-8')`, not `substr($name, 0, 10)`, for a character limit; `strlen()`, `substr()`, and string offsets use bytes.
- On PHP 8.3 and later, use `mb_str_pad()` with an explicit encoding for multibyte padding. On PHP 8.2 and earlier, compute padding by code point count or use a tested helper. Example: `mb_str_pad('é', 3, '-', STR_PAD_RIGHT, 'UTF-8')` returns `'é--'`.
- On PHP 8.4 and later, use `mb_trim()`, `mb_ltrim()`, `mb_rtrim()`, `mb_ucfirst()`, and `mb_lcfirst()` with an explicit encoding for multibyte whitespace and case operations. On PHP 8.3 and earlier, use PCRE with the `u` modifier or `mb_convert_case()`/`mb_substr()` helpers as appropriate. Example: `mb_ucfirst('élan', 'UTF-8')` returns `'Élan'`, and `mb_trim(" \u{00A0}é ", null, 'UTF-8')` returns `'é'`.
- Since PHP 8.2, `strtolower()`, `strtoupper()`, `ucfirst()`, `lcfirst()`, and related core case functions perform ASCII-only case conversion and are not locale-sensitive. Use `mb_strtolower()` or `mb_convert_case()` with an explicit encoding for Unicode text. Example: `strtolower('É')` leaves `'É'` unchanged, while `mb_strtolower('É', 'UTF-8')` returns `'é'`.

## Numbers

- Document integer and float decoding and `JSON_BIGINT_AS_STRING` for integers outside the PHP integer range. Example: `json_decode('{"id":12345678901234567890}', false, 64, JSON_BIGINT_AS_STRING | JSON_THROW_ON_ERROR)` returns `id` as a string.
- Require JSON strings for identifiers, monetary amounts, and exact decimals that the consumer cannot represent exactly. Example: `json_encode(['id' => (string) $id, 'amount' => '19.99'], JSON_THROW_ON_ERROR)`.
- Require `JSON_PRESERVE_ZERO_FRACTION` when `1.0` must remain a float literal. Example: `json_encode(1.0, JSON_PRESERVE_ZERO_FRACTION | JSON_THROW_ON_ERROR)` returns `1.0`, while the default returns `1`.
- Prohibit `JSON_NUMERIC_CHECK`. Example: `json_encode(['zip' => '01234'], JSON_NUMERIC_CHECK | JSON_THROW_ON_ERROR)` produces `{"zip":1234}` and loses the leading zero.
- Reject `NAN` and `INF` during validation. Example: `json_encode(['total' => NAN], JSON_THROW_ON_ERROR)` throws `JsonException`.
- On PHP 8.4 and later, use `RoundingMode` enum cases with `round()` and BCMath for explicit rounding behavior. On PHP 8.3 and earlier, use the `PHP_ROUND_*` constants. Example: `round(2.5, 0, RoundingMode::HalfOdd)` returns `3.0`.
- On PHP 8.4 and later, use `fpow()` for IEEE 754 power semantics and to avoid the deprecated `0 ** negative` and `pow(0, negative)` behavior. Guard zero and negative exponents on PHP 8.3 and earlier. Example: `fpow(0, -3)` returns `INF`, while `pow(0, -3)` emits `E_DEPRECATED` on 8.4-8.6.

## Dates and times

- Do not use default `DateTimeInterface` JSON output as an API format. Example: `json_encode(new DateTimeImmutable('2026-12-28T12:00:00+00:00'), JSON_THROW_ON_ERROR)` emits PHP-specific date and timezone fields.
- Require RFC 3339 strings with an explicit offset or `Z` for instants and `Y-m-d` for calendar dates. Example: `2026-12-28T12:00:00+00:00` or `2026-12-28`.
- Use one explicit format per contract field and convert timezones at the JSON boundary. Example: convert an instant to UTC with `setTimezone(new DateTimeZone('UTC'))` before formatting.
- Require an explicit offset or `Z` for an instant and reject a local date-time string without a zone. Example: reject `2026-12-28T12:00:00` when the field represents an instant.
- Parse date strings with an explicit format and check the parse result. Example: `DateTimeImmutable::createFromFormat('Y-m-d', $value)` after checking the value and expecting `false` on failure. For date parsing pitfalls, see `references/pitfalls.md`.
- Define units and range when using Unix timestamps. Example: document `created_at` as Unix seconds or milliseconds before encoding `$createdAt->getTimestamp()`.

```php
<?php

declare(strict_types=1);

final class Event
{
    public function __construct(
        public readonly string $id,
        public readonly \DateTimeImmutable $occurredAt,
    ) {}

    /** @return array{id: string, occurred_at: string} */
    public function toJsonArray(): array
    {
        return [
            'id' => $this->id,
            'occurred_at' => $this->occurredAt
                ->setTimezone(new \DateTimeZone('UTC'))
                ->format(\DateTimeInterface::ATOM),
        ];
    }
}
```

## Streaming payloads

- Treat `json_encode()` and `json_decode()` as complete in-memory operations. Example: `json_decode($body, true, 64, JSON_THROW_ON_ERROR)` needs the complete string and builds the full PHP structure.
- Set a configured maximum request body size before JSON decoding. Example: reject a body when `strlen($body) > $maxBodyBytes` before calling `json_decode()`.
- Paginate or chunk database and service results so no JSON payload is unbounded. Example: use `chunkById(500, ...)` or pagination and emit bounded pages.
- Prefer newline-delimited JSON (NDJSON) for record streams when the contract allows it. Example: encode each record with `json_encode($record, JSON_THROW_ON_ERROR) . "\n"`.
- Set a configured maximum NDJSON record size. Example: read with a bounded line length and throw when a record exceeds `$maxRecordBytes`.
- Process each NDJSON record independently. Example: decode one line with `json_decode($line, true, 64, JSON_THROW_ON_ERROR)` and yield it before reading the next line.
- For one JSON document above the configured memory limit, require a streaming parser or encoder selected through `references/packages.md`. Example: use a streaming parser selected through `references/packages.md` for a multi-gigabyte document instead of reading the full file into a string.
- Do not parse JSON with `explode()`, regular expressions, or manual string slicing. Example: do not extract `{"id":1}` with `explode(':', $json)`.
- Use a streaming encoder when output must remain one JSON array. Example: write the opening `[`, encode records incrementally with separators, and write the closing `]`.

## JSON boundaries and DTOs

- Use explicit request and response boundary objects with contract-only fields, such as DTOs or framework resource classes. Example: `final class UserResponse { public function __construct(public readonly int $id, public readonly string $email) {} }`.
- Document public-property encoding and use `JsonSerializable`, serializer metadata, or explicit boundary-object fields for contract control. Example: a DTO with public fields is encoded directly, while a class with a secret public property would leak it unless it controls serialization.
- Cross-reference `references/configuration.md` and `references/security.md` for secret redaction, and do not include secrets or internal fields in JSON payloads. Example: return `['id' => $this->id]` and omit password hashes, tokens, and internal flags.
- Require backed enums for JSON values and cross-reference `references/types.md`. Example: `enum Status: string { case Active = 'active'; }` encodes as `"active"`; a non-backed enum throws `JsonException` with `JSON_THROW_ON_ERROR`.
- Document `associative` values and the object and array round-trip changes. Example: `json_encode(json_decode('{}', true), JSON_THROW_ON_ERROR)` returns `[]`, and decoding `{"0":"a"}` as an array then re-encoding it returns `["a"]`; object mode preserves `{}` and `{"0":"a"}`.
- Require an explicit unknown-field policy. Example: reject a key that is not in the contract, or ignore it only when the contract defines forward compatibility.
- Restrict PHP serialization to trusted internal data and cross-reference `references/pitfalls.md`. Example: use `json_decode()` for request data and `unserialize()` only for trusted internal data.

## Framework integration

Follow the active framework file for framework-specific JSON APIs and conventions:

- `references/frameworks/laravel.md`
- `references/frameworks/symfony.md`
- `references/frameworks/codeigniter.md`

## Common JSON and encoding mistakes

| Mistake                                                                                    | Fix                                                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| Checking `json_last_error()` instead of handling exceptions                                | Pass `JSON_THROW_ON_ERROR` and catch `JsonException` at the JSON boundary.                                         |
| Decoding with an arbitrary or missing depth limit                                          | Set an explicit depth limit that matches the payload contract and reject deeper payloads.                          |
| Using `JSON_NUMERIC_CHECK` to coerce API values                                            | Define field types in boundary objects and cast explicitly before encoding.                                        |
| Decoding large IDs or exact decimals as floats                                             | Use `JSON_BIGINT_AS_STRING` or encode the value as a JSON string and parse it into an exact type.                  |
| Encoding `DateTimeInterface` objects directly                                              | Map dates to explicit RFC 3339 or `Y-m-d` strings in the DTO.                                                      |
| Decoding an unbounded request body or result set                                           | Bound request size, paginate results, and use NDJSON or a streaming parser or encoder for record streams.          |
| Decoding objects to arrays and re-encoding them                                            | Use object mode or typed DTOs when object and array shape must survive a round trip.                               |
| Returning entities, models, or public object properties                                    | Map explicit boundary-object fields or implement `JsonSerializable` with only contract fields.                     |
| Ignoring malformed UTF-8 with `JSON_INVALID_UTF8_IGNORE` or `JSON_INVALID_UTF8_SUBSTITUTE` | Validate and convert input with an explicit encoding; accept lossy flags only when the contract permits data loss. |
| Calling `json_validate()` immediately before `json_decode()`                               | Decode once with `JSON_THROW_ON_ERROR`; use `json_validate()` only when the decoded value is not needed.           |
| Building large JSON arrays by string concatenation                                         | Use a streaming encoder or NDJSON so separators and escaping remain valid.                                         |
| Calling `json_decode()` without checking malformed input                                   | Catch `JsonException` from `json_decode(..., JSON_THROW_ON_ERROR)` and return a validation error at the boundary.  |
