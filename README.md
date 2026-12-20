# slug

Generate a readable URL label from a title in [Fledge](https://github.com/chromealex/fledge).
The package uses the built-in Unicode module and requests no capabilities.

Install with `fledge add slug` or pin the source with
`fledge add https://github.com/chromealex/fledge-slug.git@v0.1.0`.

```fdg
use slug

fn main() {
    print(slug.make("Привет, Мир! 2026"))
}
```

This prints `привет-мир-2026`. The function lowercases and normalizes to NFC.
It keeps Unicode letters and decimal digits. Other characters separate words.
Runs of separators become one hyphen. Leading and trailing separators disappear.
Combining marks that remain after normalization also count as separators.

A title with no letters or digits produces an empty string. Different titles may
produce the same label. Choose a fallback and handle collisions in your application.
Percent-encode the label when building a URL that requires ASCII.

Run `fledge test slug.fdg` to check the package. MIT license.
