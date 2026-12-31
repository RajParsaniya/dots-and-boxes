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
- Emotion
- Framer Motion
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
│   └── *.svg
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
│   │   ├── index.ts
│   │   ├── useApp.ts
│   │   ├── useCore.ts
│   │   ├── useDefaultValues.ts
│   │   ├── useGame.ts
│   │   ├── useLocalStorage.ts
│   │   ├── useToast.ts
│   │   └── useToastValue.ts
│   ├── interfaces/
│   │   ├── IBox.ts
│   │   ├── IBoxValue.ts
│   │   ├── IDot.ts
│   │   ├── ILocalStorage.ts
│   │   ├── IMove.ts
│   │   ├── IPath.ts
│   │   └── index.ts
│   ├── static/
│   │   └── index.ts
│   ├── theme/
│   │   ├── button.ts
│   │   ├── color.ts
│   │   ├── index.ts
│   │   ├── link.ts
│   │   └── text.ts
│   ├── type/
│   │   └── index.ts
│   ├── utils/
│   │   ├── ArrayUtils.ts
│   │   ├── index.ts
│   │   ├── JsonUtils.ts
│   │   └── StringUtils.ts
│   └── index.tsx
├── .eslintrc.cjs
├── .gitignore
├── .prettierrc
├── LICENSE
├── README.md
├── index.html
├── package.json
├── package-lock.json
├── tsconfig.json
├── tsconfig.node.json
└── vite.config.ts
```

## Prerequisites

- Node.js 20
- npm

## Local Installation & Setup

Run these commands from the repository root:

```bash
npm ci
npm run dev
```

Vite starts the local development server and prints the local address in the terminal.

## Environment Variables

No environment variables are required or referenced by this project.

## Available Scripts / Usage

| Command | Description |
| --- | --- |
| `npm run dev` | Starts the Vite development server. |
| `npm run build` | Runs strict TypeScript compilation and creates the production build in `dist`. |
| `npm run lint` | Runs ESLint across TypeScript and TypeScript React files. |
| `npm run preview` | Previews the production build locally. |

The GitHub Actions deployment workflow runs `npm ci` followed by `npm run build`.

## Deployment

The repository uses a GitHub Actions workflow that deploys the Vite build output to GitHub Pages. A deployment runs on pushes to `main` and can also be started manually from the Actions tab.

## Production URL

https://rajparsaniya.github.io/dots-and-boxes
