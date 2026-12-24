# `@matrix-widget-toolkit/mui`

## 2.2.4

### Patch Changes

- eedcede: Update `i18next` to 27.2.16, `react-i18next` to 18.0.4, `i18next-browser-languagedetector` to 8.3.2 and `i18next-resources-to-backend` to 1.3.1
- Updated dependencies [83bdb73]
  - @matrix-widget-toolkit/api@5.2.0

## 2.2.3

### Patch Changes

- 79daac5: `ChildError` is updated to accept `error: unknown`.
- Updated dependencies [79daac5]
  - @matrix-widget-toolkit/react@2.1.3

## 2.2.2

### Patch Changes

- 3e6c8e9: Update `@reduxjs/toolkit` to 2.12.0, `matrix-widget-api` to 1.18.0
- Updated dependencies [c246174]
- Updated dependencies [5f2f76a]
- Updated dependencies [2b536aa]
- Updated dependencies [3e6c8e9]
  - @matrix-widget-toolkit/api@5.1.0
  - @matrix-widget-toolkit/react@2.1.2

## 2.2.1

### Patch Changes

- 1db968e: Update toolkit production dependencies to use semantic versioning ranges
- 3d6fa5f: Use i18next-cli instead of i18next-parser
- Updated dependencies [1db968e]
  - @matrix-widget-toolkit/react@2.1.1
  - @matrix-widget-toolkit/api@5.0.3

## 2.2.0

### Minor Changes

- ce67d9c: Reduce strictness on room_ids to comply with changes in room version 12

### Patch Changes

- c10df6a: Fix typo in mobile-client instructions
- Updated dependencies [56a2fa1]
- Updated dependencies [ce67d9c]
  - @matrix-widget-toolkit/api@5.0.0
  - @matrix-widget-toolkit/react@2.1.0

## 2.1.3

### Patch Changes

- 0dd3803: Upgrade react-i18next to 15.5.2
- d46f021: Update vitest to 3.2.1 and update deprecated workspace config to projects config
- 0dd3803: Update i18next to 24.2.3
- d7bd2e8: Update Vite package
- 022183f: Update i18next to 25.2.1
- Updated dependencies [05c406c]
- Updated dependencies [d46f021]
- Updated dependencies [d7bd2e8]
  - @matrix-widget-toolkit/api@4.2.0
  - @matrix-widget-toolkit/react@2.0.6

## 2.1.2

### Patch Changes

- 97618fd: WidgetRegistration options for WidgetApiPromise can now have a requiredParameters list that will be checked upon registation.
- 77ae438: Add a defaultProps container to the MUI Dialog to address the fullscreen issue.
- a1241cc: Prevent leak of colorHash prop to the DOM when using an avatar
- Updated dependencies [97618fd]
- Updated dependencies [f451122]
- Updated dependencies [c91c947]
  - @matrix-widget-toolkit/react@2.0.5
  - @matrix-widget-toolkit/api@4.1.0

## 2.1.1

### Patch Changes

- Updated dependencies [76314a9]
- Updated dependencies [14f1795]
  - @matrix-widget-toolkit/api@4.0.0
  - @matrix-widget-toolkit/react@2.0.4

## 2.1.0

### Minor Changes

- 9486231: Remove usage of lodash and replace split with `Intl.Segmenter().segment()` which bumps Firefox requirements to 125 and Chrome to at least 87

### Patch Changes

- 094aa47: Update default primary and error colors to match current Element Web theme.
- cde8b5b: Align avatar colours with current Element Web

## 2.0.6

### Patch Changes

- 55d42f1: Fix the esm exports and lodash exports
- Updated dependencies [55d42f1]
  - @matrix-widget-toolkit/react@2.0.3
  - @matrix-widget-toolkit/api@3.4.2

## 2.0.5

### Patch Changes

- f00e7cf: Migrate to vitejs and vitest
- Updated dependencies [f00e7cf]
  - @matrix-widget-toolkit/react@2.0.2
  - @matrix-widget-toolkit/api@3.4.1

## 2.0.4

### Patch Changes

- 858d70c: Apply further fixes to the popover elements in fullscreen mode

## 2.0.3

### Patch Changes

- ed8bafa: Ensure that popover elements are also visible in fullscreen at all times

## 2.0.2

### Patch Changes

- 9a54c89: Update to MUI 6 and latest React / Redux dependencies
- Updated dependencies [9a54c89]
  - @matrix-widget-toolkit/react@2.0.1

## 2.0.1

### Patch Changes

- 793cd5e: Bump @mui/icons-material from 5.16.0 to 5.16.1
  Bump @mui/material from 5.16.0 to 5.16.1
  Bump @mui/utils from 5.16.0 to 5.16.1
- 5568f40: Bump i18next from 23.11.5 to 23.12.1
- Updated dependencies [fac0c61]
  - @matrix-widget-toolkit/api@3.3.2

## 2.0.0

### Major Changes

- 71bd53c: Upgrade to React 18

### Patch Changes

- Updated dependencies [71bd53c]
  - @matrix-widget-toolkit/react@2.0.0

## 1.2.1

### Patch Changes

- 6d13ea0: Bump `@mui/icons-material` from 5.15.5 to 5.15.14
- 6d13ea0: Bump `@mui/utils` from 5.15.5 to 5.15.14
- 6d13ea0: Bump `@mui/material` from 5.15.5 to 5.15.14

## 1.2.0

### Minor Changes

- edf1d71: Adds an example of how to use the Widget API for file uploads to the media repository

## 1.1.6

### Patch Changes

- cabc33d: Switched Node.js version to 20. We encourage all consuming projects to also switch to this version.
- Updated dependencies [cabc33d]
  - @matrix-widget-toolkit/react@1.0.6
  - @matrix-widget-toolkit/api@3.2.2

