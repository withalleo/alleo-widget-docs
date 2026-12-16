[**@withalleo/alleo-widget**](../README.md)

---

[@withalleo/alleo-widget](../globals.md) / WidgetCreatorHelper

# Class: WidgetCreatorHelper

Helps adding widgets and services from the widget library to the board.

## Constructors

### Constructor

```ts
new WidgetCreatorHelper(): WidgetCreatorHelper;
```

#### Returns

`WidgetCreatorHelper`

## Methods

### addWidget()

```ts
static addWidget(widget: string | WidgetLibraryItem, options?: AddWidgetOptions): Promise<IBoardObject>;
```

Adds a widget or service from the widget library to the board.

#### Parameters

| Parameter  | Type                                                                    | Description                                                                                  |
| ---------- | ----------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `widget`   | `string` \| [`WidgetLibraryItem`](../type-aliases/WidgetLibraryItem.md) | The library item, or a widget file id, or the name of the widget in the library.             |
| `options?` | [`AddWidgetOptions`](../type-aliases/AddWidgetOptions.md)               | Position, target container, size, widget flags, and action effects to run on the new widget. |

#### Returns

`Promise`\<`IBoardObject`\>

The created board object.

#### Throws

If a file id is given that is not in the widget library.

#### Throws

If the widget was added, but its action effects don't load in time, or a requested action effect is not found or fails. It holds the widget id, the failed effect id, and the effects that already ran.

---

### getWidgetLibrary()

```ts
static getWidgetLibrary(): Promise<WidgetLibraryItem[]>;
```

Returns the widgets and services available in the widget library.

#### Returns

`Promise`\<[`WidgetLibraryItem`](../type-aliases/WidgetLibraryItem.md)[]\>

The widget library list; services are marked with `service: true`.
