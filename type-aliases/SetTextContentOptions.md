[**@withalleo/alleo-widget**](../README.md)

---

[@withalleo/alleo-widget](../globals.md) / SetTextContentOptions

# Type Alias: SetTextContentOptions

```ts
type SetTextContentOptions = {
    append?: boolean
    format?: Html | Text | Markdown
    lineSeparator?: string
}
```

Options for setting text content.

## Properties

### append?

```ts
append?: boolean;
```

---

### format?

```ts
format?:
  | Html
  | Text
  | Markdown;
```

---

### lineSeparator?

```ts
lineSeparator?: string;
```

Separator used to join lines in text labels and value widgets. Defaults to a space.
