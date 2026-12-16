[**@withalleo/alleo-widget**](../README.md)

---

[@withalleo/alleo-widget](../globals.md) / AddWidgetOptions

# Type Alias: AddWidgetOptions

```ts
type AddWidgetOptions = {
    addToContainerId?: string
    flags?: Partial<Record<WidgetFlag, boolean>>
    position?: Coordinates | IPosition
    runActionsAfterCreation?: {
        effectId: string
        params?: Record<string | number, any>
    }[]
    size?: Size
}
```

Options for adding a widget to the board.

## Properties

### addToContainerId?

```ts
addToContainerId?: string;
```

Id of the container the new widget is added to.

---

### flags?

```ts
flags?: Partial<Record<WidgetFlag, boolean>>;
```

Widget flags set on the new widget (e.g. `CommonWidgetFlag.WidgetInitiallyConfigured`).

---

### position?

```ts
position?: Coordinates | IPosition;
```

Board position of the new widget.

---

### runActionsAfterCreation?

```ts
runActionsAfterCreation?: {
  effectId: string;
  params?: Record<string | number, any>;
}[];
```

Action effects of the new widget, run in order once the widget has loaded.

#### effectId

```ts
effectId: string
```

#### params?

```ts
params?: Record<string | number, any>;
```

---

### size?

```ts
size?: Size;
```

Size of the new widget.
