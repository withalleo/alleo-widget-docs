[**@withalleo/alleo-widget**](../README.md)

---

[@withalleo/alleo-widget](../globals.md) / WidgetActionEffectError

# Class: WidgetActionEffectError

Thrown when a widget was added to the board, but running its action effects after creation failed.
The widget stays on the board, and the effects that already ran are not undone.

## Extends

- `Error`

## Constructors

### Constructor

```ts
new WidgetActionEffectError(
   message: string,
   widgetId: string,
   effectId: string,
   completedEffectIds: string[],
   cause?: unknown
): WidgetActionEffectError;
```

#### Parameters

| Parameter            | Type       | Description                                                                              |
| -------------------- | ---------- | ---------------------------------------------------------------------------------------- |
| `message`            | `string`   | -                                                                                        |
| `widgetId`           | `string`   | Id of the created widget.                                                                |
| `effectId`           | `string`   | Id of the action effect that failed, or undefined when the effects did not load in time. |
| `completedEffectIds` | `string`[] | Ids of the action effects that ran successfully before the failure.                      |
| `cause?`             | `unknown`  | The original error, if any.                                                              |

#### Returns

`WidgetActionEffectError`

#### Overrides

`Error.constructor`

## Properties

### cause?

```ts
readonly cause?: unknown;
```

The original error, if any.

#### Inherited from

`Error.cause`

---

### completedEffectIds

```ts
readonly completedEffectIds: string[];
```

Ids of the action effects that ran successfully before the failure.

---

### effectId

```ts
readonly effectId: string;
```

Id of the action effect that failed, or undefined when the effects did not load in time.

---

### widgetId

```ts
readonly widgetId: string;
```

Id of the created widget.
