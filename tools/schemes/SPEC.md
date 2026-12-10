# Scheme answers that explain every label — batch format

Problem: the scheme pictures carry numbered labels (1, 2, 2.1, 2a, Roman I–V, letters A, B …), but the current
answers explain only a few of them, often with numbers that do not match the picture.

Input (read only): `tools/schemes/questions.json` — for each scheme: `id`, `image` (path in this folder),
`official_question` (the department's wording, Cyrillic Uzbek — answer THIS question), and the current answers.
Open each picture with your file-reading tool and look at it carefully; zoom by reading it again if needed.

Each batch is one CommonJS file `tools/schemes/s_<first id, 3 digits>.js`, keyed by numeric id:
```js
module.exports = {
  1: { uz: `…HTML…`, ru: `…HTML…` },
};
```
Use JS template literals (backticks); escape any backtick or `${` inside text.

## What each answer contains (uz and ru)
1. `<b>Javob:</b>` (ru `<b>Ответ:</b>`) — 1–3 sentences that directly answer the official question,
   citing the picture's own labels (e.g. "Keratinotsit bo'lmagan hujayralar: 4 – melanotsit, 5 – Merkel hujayrasi, 6 – Langergans hujayrasi").
2. `<b>Rasmdagi belgilar:</b>` (ru `<b>Обозначения на рисунке:</b>`) then `<ul>` with one `<li>` for EVERY label
   that appears on the picture, in the picture's order: `<li><b>1</b> – name: short description (what it is / does).</li>`.
   Keep the picture's exact label text (1, 2.1, 2a, II, A …). Do not invent labels that are not on the picture,
   and do not skip any. If the picture has no labels, describe its main parts instead.
3. Optionally one short closing line with a key fact the question asks about (function, blood flow path, etc.).

## Rules
- Identify each label by where its line points. If you cannot identify a label with confidence,
  write "(rasmda aniq emas)" / «(на рисунке неясно)» for it instead of guessing, and list it in your report.
- Facts must match standard histology textbooks (Афанасьев, Кузнецов, Улумбеков; Prof. Q.R. To'xtayev).
- Uzbek in Latin script with o', g', ' (e.g. "to'qima", "hujayra"). Russian: academic Russian. Keep Latin terms.
- Only tags `b`, `i`, `br`, `ul`, `li`; no attributes, no other tags.
- Length: up to ~180 words per language (more only if the picture has many labels).
- Check: `node -e "const m=require('./tools/schemes/<file>');console.log(Object.keys(m).length, Object.keys(m).join(','))"`
  and confirm every id of your range has both `uz` and `ru`.
