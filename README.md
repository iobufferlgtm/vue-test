# vue-test

Minimal Vue test project pinned to Vue `3.4.27`.

## Run

```bash
npm install
npm run dev
```

The page contains a parent `App.vue` and three nested child components:

- `LevelOne.vue`
- `LevelTwo.vue`
- `LevelThree.vue`

`LevelThree.vue` emits an event that bubbles back through the component chain to `App.vue`.
