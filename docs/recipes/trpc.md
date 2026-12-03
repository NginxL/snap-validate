# tRPC

Validate tRPC procedure input with snap-validate. tRPC accepts any [Standard Schema](https://standardschema.dev) in `.input()`, so invalid input is rejected before your procedure runs.

_Tested with @trpc/server 11.23 and snap-validate 0.5.1._

## Install

```bash
npm install snap-validate @trpc/server
```

## Procedure with validated input

```js
import { initTRPC } from '@trpc/server';
import { validators, toStandardSchema } from 'snap-validate';

const t = initTRPC.create();

const signupInput = toStandardSchema({
  email: validators.email,
  phone: (value) => validators.phone(value, 'international'),
  password: validators.password
});

export const appRouter = t.router({
  signup: t.procedure.input(signupInput).mutation(({ input }) => {
    // input.email is already trimmed and lowercased
    return createUser(input);
  })
});
```

Invalid input fails with a `BAD_REQUEST` error. On the server, `error.cause.issues` lists every problem:

```js
[
  { message: 'Invalid email format', path: ['email'] },
  { message: 'Invalid phone number format', path: ['phone'] },
  { message: 'Password must be at least 8 characters', path: ['password'] }
]
```

## Send field errors to the client

By default tRPC only sends the client the first message (`'Invalid email format'`). To send every error, grouped by field, add an error formatter:

```js
const t = initTRPC.create({
  errorFormatter({ shape, error }) {
    const issues =
      error.code === 'BAD_REQUEST' && Array.isArray(error.cause?.issues)
        ? error.cause.issues
        : null;

    const fieldErrors = {};
    for (const issue of issues ?? []) {
      const field = String(issue.path?.[0] ?? '_form');
      (fieldErrors[field] ||= []).push(issue.message);
    }

    return {
      ...shape,
      data: { ...shape.data, fieldErrors: issues ? fieldErrors : null }
    };
  }
});
```

The client then gets:

```js
error.data.fieldErrors;
// {
//   email: ['Invalid email format'],
//   password: ['Password must be at least 8 characters', ...]
// }
```

## TypeScript

Without a type, `input` is `unknown`. Pass your input type to `toStandardSchema` (snap-validate 0.5.1 or later):

```ts
interface SignupInput {
  email: string;
  phone: string;
  password: string;
}

const signupInput = toStandardSchema<SignupInput>({ /* same fields */ });

t.procedure.input(signupInput).mutation(({ input }) => {
  input.email; // string
});
```

The type is a promise you make: snap-validate checks the values at runtime, but it can't check that the type matches your validators.
