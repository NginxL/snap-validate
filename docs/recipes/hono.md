# Hono

Validate Hono request bodies with snap-validate using Hono's [Standard Schema](https://standardschema.dev) validator middleware.

_Tested with hono 4.13, @hono/standard-validator 0.4 and snap-validate 0.5.1._

## Install

```bash
npm install snap-validate hono @hono/standard-validator
```

## Validated route

```js
import { Hono } from 'hono';
import { sValidator } from '@hono/standard-validator';
import { validators, toStandardSchema } from 'snap-validate';

const signupBody = toStandardSchema({
  email: validators.email,
  phone: (value) => validators.phone(value, 'international'),
  password: validators.password
});

// Turn validation failures into { fieldErrors } instead of the default
// response, which echoes the submitted data (including the password).
const validateJson = (schema) =>
  sValidator('json', schema, (result, c) => {
    if (!result.success) {
      const fieldErrors = {};
      for (const issue of result.error) {
        const field = String(issue.path?.[0] ?? '_form');
        (fieldErrors[field] ||= []).push(issue.message);
      }
      return c.json({ fieldErrors }, 400);
    }
  });

const app = new Hono();

app.post('/signup', validateJson(signupBody), (c) => {
  const body = c.req.valid('json'); // email trimmed and lowercased
  return c.json({ created: body.email }, 201);
});

export default app;
```

Posting `{ "email": "ana@", "phone": "0412", "password": "hunter2" }` returns `400`:

```json
{
  "fieldErrors": {
    "email": ["Invalid email format"],
    "phone": ["Invalid phone number format"],
    "password": [
      "Password must be at least 8 characters",
      "Password must contain at least one uppercase letter"
    ]
  }
}
```

## Why the custom error handler

You can use `sValidator('json', signupBody)` on its own, but its default `400` response includes the submitted body under `data`. For a sign-up or login route that means sending the user's password back in the response, and into any logs that record responses. The handler above returns only the error messages.

## TypeScript

Pass your body type so `c.req.valid('json')` is typed (snap-validate 0.5.1 or later):

```ts
interface SignupBody {
  email: string;
  phone: string;
  password: string;
}

const signupBody = toStandardSchema<SignupBody>({ /* same fields */ });
```
