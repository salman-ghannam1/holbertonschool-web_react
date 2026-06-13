# TypeScript

## Overview

This project introduces the core concepts of TypeScript and demonstrates how static typing can improve JavaScript applications.

The project covers:

- Interfaces
- Classes
- Functions
- Type aliases
- Union types
- Literal types
- Namespaces
- Declaration Merging
- Ambient Declarations
- Nominal Typing using Brands

---

## Learning Objectives

By completing this project, I learned how to:

- Define and use interfaces
- Create and implement classes
- Use readonly and optional properties
- Create function interfaces
- Extend interfaces
- Work with union types
- Create type guards
- Use string literal types
- Create ambient declarations (`.d.ts`)
- Use namespaces
- Merge declarations across multiple files
- Apply nominal typing using brand properties

---

## Project Structure

```text
TypeScript/
│
├── task_0/
│   └── Student interface and DOM manipulation
│
├── task_1/
│   ├── Teacher interface
│   ├── Director interface
│   ├── Function interfaces
│   └── StudentClass
│
├── task_2/
│   ├── Advanced types
│   ├── Type predicates
│   └── Literal types
│
├── task_3/
│   ├── Ambient namespaces
│   ├── Type declarations
│   └── CRUD library integration
│
├── task_4/
│   ├── Namespaces
│   ├── Declaration merging
│   └── Subject classes
│
└── task_5/
    └── Brand convention and nominal typing
```

---

## Technologies Used

- TypeScript
- Webpack
- ESLint
- Jest
- ts-loader

---

## Installation

Install dependencies:

```bash
npm install
```

Build the project:

```bash
npm run build
```

Run development server:

```bash
npm run start-dev
```

Run tests:

```bash
npm test
```

---

## Concepts Covered

### Interfaces

Used to define contracts for objects and classes.

```ts
interface Teacher {
  firstName: string;
  lastName: string;
}
```

---

### Function Interfaces

Used to define the shape of functions.

```ts
interface PrintTeacherFunction {
  (firstName: string, lastName: string): string;
}
```

---

### Type Guards

Used to narrow types safely.

```ts
employee is Director
```

---

### String Literal Types

Restrict values to specific strings.

```ts
type Subjects = "Math" | "History";
```

---

### Ambient Declarations

Used to provide type information for JavaScript libraries.

```ts
crud.d.ts;
```

---

### Namespaces

Used to organize related types and classes.

```ts
namespace Subjects {}
```

---

### Declaration Merging

Allows TypeScript to merge multiple declarations with the same name.

```ts
interface Teacher {
  firstName: string;
}

interface Teacher {
  lastName: string;
}
```

---

### Nominal Typing

Implemented using brand properties.

```ts
interface MajorCredits {
  credits: number;
  brand: "Major";
}
```

---

## Author

Salman Almutairi
Holberton School Student
