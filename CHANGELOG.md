# Changelog

## 12.0 — 2026-11-08

- Core/Url::getPageNumber() returns false or positive-int
- Use getter methods rather than widget properties as far as possible
- Ensure $params exists and is an array (in any case)
- Add a // @phpcode-ignore on PHP comment line, not necessary in PHP output
- Use rel() method rather than extra(), DC 2.40+
- Enforces some verification before registering module

## 11.0 — 2026-08-03

- To soon for that!
- Add glaz templates
- Avoid using magic _get(), _set() methods of MetaRecord (2.39+)
- Avoid using magic methods for user preferences and blog settings (2.39+)
- Use MetaRecord::strField(), MetaRecord::intField() and MetaRecord::boolField() whenever is possible
- Use MetaRecord::strField(), MetaRecord::intField() and MetaRecord::boolField() whenever is possible Fav Icon

## 10.0 — 2026-04-29

- Use new MetaRecord::cardinal() method

## 9.7 — 2026-04-04

- Use list rather than p for list of feeds
- DA -&gt; DC

## 9.6.1 — 2025-12-11

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 9.6 — 2025-12-09

- Add behavior to allow access via favorites
- Add a dark mode icon

## 9.5 — 2025-12-06

- Sortable items: reduce sortable handler area to button only (was entire row before, easier to handle on small devices).

## 9.4 — 2025-10-11

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 9.3 — 2025-09-22

- Use backend services rather than static calls

## 9.2 — 2025-09-12

- Replace static call to Ctx by context() — thanks JcDenis for advice

## 9.1 — 2025-09-07

- DC 2.36 compliance

## 9.0 — 2025-09-06

- DC 2.36 compliance

## 8.0 — 2025-08-15

- Remove top-add class for button container, 2.35+

## 7.8 — 2025-08-08

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 7.7.1 — 2025-08-01

- Some parameters were missing

## 7.7 — 2025-07-14

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 7.6 — 2025-06-01

- Use also new-stuff class as top-add might be hidden by ads-blockers

## 7.5 — 2025-05-05

- Use Strong(…) rather than Text('strong', …)

## 7.4 — 2025-05-04

- Use Helper\Html\Form\Span rather than Text('span',…)

## 7.3 — 2025-04-27

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 7.2 — 2025-04-20

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 7.1.3 — 2025-04-09

- Do not use global in TemplateHelper source code methods

## 7.1.2 — 2025-04-07

- Don't stringify test left operand

## 7.1.1 — 2025-04-01

- Fix section id

## 7.1 — 2025-04-01

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 7.0 — 2025-03-31

- Use TemplateHelper for template blocks/values DC 2.34+

## 6.1 — 2025-02-26

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 6.0 — 2025-02-22

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 5.1 — 2025-01-11

- Be conservative (will see in future if something more is needed)

## 5.0 — 2025-01-09

- 2.33 compliance

## 4.5 — 2024-08-26

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 4.4.3 — 2024-02-19

- Fix #6
- Add doc

## 4.4.2 — 2024-01-04

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 4.4.1 — 2024-01-04

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 4.4 — 2023-12-06

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 4.3 — 2023-11-11

- Use SqlStatement

## 4.2 — 2023-10-27

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 4.1 — 2023-10-25

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 4.0 — 2023-10-25

- Simplify template dir management
- Use template()-&gt;appendPath(…) rather than -&gt;setPath(-&gt;getPath(), …)
- Use instanced item constants rather than interface ones
- Avoid magic method as far as possible
- 2.28 compliance
- Do not echo void return :-p

## 3.0 — 2023-08-25

- Dotclear 2.27 compliance, PHP 8.1+

## 2.5 — 2023-07-12

- Use SVG icon rather than PNG

## 2.4.2 — 2023-07-03

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 2.4.1 — 2023-06-27

- Add local static $init variable

## 2.4 — 2023-06-22

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 2.3 — 2023-06-21

- Use dcPostActions properly

## 2.2 — 2023-06-20

- Use dcCore::app()-&gt;adminurl-&gt;redirect() rather than Http::redirect()

## 2.1 — 2023-06-20

- Use admin URLs

## 2.0.1 — 2023-06-16

- Fix type hint

## 2.0 — 2023-06-15

- Switch to namespace
- Prepare 2.26

## 1.2.1 — 2023-01-22

- Version de maintenance, sans changement fonctionnel notable relevé dans l’historique.

## 1.2 — 2022-12-28

- Minified version
- Group behaviors

## 1.1 — 2022-12-18

- 2.24 compliance

## 1.0 — 2022-11-30

- Dotclear 2.24 compliance
- Update default branch in _define.php for alternative repository
- Add alternative repository

## 0.5.4 — 2021-09-07

- 0.5.4
- 0.5.3 release
