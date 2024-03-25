# Playwright Feature Migration Guide

## Migrating a file to use fixtures

Using fixtures allows us to let Playwright manage the browser context and page creation automatically and should be the preferred usage going forward.

> [!CAUTION]
> A file should be migrated all at once. Do __not__ mix using `createTestContext` and Playwright 
> fixtures. Doing so will have things running in different page contexts and will be confusing at best

### Replace Playwright import

Swap to using the custom civiform fixtures

```diff
-import {test, expect} from '@playwright/test'
+import {test, expect} from './support/civiform_fixtures'
```

### Remove `createTestContext` import

```diff
import {
-  createTestContext,
  loginAsAdmin,
  validateScreenshot,
} from './support'
```

### Remove `ctx` declaration

```diff
test.describe('normal question lifecycle', () => {
-  const ctx = createTestContext()
  ...
}
```

### Get fixtures from test callback

You can use any [built-in fixtures](https://playwright.dev/docs/test-fixtures#built-in-fixtures) along with the custom ones defined on the [CiviformFixtures](https://github.com/civiform/civiform/blob/aab2e2fde3575e11fe930dd4726fcabe398b5532/browser-test/src/support/civiform_fixtures.ts#L17) type

> [!IMPORTANT]
> Custom fixtures will not be accessible if the import is not changed

```diff
test.describe('normal question lifecycle', () => {
  const ctx = createTestContext()

-  test('sample question seeding works', async () => {
+  test('sample question seeding works', async ({page, adminQuestions}) => {
-    const {page, adminQuestions} = ctx
    ...
  })
```

### Clean up `ctx`

Make sure to remove any existing calls to `ctx` that may exist. You'll have compile errors to help track these down.

```diff
-await validateScreenshot(ctx.page, 'dev-tools-modal')
+await validateScreenshot(page, 'dev-tools-modal')
```

### Use of `beforeAll` and `afterAll`

The `beforeAll` and `afterAll` functions inherently cause tests to become less isolated by creating shared resources. The preference should be to use `beforeEach` and `afterEach`. If you need to assert multiple things on a page you so in the same `test` function.

> [!WARNING]
> The `beforeAll` and `afterAll` functions do not have access to the page object and many 
> other fixtures. If a page is truly needed you have to manually create one via the browser
> fixture. Aim to not do this.

### Tag Migrated Files

To make it easier to track make sure to tag the top level `test.describe` method(s) with a the `@uses-fixtures` tag. This will go away after all files are migrated.

```diff
-test.describe('Header', () => { }
+test.describe('Header', {tag: ['@uses-fixtures']}, () => { }
```

## Steps

Use the `test.step` function to wrap multiple lines together into a logical group. This is preferred to using comments as the steps will show up in Playwrights reporters (i.e. such as the trace file).

```diff
-test('Run a test', async ({page}) => {
-   // Create questions
-   const question1 = createQuestion1()
-   const question2 = createQuestion2()
-   const question3 = createQuestion3()
-   
-   // Add questions to program
-   addQuestionToProgram(question1)
-   addQuestionToProgram(question2)
-   addQuestionToProgram(question3)
-   
-   // Publish program
-   publishProgram()
-})
+test('Run a test', async ({page}) => {
+   await test.step('Create questions', async () => {
+       const question1 = createQuestion1()
+       const question2 = createQuestion2()
+       const question3 = createQuestion3()
+   })
+   
+   await test.step('Add to questions to program', async () => {
+       addQuestionToProgram(question1)
+       addQuestionToProgram(question2)
+       addQuestionToProgram(question3)
+   })
+   
+   await test.step('Publish program', async () => {
+       publishProgram()
+   })
+})
```
