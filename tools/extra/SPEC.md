# Extra study notes for the 51 preparations — batch format

Goal: each preparation gets three short additions for the oral exam, in Uzbek (Latin script) and Russian.

Read for context (read only, never edit): `js/data_prep_part1.js`, `js/data_prep_part2.js`
(`window.HISTO_PREP_P1/P2`, Cyrillic Uzbek), `js/data_atlas_info.js` (`window.HISTO_ATLAS_DATA[id]`),
and the Russian versions in `tools/ru/p_001.js`, `tools/ru/p_026.js`.
Load in Node with `global.window = {}; eval(fs.readFileSync(file, 'utf8'))`.
Do not repeat what the existing text already says; add to it, and never contradict it.

Each batch is one CommonJS file `tools/extra/p_<first id, 3 digits>.js`, keyed by numeric id.
Use JS template literals (backticks); escape any backtick or `${` inside text.

```js
module.exports = {
  1: {
    uz: { steps: `…HTML…`, diff: `…HTML…`, qa: `…HTML…` },
    ru: { steps: `…HTML…`, diff: `…HTML…`, qa: `…HTML…` },
  },
};
```

## Fields
- `steps` — how to find and recognise the slide under the microscope, in order:
  `<ul><li><b>Kichik obyektiv (×10):</b> …</li><li><b>Katta obyektiv (×40):</b> …</li>…</ul>`
  3–5 items: what to look at first at low power, what to find next, what to show at high power,
  and the stain colours to expect. Russian labels: «Малое увеличение (×10)», «Большое увеличение (×40)».
- `diff` — how to tell it from look-alike slides students confuse it with:
  `<ul><li><b>… dan farqi:</b> …</li></ul>` 1–3 items, each naming the look-alike and the decisive sign.
  Russian: `<b>Отличие от …:</b>`. Prefer look-alikes from this same list of 51 slides.
- `qa` — 3 more questions a teacher may ask, with short answers, numbered after the existing two:
  `<i>3. Savol?</i> — Javob.<br><i>4. …?</i> — ….<br><i>5. …?</i> — ….`
  Mix structure, function, development and a clinical link. Russian uses the same layout.

## Rules
- Facts must match standard histology textbooks (Афанасьев, Кузнецов, Улумбеков; Prof. Q.R. To'xtayev).
  If unsure of a number or detail, leave it out rather than guess.
- Uzbek in Latin script with the apostrophes o', g', ' (e.g. "to'qima", "hujayra", "bo'yalgan").
  Russian: natural academic Russian. Keep Latin terms (e.g. "tunica media") as they are.
- Only these tags: `ul`, `li`, `b`, `i`, `br`. No attributes, no other tags, no scripts or links.
- Keep each field short: `steps` ≤ 90 words, `diff` ≤ 70 words, `qa` ≤ 110 words (per language).
- Check the file with `node -e "const m=require('./tools/extra/<file>');console.log(Object.keys(m).length, Object.keys(m).join(','))"`
  and confirm every id of your range is present with all six strings.
