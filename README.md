# Sass Notes

![sass notes overview](screenshot.png)

A beginner-friendly Sass learning path with original explanations, practical SCSS examples, solved exercises, and solved coding challenges. It starts with the Sass workflow and builds toward reusable design systems, module organization, language features, and project builds.

The course contains 25 lessons. Each lesson focuses on a clear learning goal and includes examples, practice questions with answers, and a solved coding challenge.

## Who this is for

These notes are for learners who know basic HTML and CSS and want to write, organize, and compile Sass. You do not need previous Sass experience. Familiarity with variables, selectors, and CSS declarations will make the examples easier to follow.

## Set up a local compiler

One option is to add Sass as a development dependency in a project:

```sh
npm install --save-dev sass
```

Compile one entry stylesheet:

```sh
npx sass src/styles/app.scss public/css/app.css
```

Watch a source directory while learning:

```sh
npx sass --watch src/styles:public/css
```

Use a main entry stylesheet that loads the other files with Sass modules. Partial files are dependencies and normally should not be compiled as independent outputs.

## How to study

1. Follow the lessons in order for a gradual introduction.
2. Read the explanation, then type the examples into a small practice project.
3. Compile the SCSS and inspect the generated CSS.
4. Try each exercise before reading its answer.
5. Recreate the coding challenge from a blank file, then compare your result with the solution.
6. Change the values and names to test your understanding.
7. Revisit the relevant lesson when a compiler error identifies a concept to review.

## Learning path

| Stage | Lessons | Focus |
| --- | --- | --- |
| Foundations | 001-005 | Learning roadmap, Sass and SCSS, setup, variables, and nesting |
| Reusable styles | 006-008 | Partials, modules, mixins, and selector extension |
| Built-in functions | 009-015 | Strings, numbers, lists, maps, selectors, introspection, and colors |
| Language fundamentals | 017-020, 024 | Flow control, custom functions, operators, diagnostics, values, and types |
| CSS integration and architecture | 021-023 | CSS at-rules, interpolation, `@at-root`, and module design |
| Project workflow and review | 016, 025 | Skills review, compiler commands, source maps, and builds |

Lesson 016 is a review checkpoint. It appears after the original function and color topics; the additional language lessons continue the course afterward.

## Lessons

1. [Lesson 001 - Plan a Sass-Powered Style System](lessons/001-sass-learning-map.md)
2. [Lesson 002 - Understand Sass and SCSS](lessons/002-understand-sass-and-scss.md)
3. [Lesson 003 - Install and Compile Sass](lessons/003-install-and-compile-sass.md)
4. [Lesson 004 - Reuse Design Values with Variables](lessons/004-reuse-design-values-with-variables.md)
5. [Lesson 005 - Nest Selectors with Care](lessons/005-nest-selectors-with-care.md)
6. [Lesson 006 - Organize Sass with Partials and Modules](lessons/006-organize-sass-modules.md)
7. [Lesson 007 - Reuse Rules with Mixins](lessons/007-reuse-rules-with-mixins.md)
8. [Lesson 008 - Share Styles with `@extend`](lessons/008-share-styles-with-extend.md)
9. [Lesson 009 - Transform Text with String Functions](lessons/009-transform-text-with-string-functions.md)
10. [Lesson 010 - Calculate Values with Numeric Functions](lessons/010-calculate-values-with-numeric-functions.md)
11. [Lesson 011 - Work with Sass Lists](lessons/011-work-with-sass-lists.md)
12. [Lesson 012 - Organize Tokens with Maps](lessons/012-organize-tokens-with-maps.md)
13. [Lesson 013 - Compose Selectors with Selector Functions](lessons/013-compose-selectors-with-selector-functions.md)
14. [Lesson 014 - Inspect Sass Values and Modules](lessons/014-inspect-sass-values-and-modules.md)
15. [Lesson 015 - Work with Colors](lessons/015-work-with-colors.md)
16. [Lesson 016 - Check Your Sass Skills](lessons/016-check-your-sass-skills.md)
17. [Lesson 017 - Make Styles Conditional with Sass Flow Control](lessons/017-control-flow-with-sass-directives.md)
18. [Lesson 018 - Write Reusable Sass Functions](lessons/018-write-custom-sass-functions.md)
19. [Lesson 019 - Use Sass Operators and CSS Calculations](lessons/019-use-sass-operators-and-css-calculations.md)
20. [Lesson 020 - Report Sass Errors, Warnings, and Debug Values](lessons/020-report-sass-errors-warnings-and-debug-values.md)
21. [Lesson 021 - Write CSS At-Rules with Sass Interpolation](lessons/021-write-css-at-rules-with-sass-interpolation.md)
22. [Lesson 022 - Control Output with `@at-root`](lessons/022-control-output-with-at-root.md)
23. [Lesson 023 - Understand Sass Module Details](lessons/023-understand-sass-module-details.md)
24. [Lesson 024 - Understand Sass Values and Types](lessons/024-understand-sass-values-and-types.md)
25. [Lesson 025 - Compile Sass in Project Builds](lessons/025-compile-sass-in-project-builds.md)

## Topics covered

The notes cover Sass and SCSS syntax, compilation, variables, nesting, modules, mixins, `@extend`, built-in function families, colors, flow-control directives, custom functions, operators, calculations, diagnostics, CSS at-rules, interpolation, `@at-root`, module configuration and APIs, Sass value types, command-line options, source maps, and project build workflows.

The final output of Sass is CSS. These notes focus on Sass language and workflow skills; they do not replace a full CSS course, browser compatibility review, accessibility testing, or project-specific build documentation.

## License

This repository is available under the MIT License. See [LICENSE](LICENSE) for the full terms.
