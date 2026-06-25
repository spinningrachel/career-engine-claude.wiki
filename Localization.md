# Localization

Translates an approved English CV and cover letter into your configured second language. Runs automatically when a role's `Languages` property includes the second language, after the English DOCX files are complete.

The localization agent translates structure and content exactly — it does not draft, revise, or evaluate fit. The fabrication rule applies as strictly as in the source language: nothing is inferred or added during translation.

## Hebrew and other RTL languages

RTL output requires a dedicated RTL-configured `.dotx` template. Setup prompts you to configure this if your second language is RTL (Hebrew, Arabic, Persian/Farsi, Urdu, or others). The Hebrew templates (`cvHe.dotx`, `he-letter.dotx`) live in `word_templates_path` (configured in setup). If `word_templates_path` is empty, Hebrew export is skipped and noted in the run summary.

## Output files

The Hebrew CV is named `he-cv-<last-name>-<roletitle>-<company>-<monYYYY>.docx`; the Hebrew cover letter is `he-coverletter-<last-name>-<roletitle>-<company>-<monYYYY>.docx`. Both go in the same company subdirectory as the English files. See [[Output Files|Output-Files]].
