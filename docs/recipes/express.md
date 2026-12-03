# Express

Validate Express request bodies with snap-validate. Express has no built-in schema support, so this recipe uses a small middleware built on `safeParseAsync`.

_Tested with express 5.3 and snap-validate 0.5.1. The middleware also works with Express 4._

## Install

```bash
npm install snap-validate express
```

## Middleware

```js
import express from 'express';
import { validators, safeParseAsync } from 'snap-validate';

// Validates req.body against a snap-validate schema. On success, replaces
// req.body with the cleaned data; on failure, responds 400 with field errors.
const validateBody = (schema) => async (req, res, next) => {
  const result = await safeParseAsync(schema, req.body ?? {});
  if (!result.success) {
    return res.status(400).json({ errors: result.error.fieldErrors });
  }
  req.body = result.data;
  next();
};

const signupSchema = {
  email: validators.email,
  phone: (value) => validators.phone(value, 'international'),
  password: validators.password
};

const app = express();
app.use(express.json());

app.post('/signup', validateBody(signupSchema), (req, res) => {
  // req.body.email is already trimmed and lowercased
  res.status(201).json({ created: req.body.email });
});

app.listen(3000);
```

Posting `{ "email": "ana@", "phone": "0412", "password": "hunter2" }` returns `400`:

```json
{
  "errors": {
    "email": ["Invalid email format"],
    "phone": ["Invalid phone number format"],
    "password": [
      "Password must be at least 8 characters",
      "Password must contain at least one uppercase letter"
    ]
  }
}
```

A request with no body gets a `400` listing the required fields, not a crash.

## Async checks

`safeParseAsync` runs async rules too, so database checks fit in the same schema:

```js
const signupSchema = {
  email: (value) =>
    validators.email(value).customAsync(async (email) => {
      const taken = await db.users.exists({ email });
      return !taken || 'An account with this email already exists';
    }),
  password: validators.password
};
```

## Validating query strings and route params

The same middleware works on other parts of the request. Validate `req.query` or `req.params` by passing them to `safeParseAsync` instead of `req.body`. Keep in mind that query values are always strings.
