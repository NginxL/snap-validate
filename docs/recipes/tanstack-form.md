# TanStack Form

Validate a TanStack Form with snap-validate's presets. TanStack Form accepts [Standard Schema](https://standardschema.dev) validators directly, so you pass the schema to the form and each field gets its own errors.

_Tested with @tanstack/react-form 1.33 and snap-validate 0.5.1. TanStack Form v2 is in alpha and changes the `validators` syntax; this recipe targets the stable v1._

## Install

```bash
npm install snap-validate @tanstack/react-form
```

## Sign-up form

```jsx
import { useForm } from '@tanstack/react-form';
import { validators, toStandardSchema, safeParse } from 'snap-validate';

const signupFields = {
  email: validators.email,
  phone: (value) => validators.phone(value, 'international'),
  password: validators.password
};
const signupSchema = toStandardSchema(signupFields);

export function SignupForm() {
  const form = useForm({
    defaultValues: { email: '', phone: '', password: '' },
    validators: { onChange: signupSchema },
    onSubmit: ({ value }) => {
      // TanStack Form submits the raw values. To get the cleaned values
      // (trimmed, lowercased email), run them through safeParse:
      const { data } = safeParse(signupFields, value);
      console.log(data);
    }
  });

  return (
    <form
      onSubmit={(e) => {
        e.preventDefault();
        form.handleSubmit();
      }}
      noValidate
    >
      <form.Field name="email">
        {(field) => (
          <>
            <label htmlFor={field.name}>Email</label>
            <input
              id={field.name}
              type="email"
              value={field.state.value}
              onBlur={field.handleBlur}
              onChange={(e) => field.handleChange(e.target.value)}
            />
            <FieldErrors errors={field.state.meta.errors} />
          </>
        )}
      </form.Field>

      {/* phone and password fields follow the same pattern */}

      <button type="submit">Create account</button>
    </form>
  );
}

// Schema errors are issue objects ({ message, path }), not strings.
function FieldErrors({ errors }) {
  if (!errors.length) return null;
  return <p role="alert">{errors.map((error) => error.message).join(', ')}</p>;
}
```

Typing `ana@` into the email field gives:

```js
field.state.meta.errors; // [{ message: 'Invalid email format', path: ['email'] }]
```

A field can have several errors at once, for example a short password: `'Password must be at least 8 characters'` and `'Password must contain at least one uppercase letter'`.

## Watch out for

- **Display `error.message`.** TanStack's own docs show `errors.join(', ')`, which works for string errors. With any Standard Schema, errors are objects, so `join` would print `[object Object]`.
- **Submitted values are raw.** TanStack Form doesn't apply schema transforms to the submitted value. Use `safeParse` as above when you need the cleaned data.

## TypeScript

```tsx
interface Signup {
  email: string;
  phone: string;
  password: string;
}

const signupSchema = toStandardSchema<Signup>(signupFields);

const form = useForm({
  defaultValues: { email: '', phone: '', password: '' } as Signup,
  validators: { onChange: signupSchema }
});
```

TanStack Form checks that the schema's input type matches your form values, so pass the type parameter (snap-validate 0.5.1 or later).
