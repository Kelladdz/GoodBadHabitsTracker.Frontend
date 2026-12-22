# Good Bad Habits Tracker · React client

Track habits you want to build or break. Pick a date on the calendar, record a result and add a comment for context. For time-based habits, use the stopwatch to measure elapsed time or the timer to count down to a goal.

This React 18 client uses Vite, Redux Toolkit and Chart.js. The [ASP.NET Core API](https://github.com/Kelladdz/GoodBadHabitsTracker.Backend) stores habit data and handles daily updates.

## Authentication and configuration

Review the [authentication hook](src/hooks/useAuth.js), [API calls](src/store/api/authApi.js) and [authentication actions](src/store/actions/authActions.js) for the environment variables used by the sign-in flow. Configure the local API URLs, Auth0 domain, audience, public client ID and callback URLs in `.env.local`.

Vite exposes `VITE_*` values to the browser. Never put a client secret in these variables. Any flow that requires a confidential client must handle its secret on the server.

## Local development

From the repository root, install the dependencies and start Vite.

```sh
npm install
npm run dev
```

Open the URL printed by Vite. Run `npm run lint` to check the source and `npm run build` to create a production bundle.

## License

MIT
