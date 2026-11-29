# Password-Reset Email Parameter Variant Generator

Generates text variants of common HTTP parameter pollution (HPP), separator,
and CRLF-injection payloads for testing password-reset / email-parameter
endpoints — e.g. checking whether a reset email can be redirected to an
attacker-controlled address via a secondary `email` value, a Bcc header
injection, or a malformed parameter.

**This script only prints strings — it does not send any requests.**
Use it only against targets you are authorized to test (your own lab, a
scoped bug bounty, or a pentest engagement with written authorization).

## Usage

```bash
python3 gen_email_variants.py <victim_email> <attacker_email> [options]
```

| Argument | Description |
|----------|-------------|
| `victim_email` | The real / target account's email |
| `attacker_email` | Your second test account's email |
| `-o`, `--output` | Save the raw payload list to a file (for Intruder import) |

## Examples

Print all variants to the terminal:
```bash
python3 gen_email_variants.py victim@test.com attacker@test.com
```

Save the raw payload list to a file for Burp Intruder:
```bash
python3 gen_email_variants.py victim@test.com attacker@test.com -o payloads.txt
```

## Output categories

- **HPP (HTTP Parameter Pollution)** — duplicate `email` params, encoded `&`, `;` separator, array syntax (`email[]=`)
- **Separator confusion** — comma, encoded space, pipe between the two addresses
- **CRLF injection** — `%0d%0a`, `%0a`, `%0d`, and literal `\r\n` / `\r` / `\n` variants appending a `Bcc:` header, to test whether the mail layer is vulnerable to header injection
- **JSON payloads** — duplicate key and array-value variants, for JSON-body reset endpoints
- **Malformed address edge cases** — local-part only, missing TLD

## How to use with Burp

1. Send the password-reset request to Intruder or Repeater.
2. For HPP/separator variants, replace the `email=victim@test.com` value (or the whole parameter) with `§...§` and paste the raw list as a Simple List payload.
3. For CRLF variants, check the response **and** check whether the reset email actually arrives at the attacker's inbox — the HTTP response alone often won't show the header injection succeeded.
4. For JSON variants, swap the request body's Content-Type to `application/json` and target the body instead of the query string.
5. Compare results against a clean baseline request (victim email only) to spot behavior differences — e.g. a 200 response that also delivers to `attacker@test.com`.

## Disclaimer

For authorized security testing only. You are responsible for ensuring you
have permission to test the target before using this tool.
# password-reset