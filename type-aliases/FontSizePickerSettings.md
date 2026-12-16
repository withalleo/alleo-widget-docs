[**@withalleo/alleo-widget**](../README.md)

---

[@withalleo/alleo-widget](../globals.md) / FontSizePickerSettings

# Type Alias: FontSizePickerSettings

```ts
type FontSizePickerSettings = {
    callbackOnFontSizeChange?: (fontSize: number | undefined) => void
    defaultFontSize?: number | null
    displayFontSizePickerButtonOnInit?: boolean
    label?: string
    sizes?: readonly number[]
    widgetContainerSelector?: string
}
```

Options for a font size picker. Sizes are in pixels.

## Properties

### callbackOnFontSizeChange?

```ts
callbackOnFontSizeChange?: (fontSize: number | undefined) => void;
```

#### Parameters

| Parameter  | Type                    |
| ---------- | ----------------------- |
| `fontSize` | `number` \| `undefined` |

#### Returns

`void`

---

### defaultFontSize?

```ts
defaultFontSize?: number | null;
```

Use null to leave the CSS-defined size in effect until a size is saved.

---

### displayFontSizePickerButtonOnInit?

```ts
displayFontSizePickerButtonOnInit?: boolean;
```

---

### label?

```ts
label?: string;
```

---

### sizes?

```ts
sizes?: readonly number[];
```

---

### widgetContainerSelector?

```ts
widgetContainerSelector?: string;
```
