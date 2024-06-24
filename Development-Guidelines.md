Welcome to our development guidelines! This document provides an overview of the tech stacks and best practices for `JavaScript` and `Python` developers in our team. Whether you're working on front-end interfaces or back-end services, this guide will help you maintain consistency and quality across our projects.

## Javascript Developer

### Tech Stack

![TechStack](https://github.com/intelligent-investors/intelligent-investors/assets/1780281/3bb53b74-e1db-48a3-880a-4816ddab0ee2)

#### JavaScript

* **Node.js:** A JavaScript runtime built on Chrome's V8 engine, enabling server-side scripting and building scalable network applications. It supports non-blocking, event-driven architecture, making it efficient for handling concurrent operations.

* **npm (Node Package Manager):** A package manager for JavaScript that facilitates the installation and management of libraries and dependencies. It allows sharing and reuse of code through a registry, streamlining project development.

* **Babel:** A JavaScript compiler that enables the use of next-gen JavaScript features by transforming ES6+ code into a backwards-compatible version. It supports plugins and presets for various code transformations, enhancing code maintainability.

* **Jest:** A JavaScript testing framework developed by Facebook, providing a simple API for writing tests with an emphasis on simplicity. It supports features like snapshot testing, mocking, and coverage reports, ensuring code reliability.

* **React:** A JavaScript library for building user interfaces, maintained by Facebook, that enables the creation of reusable UI components. It uses a virtual DOM for efficient rendering and updates, improving performance and development speed.

#### HTML/CSS

* **Ant Design (antd):** A design system and React UI library developed by Ant Financial, providing a comprehensive set of high-quality components and design guidelines. It focuses on improving user experience and interface design, offering consistency and aesthetics.

#### Content

* **MDX (Markdown for the Component Era):** An extension of Markdown that allows embedding JSX components, enabling writing rich content with React components. It supports dynamic content and interactive documentation, enhancing documentation capabilities.

* **Docusaurus:** An open-source documentation framework developed by Facebook that facilitates building, deploying, and maintaining documentation websites. It supports versioning, translations, and integrating custom React components, making it ideal for project documentation.


# Testing

### Write Test

Write test file with naming convention `ComponentName.test.js`

## Run Test

```
npm test
```

### Test Example

Please take a look at this file https://github.com/intelligent-investors/intelligent-investors/blob/main/website/src/components/SampleComponent.test.js

## Python Developer

* Coding Style
  * Comment: Google Style