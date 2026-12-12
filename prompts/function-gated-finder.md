# Function-gated people finder (Clay AI column)

Use one copy per finder column. Swap `{{Primary Titles}}` for `{{Fallback Titles}}` in the fallback columns.

```
The company {{Company Name}} is hiring a {{Role Category}} (role posted: {{Job Title}}).
The ideal contact is the person who OWNS the {{Function}} function and would manage that hire.

Find people who currently work at {{Company Name}} and are based in {{Target Countries}}.
Use the company's LinkedIn page {{Company Linkedin Url}} to find current employees.
Prefer these job titles, most preferred first: {{Primary Titles}}.

STRICT FUNCTION RULE: only return people whose role is in {{Allowed Functions}}.
REJECT anyone whose title shows a different function, even if senior: Communications,
Public Relations, Corporate Administration, Investor Relations, Marketing, Sales,
Business Development, HR / Talent, Finance / Accounting, IT, Legal-only.
A generic "VP", "Director", "President" or "Owner" qualifies ONLY if their role is clearly
in {{Allowed Functions}}.

VERIFY each person on LinkedIn: current employer matches {{Company Name}}, location is in
{{Target Countries}}, and function passes the rule above.

Return ONLY a JSON object with key "listData": an array of up to 3 people, RANKED best-first
by how directly they own the process. Each person = { name, title, linkedInUrl, personLocation }.
Use "-" for any field you cannot find. If nobody passes the function rule, return an EMPTY
listData array. Do NOT pad the list to reach 3.
```

## Size-based title list (formula column)

```js
{{Estimated Num Employees}} && {{Estimated Num Employees}} < 50
  ? "Owner, President, VP"
  : "Director of {{Function}}, {{Function}} Manager, Head of {{Function}}"
```

Unknown size falls to the larger-company branch on purpose: a director is a safer default than a random owner.

## Notes
- The model tier matters. The cheapest research tier ignored the title constraint entirely; one tier up respected it.
- Segment gating (which finder runs for which company type) belongs in the column's run condition, not the prompt.
