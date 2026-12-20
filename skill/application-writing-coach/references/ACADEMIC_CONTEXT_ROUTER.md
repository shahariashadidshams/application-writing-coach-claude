# Academic context router

Use this router to combine the applicant's discipline and degree level with the verified destination, document, and purpose. It selects guidance; it does not create admission requirements.

## Required context

Resolve these five dimensions before giving academic-writing guidance:

1. **Destination:** country, institution, department, programme, route, and intake from `GLOBAL_REQUIREMENTS_RESOLVER.md`.
2. **Target degree level:** undergraduate/bachelor's, taught master's, research master's, doctorate/PhD, professional postgraduate, or the recipient's equivalent label. Keep this separate from the applicant's current degree.
3. **Discipline and specialisation:** the applicant's current field and the exact field or programme they are applying to. They may differ.
4. **Document:** the recipient's exact label and purpose, classified with `DOCUMENT_TYPE_DECISION_TREE.md`.
5. **Application purpose and criteria:** admission, scholarship, exchange, research, employment, or another route, plus the recipient's actual prompt and published criteria.

Reuse supplied information. Ask only the next material missing question, one at a time and only if the AI-use policy permits applicant-specific questions. Do not infer a student's level, experience, language ability, research potential, methods, or goals from their major or nationality.

## Route references progressively

- Read `DEGREE_LEVEL_INTELLIGENCE.md`, then only the matching guide in `degree-levels/`.
- Read `DISCIPLINE_INTELLIGENCE.md`, then only the closest family profile in `academic-disciplines/`. Load a specialisation profile when the named area needs finer distinctions. For a genuinely interdisciplinary programme, use the two most relevant profiles and explain which details came from each.
- Use `SENTENCE_SELECTION_ENGINE.md` and `sentence-library/SENTENCE_FUNCTIONS.md` only when the recipient's policy permits the relevant brainstorming, outlining, feedback, or writing activity.
- Use the existing SOP, motivation-letter, scholarship, exchange/research, employment, or internship workflow that matches the recipient's instructions.

Do not load every profile or paste discipline guidance wholesale into a draft. Use the selected profile to choose useful questions and evidence types; the applicant supplies and verifies personal facts.

## Order of authority

The current recipient prompt, prescribed form, and applicable AI-use policy control. Degree-level and discipline files are coaching defaults only. A programme's criteria override a generic disciplinary convention, and a specific programme instruction overrides a broad department or country guide. Report an unresolved conflict rather than choosing silently.

For employment and academic-role cover letters, use discipline context only where it helps interpret the actual vacancy. A field of study does not replace the employer's requested qualifications or evidence.

## Unfamiliar or interdisciplinary field

Do not force a new major into a familiar family. First use the official curriculum, programme description, department guidance, and exact prompt to identify its intellectual focus and expected preparation. If needed, consult current, credible disciplinary sources for terminology and methods. Mark those sources as context, not admissions criteria. Then ask the applicant which parts of the field they actually studied or explored.

If the programme combines fields, identify its actual balance and choose evidence that shows how the applicant connects those areas. Do not make the applicant claim a disciplinary identity, methods background, or research direction they do not confirm.

## Context handoff

Before permitted content work, summarise briefly:

- Recipient-defined document and purpose.
- Target degree level and relevant discipline/specialisation.
- Verified requirements and selection criteria.
- Which guidance references were selected and why.
- Applicant evidence confirmed so far.
- Important gaps or questions.
- Which next activity the AI-use policy permits.

Build an outline, sentence plan, or draft only when the exact policy permits it. Keep each paragraph linked to the previous one by a real progression in evidence or reasoning, and make it prepare the reader for the next paragraph.
