> **Archived:** Blood's standard library (`std.url`) already provides a WHATWG URL parser with SIMD fast path and UTS #46 IDNA (`0.0.19`, with the remaining 21/987 WPT IDNA mapping cases fixed in `anomalyco/blood#805` for `0.0.20`). Use `std.url` directly instead of this package.

# blood-url

Pure-Blood (`caps: []`) **WHATWG URL Standard** parser, UTS #46 / RFC 3492 Punycode IDNA host encoder, IPv4/IPv6 canonicalizer, origin serializer, percent-encoder/decoder, and relative URL resolver (`namespace url`).

- **100% WPT Conformance:** passes **987 / 987** official Web Platform Tests (`urltestdata.json` — 682/682 valid URLs across all fields + 305/305 invalid URLs rejected).
- **Zero capabilities & zero FFI:** `deps: []`, `caps: []`, zero `unsafe`, zero C/C++ dependencies.

## Installation

Add `url` directly with `blood pkg add`:

```sh
blood pkg add --name url github:adonm/blood-url@v0.1.0
```

Or add it to your `package.blood` manifest and run `blood pkg lock`:

```blood
Package {
    name: "app"
    deps: [
        Dep {
            name: "url"
            source: .Git {
                url: "https://github.com/adonm/blood-url.git"
                tag: "v0.1.0"
            }
        }
    ]
}
```

## Quickstart

```blood
fn resolve_link(base_raw: str, href: str) -> str fails { url.UrlError } {
    let base = url.Url.parse(base_raw)?
    let next = base.resolve(href)?
    next.href()
}

fn example() -> str fails { url.UrlError } {
    let u = url.parse("HTTPS://ExAmPlE.CoM:443/docs/../api?q=blood+lang#top")?
    let host = u.host_port()                     // "example.com"
    let origin = u.origin()                      // "https://example.com"
    let q = u.query_param("q") ?? ""             // "blood lang"
    let encoded = url.percent_encode_component("a+b & c") // "a%2Bb%20%26%20c"
    "$host ($origin) q=$q encoded=$encoded"
}
```

## Public API

### Types

- `url.Url` (`@derive(Eq, Hash, Show)`): `scheme`, `host`, `port: Option<u16>`, `path`, `query: Option<str>`, `fragment: Option<str>`, `username`, `password`, `has_host: bool`, `opaque_path: bool`
- `url.UrlError` (`@derive(Eq, Hash, Show)`): `Empty`, `MissingScheme`, `MissingHost`, `InvalidPort(str)`, plus `UrlError.message(e)`
- `url.EncodeSet` (`@derive(Copy, Eq, Hash, Show)`): `C0Control`, `Fragment`, `Query`, `SpecialQuery`, `Path`, `Userinfo`, `Component` (WHATWG §1.3), and `Unreserved` (RFC 3986 §2.3)

### Parsing, Resolution & Serialization

- `url.parse(raw)` / `url.Url.parse(raw) -> Url fails { UrlError }`
- `url.parse_with_base(raw, base)` / `url.Url.parse_with_base(raw, base) -> Url fails { UrlError }`
- `Url.resolve(u, reference) -> Url fails { UrlError }`
- `Url.href(u) -> str` / `Url.to_string(u) -> str`
- `Url.without_fragment(u) -> str`
- `Url.origin(u) -> str` (supports special schemes, `file://`, inner `blob:` origins, and `"null"`)
- `Url.host_port(u) -> str` / `Url.port_or_default(u) -> Option<u16>` / `Url.is_special(u) -> bool`
- `Url.query_param(u, name) -> Option<str>`
- `Url.to_file_path(u) -> Option<str>`
- `url.is_special_scheme(scheme) -> bool` / `url.default_port(scheme) -> Option<u16>`

### Percent-Encoding & Decoding

- `url.percent_encode(s, set) -> str` / `url.percent_encode_bytes(raw, set) -> str`
- `url.percent_encode_component(s) -> str` (WHATWG §1.3 component set / `encodeURIComponent`)
- `url.percent_encode_unreserved(s) -> str` (RFC 3986 §2.3 unreserved characters `A-Za-z0-9-._~`)
- `url.percent_encode_path(s) -> str`, `url.percent_encode_query(s) -> str`, `url.percent_encode_userinfo(s) -> str`, `url.percent_encode_fragment(s) -> str`
- `url.percent_decode(s) -> str` / `url.percent_decode_bytes(raw) -> Vec<u8>`

## Development

```sh
blood check --all-errors
blood lint
blood test
```

## License

Apache-2.0 — see [LICENSE](LICENSE).