## 1.1.5

### Patch Changes

- 27f067b: Bump `i18next-browser-languagedetector` 7.0.2 to 7.1.0.
- 82f6369: Bump `@fontsource/inter` 5.0.2 to 5.0.8.
- f0cb7b9: Bump `react-i18next` 12.3.1 to 13.1.2.
- 1adbbd5: Bump `@mui/material` from 5.13.4 to 5.14.5.
- 1adbbd5: Bump `@mui/icons-material` from 5.11.16 to 5.14.3.
- 3a0e972: Bump `i18next` from 22.5.1 to 23.4.4.
- 53ac3ba: Bump `@mui/utils` from 5.13.1 to 5.14.5.

## 1.1.4

### Patch Changes

- b9464f2: Bump `@fontsource/inter` 4.5.15 to 5.0.2.
- dbcd147: Bump `react-i18next` 12.2.0 to 12.3.1.
- 05f5772: Bump `i18next-browser-languagedetector` 7.0.1 to 7.0.2.
- d1d4e55: Sort the emoji font families last.
- 338ec6c: Bump `@emotion/cache` from 11.10.5 to 11.11.0.
- 7f767e7: Bump `@emotion/react` from 11.10.5 to 11.11.1.
- 380109a: Bump `@emotion/styled` from 11.10.5 to 11.11.0.
- 9e8e0ca: Bump `@mui/material` from 5.12.0 to 5.13.4.
- 0122c04: Bump `i18next` from 22.4.14 to 22.5.1.
- c74da76: Bump `@mui/utils` from 5.12.0 to 5.13.1.
- Updated dependencies [cd3d072]
- Updated dependencies [f65e688]
  - @matrix-widget-toolkit/api@3.2.1

## 1.1.3

### Patch Changes

- dc4b321: Bump `@mui/icons-material` from 5.11.0 to 5.11.16.
- 6ab8ca1: Bump `react-i18next` from 12.0.0 to 12.2.0.
- cf34f21: Bump `@emotion/styled` from 11.10.5 to 11.10.6.
- c66f556: Bump `@fontsource/inter` from 4.5.14 to 4.5.15
- 6ab8ca1: Bump `i18next-resources-to-backend` from 1.0.0 to 1.1.3.
- a021ec7: Bump `matrix-widget-api` from 1.1.1 to 1.3.1.
- 0019bb6: Bump `@mui/utils` from 5.11.2 to 5.12.0.
- fb88430: Bump `@mui/material` from 5.11.3 to 5.12.0.
- 6ab8ca1: Bump `i18next` from 22.0.4 to 22.4.14.
- 8fef193: Bump `@emotion/react` from 11.10.5 to 11.10.6.
- Updated dependencies [a021ec7]
- Updated dependencies [a021ec7]
  - @matrix-widget-toolkit/api@3.2.0
  - @matrix-widget-toolkit/react@1.0.5

## 1.1.2

### Patch Changes

- b69a2d5: Fix issue with generated avatar URLs.

## 1.1.1

### Patch Changes

- 7d9c65b: Forward `ref` in `<ElementAvatar>`.

## 1.1.0

### Minor Changes

- d9a69d4: Add a new `<ElementAvatar>` component for displaying user and room avatars in
  the style of Element.

### Patch Changes

- bd1bab6: Set a custom border color for tables.

## 1.0.7

### Patch Changes

- Updated dependencies [df0fef9]
  - @matrix-widget-toolkit/api@3.0.0
  - @matrix-widget-toolkit/react@1.0.4

## 1.0.6

### Patch Changes

- Updated dependencies [aa806cf]
- Updated dependencies [6584d71]
  - @matrix-widget-toolkit/api@2.0.0
  - @matrix-widget-toolkit/react@1.0.3

## 1.0.5

### Patch Changes

- 83f3d48: Bump `@mui/icons-material` from 5.10.9 to 5.11.0.
- fe75f29: Bump `@mui/utils` from 5.10.9 to 5.11.2.
- b7b5759: Bump `@mui/material` from 5.10.12 to 5.11.3.

## 1.0.4

### Patch Changes

- 60d11a8: Improve styling of dialogs in the scroll mode "body".
- ce7037f: Check base language instead of the full string.

## 1.0.3

### Patch Changes

- 120709f: Fix backdrop color in dark mode.

## 1.0.2

### Patch Changes

- 70499be: Bump `i18next-browser-languagedetector` from 6.1.8 to 7.0.1.
- c3618d3: Bump `i18next` from 21.10.0 to 22.0.2 and related dependency.
- 08baf5a: Bump `@mui/icons-material` from 5.10.3 to 5.10.9.
- dd7703a: Bump `i18next` from 22.0.2 to 22.0.4.
- 2fa555f: Bump `i18next-browser-languagedetector` from 6.1.5 to 6.1.8.
- a2ece30: Bump `@mui/utils` from 5.10.6 to 5.10.9.
- 5dc160d: Bump `@emotion/cache` from 11.10.3 to 11.10.5.
- 0c6d595: Bump `react-use` from 17.3.2 to 17.4.0.
- 832d4eb: Bump `@fontsource/inter` from 4.5.12 to 4.5.14.
- 37c6a57: Bump `@mui/utils` from 5.10.6 to 5.10.9.
- d30c0d6: Bump `@emotion/react` from 11.10.4 to 11.10.5.
- f1f2a11: Bump `@emotion/styled` from 11.10.4 to 11.10.5.
- Updated dependencies [0c6d595]
  - @matrix-widget-toolkit/react@1.0.2

## 1.0.1

Initial release
