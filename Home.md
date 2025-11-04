# Mini Interaction

> [!TIP]
> We recommend you to use TypeScript. For template, use our this repository: [Assistant](https://github.com/minesa-org/assistant)

`mini-interaction` is a lightweight toolkit that helps you ship Discord HTTP interaction handlers with almost zero setup. It takes care of:

- [x]   Loading slash-command definitions from your project (e.g. `src/commands/**`, `src/components/**`)
- [ ]  Registering your commands and linked-role metadata with Discord
- [x]  Validating Discord signatures
- [x]  Creating ready-to-use request handlers for Vercel (or any other Fetch/Node runtime)
