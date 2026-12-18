# R5 – Native Input
- Base: user supplied R3 archive; no R4 patches.
- Replace practice answer and cumulative answer and cloze answer with native textarea; preserve IDs, selectors and existing grading.
- Enter uses the same basic isComposing/Shift check as Sentence Studio New; no custom composition listeners or on-input rendering.
- Keep iframe, authentication, data and storage unchanged.
- Windows Microsoft Pinyin physical input not verified; this is an isolated diagnostic build, not a confirmed fix.
- Fix undefined match.answer in independent English wrong-answer feedback.
