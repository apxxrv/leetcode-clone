# Coding practice platform

An experiment in building a coding practice site with React, TypeScript and Firebase. [Open the frontend](https://leetcode-clone-topaz.vercel.app/).

## Project goals

 - Users should be able to sign in
 - Users should be able to list all the problem statements
 - Users should be able to submit solutions and get back results
 - Users should get points based on how fast their submission was
 - Global leaderboard which contains daily, weekly, monthly and all time rankers

## Local development

Run `npm ci` and `npm run dev` in `frontend/`. The `/problems` and `/activity` routes are handled by React Router. For a Vercel deployment, set the root directory to `frontend/` so its rewrite rules apply to direct links and reloads.

The backend has a separate dependency tree. Run `npm ci` and `npm run build` in `backend/functions/` to compile it. Building the frontend alone does not provision authentication, a database or grading services.
