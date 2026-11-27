# Task List (React Native + TypeScript)

A small mobile task list built with Expo and React Native, written in TypeScript. You add tasks from a modal and tap a task to remove it.

## Features

- Add tasks through a modal input (`TaskInput`)
- Show tasks in a `FlatList`, which handles long lists efficiently
- Tap a task to delete it, with an Android ripple and a pressed-state style
- Typed props for all components (`types.d.ts`)

## Tech stack

React Native 0.72 · Expo SDK 49 · TypeScript

## Project structure

```
App.tsx                  # state, modal toggle, list
components/
├── TaskInput.tsx        # modal with text input
└── TaskItem.tsx         # pressable list item
types.d.ts               # shared prop types
```

## Run locally

```bash
npm install
npm start          # then scan the QR code with Expo Go
npm run android    # or: npm run ios / npm run web
```
