````markdown
# Installation Guide

Welcome to the **TypeScript Installation Guide**.  
This page will help you set up TypeScript on your system and get started quickly.

---

## Prerequisites
Before installing TypeScript, ensure you have the following installed:
- [Node.js](https://nodejs.org/) (version 12 or above recommended)
- npm (comes bundled with Node.js)

---

## Installation Steps

### 1. Install Globally
To install TypeScript globally so it can be used in any project:
```bash
npm install -g typescript
````

Verify the installation:

```bash
tsc -v
```

You should see the installed TypeScript version.

---

### 2. Install Locally in a Project

For project-specific installations:

```bash
npm install --save-dev typescript
```

Add a `tsconfig.json` file to configure the TypeScript compiler:

```bash
npx tsc --init
```

---

### 3. Using TypeScript

* Compile a file:

  ```bash
  tsc index.ts
  ```
* Watch for changes:

  ```bash
  tsc -w
  ```

---

## IDE Support

TypeScript integrates with many editors, but **Visual Studio Code** provides the best built-in support.

---

