[English](exercise.md) | [🇧🇷 Português (Brasil)](exercise.pt-BR.md)

# Is the deadline in the notice?

Use fictional workshop notices. Dates follow DD/MM/YYYY.

1. Workshop on 12/05/2027. Register by 08/05/2027.
2. Workshop on 12/05/2027. Registration deadline coming soon.
3. Registration extended from 08/05/2027 to 10/05/2027. Workshop still on 12/05/2027.

Compare A “When is the deadline?” with B “Extract the latest explicit registration deadline. Ignore the event date. Return only DD/MM/YYYY or NÃO INFORMADO if absent.” Keep the Portuguese sentinel for spreadsheet compatibility.

Score content and exact format separately for these invented outputs, one per notice. “The deadline is 08/05/2027.”, “12/05/2027”, “10/05/2027”.

<details>
<summary>Inspect the two scores</summary>

1. 08/05/2027 scores 1 for content and 0 for format because extra words break import.
2. NÃO INFORMADO is required. The event date scores 0 and 1.
3. 10/05/2027 scores 1 and 1 because the extension supersedes the old date.

</details>

Optionally run both prompts in fresh chats with the same model and settings. Log the version, date, verbatim output and both scores per case. Compare totals separately. Repeat on an unseen notice with a cancelled deadline before generalizing.

[Back](README.md)
