### Zimple

A simple frontend project built from scratch using **HTML, CSS, and TypeScript** — without a frontend framework.

The project uses a lightweight Node.js server with `tsx` to run the TypeScript entry point.

#### Tech Stack

* HTML
* CSS
* TypeScript
* Node.js
* `tsx`

#### Project Setup

#### 1. Create the Node.js Project

Create a new Node.js project in WebStorm.

```bash
npm init -y
```

#### 2. Configure ES Modules

Add the following to `package.json`:

```json
{
  "type": "module",
  "devDependencies": {
    "@types/node": "^20.10.0",
    "tsx": "^4.23.12",
    "typescript": "^5.3.3"
  }
}
```

#### 3. Add the Development Script

Add the `dev` script:

```json
{
  "scripts": {
    "dev": "tsx src/index.ts"
  }
}
```


#### 4. Project Structure

```text
zimple/
├── src/
│   └── index.ts
│
├── pages/
│   ├── index.html
│   └── style.css
│
├── package.json
└── tsconfig.json
```

#### 5. Install Dependencies

```bash
npm install
```

#### 6. Start the Development Server

```bash
npm run dev
```

The UI will be available at:

```text
http://localhost:3000
```

#### Purpose

The goal of Zimple is to demonstrate that a clean and interactive UI can be built using **plain HTML and CSS**, while **TypeScript handles the frontend logic**, without introducing a frontend framework.
