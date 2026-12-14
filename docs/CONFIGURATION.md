# Configuration

Configuration root: `nowo_barcode_input`

## Table of contents

- [Bundle configuration](#bundle-configuration)
- [Options](#options)
- [form_theme](#form_theme)
- [Supported formats](#supported-formats)
- [Per-field overrides](#per-field-overrides)
- [Assets package](#assets-package)
- [Translations](#translations)
- [Translation overrides](#translation-overrides)
- [Runtime settings (REQ-RUNTIME-004)](#runtime-settings-req-runtime-004)

## Bundle configuration

```yaml
# config/packages/nowo_barcode_input.yaml
nowo_barcode_input:
  enable_scanner: true
  max_length: 128
  trim_whitespace: true
  formats: ['ean_13', 'ean_8', 'code_128', 'code_39', 'upc_a']
  facing_mode: environment
  form_theme: 'bootstrap_5_layout.html.twig'
```

## Options

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `enable_scanner` | bool | `true` | Show the camera scan button in the widget. |
| `max_length` | int | `128` | Maximum barcode length (1–256). Longer submissions make the field invalid (never truncated). |
| `trim_whitespace` | bool | `true` | Trim leading/trailing whitespace on submit. |
| `formats` | list | see above | Supported symbologies for scanner hints. Non-empty; unknown values are rejected. |
| `facing_mode` | string | `environment` | Camera facing mode: `environment` or `user`. |
| `form_theme` | enum | `form_div_layout.html.twig` | Twig form theme mapped to bundle themes (see the list below; other values are rejected). |

## form_theme

Supported values:

- `form_div_layout.html.twig`
- `form_table_layout.html.twig`
- `bootstrap_5_layout.html.twig`
- `bootstrap_5_horizontal_layout.html.twig`
- `bootstrap_4_layout.html.twig`
- `bootstrap_4_horizontal_layout.html.twig`
- `bootstrap_3_layout.html.twig`
- `bootstrap_3_horizontal_layout.html.twig`
- `foundation_5_layout.html.twig`
- `foundation_6_layout.html.twig`
- `tailwind_2_layout.html.twig`

## Supported formats

- `ean_13`
- `ean_8`
- `upc_a`
- `upc_e`
- `code_128`
- `code_39`
- `itf`
- `codabar`

## Per-field overrides

See [USAGE.md](USAGE.md) for `BarcodeType` field options.

## Assets package

The bundle registers the Symfony asset package `nowo_barcode_input`:

```twig
<script src="{{ asset('barcode-input.js', 'nowo_barcode_input') }}"></script>
```

## Translations

The bundle ships strings under `src/Resources/translations/` for:

- `en`, `es`, `de`, `fr`, `it`, `nl`, `pt`

Symfony loads them from the `NowoBarcodeInputBundle` domain when the Translator component is enabled in your application. No extra bundle configuration is required.

Keys:

```yaml
scan.button: 'Scan'
scan.close: 'Close'
scan.hint: 'Point the camera at a barcode'
field.placeholder: 'Enter or scan a barcode'
```

## Translation overrides

To override catalogue entries in the host application:

1. Use the same domain: **`NowoBarcodeInputBundle`**.
2. Create an app file such as `translations/NowoBarcodeInputBundle.es.yaml` (or `.xlf`).
3. Override only the keys you need. Missing keys fall back to the bundle catalogue.

Example:

```yaml
# translations/NowoBarcodeInputBundle.es.yaml
scan.button: 'Escanear'
field.placeholder: 'Introduce o escanea un código de barras'
```

## Runtime settings (REQ-RUNTIME-004)

**None DB-capable; every setting is env-only, so the bundle has no settings port, no Instance Settings section and no
`runtime_settings` option.** This is the documentation-only path of REQ-RUNTIME-004 (rule 6).

Every key is a default of the `BarcodeType` form options, and every field can override it with the option of the same
name (see [USAGE.md](USAGE.md)). None is a value a host would put in `.env` (no endpoint, credential, retention,
timeout or sender). `max_length` bounds what a submission may contain and fails closed (a longer value makes the field
invalid, it is never truncated), so it is treated as a **security control** and never comes from the database. The
bundle has no database and must work without one.

| Key | Type | Default | Secret | Env-only | Why env-only |
| --- | --- | --- | --- | --- | --- |
| `max_length` | int (1–256) | `128` | no | yes | **security control**: upper bound of the accepted barcode length (fail-closed); per-field `max_length` option |
| `trim_whitespace` | bool | `true` | no | yes | input normalisation applied on submit (per-field option) |
| `formats` | list | `ean_13`, `ean_8`, `code_128`, `code_39`, `upc_a` | no | yes | scanner hints, validated against the supported symbologies when the container is built (per-field option) |
| `enable_scanner`, `facing_mode` | bool / enum | `true` / `environment` | no | yes | presentation defaults of the widget (per-field options) |
| `form_theme` | enum | `form_div_layout.html.twig` | no | yes | compile-time wiring: selects the Twig form theme prepended to `twig.form_themes` |

The bundle owns no secret, stores nothing and makes no outbound request.
