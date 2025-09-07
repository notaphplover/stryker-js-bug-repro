## Steps to reproduce the issue

1. Install dependencies

```
pnpm install
```

2. Build source files

```
pnpm run build
```

3. Run mutation tests

```
pnpm run test:mutation
```

### Expected behavior

I expect no mutant survives for the following block (src/index.ts, lines 32-34):

```ts
    for (const specProperty of Reflect.ownKeys(spec) as (keyof TRelation)[]) {
      this.#relationToModelsMaps[specProperty] = new Map();
    }
```

### Actual behavior

A mutant survives for the given block:

```diff
-    for (const specProperty of Reflect.ownKeys(spec) as (keyof TRelation)[]) {
-      this.#relationToModelsMaps[specProperty] = new Map();
-    }
+    for (const specProperty of Reflect.ownKeys(spec) as (keyof TRelation)[]) {}
```

### Context

Applying the suggested git diff and running tests results in failing tests:

```
 FAIL   Unit  src/index.spec.ts > OneToManyMapStar > .set > when called
TypeError: Cannot read properties of undefined (reading 'get')
 ❯ OneToManyMapStar.#buildOrGetRelationModels src/index.ts:177:47
    175|   ): TModel[] {
    176|     let models: TModel[] | undefined =
    177|       this.#relationToModelsMaps[relationKey].get(relationValue);
       |                                               ^
    178| 
    179|     if (models === undefined) {
 ❯ OneToManyMapStar.add src/index.ts:44:37
 ❯ src/index.spec.ts:625:26

⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[11/11]⎯


 Test Files  1 failed (1)
      Tests  15 skipped (15)
   Start at  11:42:49
   Duration  419ms (transform 108ms, setup 0ms, collect 75ms, tests 9ms, environment 0ms, prepare 149ms)

 ELIFECYCLE  Test failed. See above for more details.
```
