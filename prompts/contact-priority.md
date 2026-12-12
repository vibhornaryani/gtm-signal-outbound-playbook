# Contact priority score (formula column)

Lower number = contact first. The person named in the company's own job post (as hiring manager) is set to 0 before this runs.

```js
const t = ({{Title}} || "").toLowerCase();
const has = (words) => words.some(w => t.includes(w));

has(["{{licensed role}}"])                          ? 1 :   // the licensed owner of the process
has(["{{function}}", "{{function abbreviation}}"]) ? 2 :   // function manager / director
has(["{{adjacent function}}", "{{entry-level role}}"]) ? 3 :
has(["operations", "supply chain", "logistics"])   ? 4 :
has(["owner", "president", "founder", "principal", "vice president", "vp", "director"]) ? 5 :
9;
```

Then keep the top `{{Contact Count}}` rows per company, where the count depends on company size (1 for small companies, up to 3 for large ones).
