# 🧹 eslint-config-tailor

Shared ESLint configuration for projects at tailor — supports TypeScript, React, and Prettier.

## 📦 Installation

In your project root, install the config and required peer dependencies:

### With npm

```bash
npm install --save-dev eslint-config-tailor eslint eslint-plugin-react eslint-plugin-prettier eslint-config-prettier @typescript-eslint/parser @typescript-eslint/eslint-plugin
```

### With pnpm

```bash
pnpm add -D eslint-config-tailor eslint eslint-plugin-react eslint-plugin-prettier eslint-config-prettier @typescript-eslint/parser @typescript-eslint/eslint-plugin
```

### With yarn

```bash
yarn add --dev eslint-config-tailor eslint eslint-plugin-react eslint-plugin-prettier eslint-config-prettier @typescript-eslint/parser @typescript-eslint/eslint-plugin
```

---

## 🛠️ Usage

In your project, create or update your ESLint config file:

### `.eslintrc.js`

```js
module.exports = {
  extends: ["eslint-config-tailor"],
};
```

With multiple configurations (e.g., `react`, `next`, `node`), you can also do:

```js
module.exports = {
  extends: ["eslint-config-tailor/react"],
};
```

---

## ✨ Features

- TypeScript support
- React + JSX support
- Prettier integration
- Common rules to enforce code quality

