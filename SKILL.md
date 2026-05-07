---
name: multi-language
description: 当用户需要为产品文案生成、检查、规范化或批量整理多语言 key、国际化 key、i18n key、localization key 时使用本 skill；适用于 Dailyyoga(dy)、Dancefitme(dfm)、MuscleMonster(mm) 项目，并按 Flutter 与非 Flutter 项目的不同命名格式输出可追溯、统一、避免重复和避免把文案内容直接写进 key 的命名建议。
---

# Multi Language

## Workflow

When this skill is invoked, generate or review multilingual/localization keys using `references/multi-language-key-rules.md`.

Before output:

1. Identify the project: `dy`, `dfm`, or `mm`.
2. Identify whether the implementation is Flutter or non-Flutter.
3. Identify the module, page, scene path, and precise copy position.
4. If the copy is generic, prefer reusing existing keys. Ask the user to provide existing key lists when lookup is needed and no codebase/file is available.
5. If the module/page already has historical keys, follow the majority naming format and vocabulary.
6. Avoid putting the literal copy text into the key.
7. Avoid modifying existing key text unless the user explicitly confirms the affected usage scope with both iOS and Android developers.

## Output Rules

- Return the recommended key first.
- Include the format type: Flutter or non-Flutter.
- Include the decomposition: project, module/page path, copy position.
- Include alternatives only when naming is ambiguous.
- Include a reuse warning when the copy is common, such as continue, cancel, save, done, next, ok, yes, no.
- Include validation notes if a candidate violates casing, spacing, underscore, duplication, or wording rules.

## Quick Format

- Flutter: `[项目名][模块名页面名][文案位置名称]`
- Non-Flutter: `[项目名]_[模块名页面名]_[文案位置名称]`

Examples:

- Flutter: `mmHomeEbookNewbookTip`
- Non-Flutter: `dy_home_ebook_newbook_tip`

Load `references/multi-language-key-rules.md` before generating final keys.
