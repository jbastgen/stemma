# The branding file

> A [company file](company-settings.md) (`company.json`) can carry the same content as its `branding` section; that wins over a `branding.json`.

`branding.json` carries the look of a company: colours, graph colours, company data and the logo. Export one with
*Settings → Appearance → Export branding…*, import it with *Import branding…* (nothing is changed when the file is not valid), or
put it into the configuration folder: it is then loaded at every start and **replaces** the accent colour, graph colours and the
branding of the settings (the settings stay as they are and apply again when the file is removed). The settings pages it controls
are read-only, with a button *Take over into the settings*. A damaged file is reported once and ignored.

```json
{
  "version": 1,
  "accent": "",
  "brandColors": ["#0b5fff", "#00a389", "#f5a300"],
  "graph": { "colors": "", "rules": "main = #0b5fff\nrelease/* = #00a389" },
  "company": {
    "name": "Acme Ltd", "street": "1 Main Street", "city": "Berlin", "country": "Germany",
    "web": "https://acme.example", "email": "it@acme.example", "showInTitle": true
  },
  "logo": { "name": "logo.png", "base64": "iVBORw0KGgo…" }
}
```

* `brandColors`: up to three `#rrggbb`; the first is the accent colour, and with at least two they colour the graph unless
  `graph.colors` is set.
* `logo`: PNG, JPEG or GIF up to 1 MB, embedded as base64; it is copied into the configuration folder.
* Unknown keys are ignored, so files of newer versions load. The file may be at most 3 MB.
