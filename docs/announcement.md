# Announcement post (draft)

Where to post, in this order: r/node and r/javascript, then Hacker News ("Show HN", short text, the link matters
most), then X or LinkedIn with a before/after picture, then dev.to for a longer piece.
Ask for feedback at the end.

---

**json-tabifier: make the values in package.json line up**

`npm install` rewrites `package.json` with plain indentation. json-tabifier lines the values up in a neat column:

```json
{
  "name"       : "my-app",
  "version"    : "1.0.0",
  "description": "Something useful",
  "keywords"   : ["cli","json"],
  "license"    : "MIT"
}
```

- **Zero dependencies**, a few kilobytes.
- **Lossless:** values are written exactly as they were. Big numbers, `1.50`, `1e3` and escaped characters stay untouched.
- **Safe:** files that aren't valid JSON are reported and left alone. Files that are already formatted are not rewritten.
- `--check` mode for CI, and a small API with TypeScript types.

```
npx json-tabifier
```

Try it in your browser: https://mazsola739.github.io/json-tabifier/#playground
Code: https://github.com/mazsola739/json-tabifier

Ideas and bug reports are welcome as GitHub issues.
