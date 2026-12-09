# Contributing to Docume

Thanks for your interest in contributing to Docume! This guide explains how to get started.

## Before You Start

1. Check the [existing issues](https://github.com/Abdullatheef01/Docume/issues) to see if your idea or bug is already reported.
2. If not, open a new issue and describe the problem or feature.
3. Comment on the issue and wait to be assigned before you start working on it.

## Project Structure

```
Docume/
├── client/   # React + Vite + Tailwind frontend
└── server/   # Express + MongoDB backend
```

## Setup

1. Fork the repository and clone your fork:
   ```bash
   git clone https://github.com/<your-username>/Docume.git
   cd Docume
   ```
2. Install and run the client:
   ```bash
   cd client
   npm install
   npm run dev
   ```
3. Install and run the server (in a new terminal):
   ```bash
   cd server
   npm install
   npm run dev
   ```
4. Create a `.env` file in each folder if needed. Never commit `.env` files or secret keys.

## Making Changes

1. Create a new branch from `main`:
   ```bash
   git checkout -b fix/short-description
   ```
2. Make your changes. Keep each pull request focused on one issue.
3. Make sure the client builds without errors:
   ```bash
   cd client
   npm run build
   ```
4. Commit with a clear message, for example:
   ```
   feat: add loading skeleton for badges
   fix: correct scroll bar size in badge picker
   docs: update contributing guide
   ```
5. Push your branch and open a pull request.

## Pull Request Guidelines

- Reference the issue in the description, for example `Closes #1`.
- Describe what you changed and why.
- Add screenshots or a short recording for any UI change.
- Make sure there is no layout break on mobile and desktop.

## Updating the Changelog

Every pull request that changes how Docume looks or works must add one line to the `## [Unreleased]` section of [CHANGELOG.md](CHANGELOG.md).

- Put it under the right heading: `Added` (new feature), `Changed` (updated behavior or UI), `Fixed` (bug fix) or `Removed`.
- Write it in one short sentence, for example: `- Loading skeleton for badges in the badge picker.`
- Docs-only or typo changes do not need a changelog entry.

## Reporting Bugs

When you open a bug issue, please include:

- What you expected to happen and what happened instead
- Steps to reproduce
- Browser and device
- Screenshots, if helpful

Thanks again for helping make Docume better!