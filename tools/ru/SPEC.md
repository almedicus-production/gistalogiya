# Russian translation batches — format

Source data (read only, never edit): `js/data_questions_part*.js`, `js/data_cases_part*.js`,
`js/data_prep_part*.js`, `js/data_atlas_info.js` (`window.HISTO_ATLAS_DATA[id]`).
Load them in Node with `global.window = {}; eval(fs.readFileSync(file, 'utf8'))`.

Each batch is one CommonJS file in `tools/ru/` that exports an object keyed by numeric id.
Use JS template literals (backticks) for strings; escape any backtick or `${` inside text.

## Questions — `q_<first id, 3 digits>.js`
```js
module.exports = {
  6: { q: `Russian question title`, a: `<div class="ans-block">…Russian HTML answer…</div>` },
};
```
Source fields: `question_uz` (title, Latin Uzbek), `question` (same in Cyrillic Uzbek), `answer` (HTML).

## Cases — `c_<first id>.js`
```js
module.exports = {
  1: { title: `…`, text: `…`, sub: [`…`, `…`], sol: `…HTML…` },
};
```
Source fields: `title`, `case_text`, `sub_questions` (array; keep the same count and order), `solution` (HTML).

## Preparations — `p_<first id>.js`
```js
module.exports = {
  1: { name: `…`, staining: `…`, diag: `…`, layers: `…HTML…`, qa: `…HTML…`,
       atlas: { fig: `…`, stain: `…`, pointers: `…`, desc: `…` } },
};
```
Source fields: `name`, `staining`, `diagnostic_key`, `layers_and_structure`, `exam_questions`, and
`HISTO_ATLAS_DATA[id]` → `atlas` (omit `atlas` if there is no atlas entry). Keep Latin names (e.g. "Spinal ganglion") as they are.

## Translation rules
- Translate Uzbek into natural academic Russian as used in Russian histology textbooks
  (Афанасьев, Кузнецов, Улумбеков): e.g. "biriktiruvchi to'qima" → «соединительная ткань», "tog'ay" → «хрящ».
- Translate everything; leave no Uzbek words. Keep Latin terms, numbers, units, formulas, structure labels
  ("1 –", "2.1 –"), and the meaning exactly. Do not add or drop facts.
- Keep every HTML tag, attribute and the nesting exactly as in the source; translate only the text between tags.
- "Prof. Q.R. To'xtayev darsligi" → «учебник проф. К.Р. Тухтаева».
- Check the file with `node -e "require('./tools/ru/<file>')"` and confirm every id of the range is present.
