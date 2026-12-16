[**@withalleo/alleo-widget**](../README.md)

---

[@withalleo/alleo-widget](../globals.md) / FontSizePickerHelper

# Class: FontSizePickerHelper

Adds a toolbar dropdown that saves the selected font size as a shared number and applies it in pixels through a CSS custom property.

A saved size takes precedence over the configured default, even when it falls between dropdown choices.
The helper uses 16 pixels when no default is supplied. Pass `defaultFontSize: null` to let CSS determine the size
until a selection is saved.

## Remarks

- Create the helper once after the target element exists. Create it immediately after `FontPickerHelper` to place the two controls together.
- When replacing an existing control, reuse its shared field and original default so existing widgets retain their sizing.
  Pass `WidgetSettings.settings.DefaultFontSize` as a default when the widget exposes that setting in its manifest.
- Choose presets that fit the target element. For wrapping labels, use a unitless line height and check the smallest
  supported widget height with the largest preset. Use `callbackOnFontSizeChange` to remeasure layout when needed.

## Examples

**Add the default picker and apply its CSS property**

```ts
import { FontPickerHelper, FontSizePickerHelper } from 'alleoWidgetUtils'

new FontPickerHelper()
new FontSizePickerHelper()
```

```css
.widget-container.example-widget .label {
    font-size: var(--widget-font-size, 16px);
    line-height: 1.2;
}
```

**Replace an existing font-size control while keeping its saved values**

```ts
import { FontSizePickerHelper, WidgetSettings } from 'alleoWidgetUtils'

new FontSizePickerHelper('fontSize', '--widget-font-size', {
    defaultFontSize: WidgetSettings.settings.DefaultFontSize ?? 20,
    sizes: [14, 16, 18, 20, 22, 24],
})
```

## Constructors

### Constructor

```ts
new FontSizePickerHelper(
   handle?: string,
   CSSVariable?: string,
   settings?: FontSizePickerSettings
): FontSizePickerHelper;
```

#### Parameters

| Parameter      | Type                                                                  | Default value                        | Description                                                                                                                                                                                                                  |
| -------------- | --------------------------------------------------------------------- | ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `handle?`      | `string`                                                              | `FontSizePickerHelper.defaultHandle` | Shared field used to store and sync the size. Defaults to `font-size-selector-size`.                                                                                                                                         |
| `CSSVariable?` | `string`                                                              | `FontSizePickerHelper.defaultCSS`    | CSS custom property to update with the size in pixels. Defaults to `--widget-font-size`.                                                                                                                                     |
| `settings?`    | [`FontSizePickerSettings`](../type-aliases/FontSizePickerSettings.md) | `{}`                                 | Overrides the default size, dropdown choices, label, target selector, or initial toolbar visibility. The target defaults to `.widget-container`. The change callback runs after the CSS update for local and remote changes. |

#### Returns

`FontSizePickerHelper`

#### Throws

If the widget has no DOM or the container cannot be found.

## Properties

### defaultCSS

```ts
readonly static defaultCSS: "--widget-font-size" = '--widget-font-size';
```

Default CSS custom property for the font size.

---

### defaultHandle

```ts
readonly static defaultHandle: "font-size-selector-size" = 'font-size-selector-size';
```

Default shared field for the font size.

## Accessors

### fontSize

#### Get Signature

```ts
get fontSize(): number;
```

Returns the current size in pixels, or undefined when CSS determines the size.

##### Returns

`number`

## Methods

### setButtonVisible()

```ts
setButtonVisible(visible: boolean): void;
```

Shows or hides the toolbar dropdown.

#### Parameters

| Parameter | Type      | Description                   |
| --------- | --------- | ----------------------------- |
| `visible` | `boolean` | Whether to show the dropdown. |

#### Returns

`void`

---

### setFontSize()

```ts
setFontSize(fontSize: number): Promise<void>;
```

Saves the font size as a shared number.

#### Parameters

| Parameter  | Type     | Description                      |
| ---------- | -------- | -------------------------------- |
| `fontSize` | `number` | Positive, finite size in pixels. |

#### Returns

`Promise`\<`void`\>

A promise that resolves when the value is saved.

#### Throws

If the size is invalid or the write fails.
