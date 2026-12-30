# Dots & Boxes

Dots & Boxes is a browser-based implementation of the classic turn-based board game. Players place line segments on an 8x8 board, claim completed boxes, and compete against a computer opponent that selects its moves automatically.

## Key Features

- 8x8 Dots & Boxes board
- Human-versus-computer gameplay
- Automatic box completion and player color assignment
- Player and computer score tracking
- Computer move selection that prioritizes boxes with three completed sides
- Win, loss, and tie notifications
- All-time best score persistence with browser local storage
- Replay and game reset controls
- Loading and start-state feedback
- Responsive Chakra UI theme and SVG-based board rendering

## Tech Stack

- React 18
- React DOM 18
- TypeScript 5
- Vite 6
- Chakra UI 2
- Emotion 11
- Framer Motion 11
- Lodash 4
- ESLint 10
- CSS

## Folder / Project Structure

```text
.
├── .github/
│   └── workflows/
│       └── deploy.yml
├── public/
│   └── icon.svg
├── src/
│   ├── components/
│   │   ├── App.tsx
│   │   ├── Content.tsx
│   │   ├── Game.tsx
│   │   ├── Score.tsx
│   │   └── index.ts
│   ├── constants/
│   │   └── index.ts
│   ├── css/
│   │   └── style.css
│   ├── enums/
│   │   ├── EPlayer.ts
│   │   └── index.ts
│   ├── hooks/
│   │   ├── useApp.ts
│   │   ├── useCore.ts
│   │   ├── useDefaultValues.ts
│   │   ├── useGame.ts
│   │   ├── useLocalStorage.ts
│   │   ├── useToast.ts
│   │   ├── useToastValue.ts
│   │   └── index.ts
│   ├── interfaces/
│   ├── static/
│   ├── theme/
│   ├── type/
│   ├── utils/
│   └── index.tsx
├── .eslintrc.cjs
├── .prettierrc
├── index.html
├── package.json
├── package-lock.json
├── tsconfig.json
├── tsconfig.node.json
└── vite.config.ts
```

## Prerequisites

| Tool | Version |
| --- | --- |
| Node.js | 20 |
| npm | Not specified by the project |

## Local Installation & Setup

```bash
npm ci
npm run dev
```

The development server command is provided by Vite. No environment variables or additional setup are required.

## Available Scripts / Usage

| Command | Description |
| --- | --- |
| `npm ci` followed by `npm run build` | Installs dependencies from `package-lock.json` and creates the production build, matching the GitHub Actions deployment workflow. |
| `npm run dev` | Starts the Vite development server. |
| `npm run build` | Runs the TypeScript compiler and creates the production build in `dist`. |
| `npm run lint` | Runs the repository's configured ESLint command with zero warnings allowed. |
| `npm run preview` | Starts the Vite preview server for the production build. |

## Deployment

Pushes to the `main` branch trigger `.github/workflows/deploy.yml`. The workflow uses Node.js 20, installs dependencies with `npm ci`, runs `npm run build`, and deploys the generated `dist` directory to GitHub Pages.

## Production URL

https://rajparsaniya.github.io/dots-and-boxes/
