[**@withalleo/alleo-widget**](../README.md)

---

[@withalleo/alleo-widget](../globals.md) / HelpButtonHelper

# Class: HelpButtonHelper

Manages a "Help" button that displays markdown documentation in a dialog.

Provides an easy way to add contextual help documentation to widgets by displaying
markdown files in a formatted dialog. Automatically handles button creation, dialog
display, and markdown rendering. Supports custom help file locations and can be
configured through deployment settings.

## Example

```typescript
// Basic usage with default help file location
const helpButton = new HelpButtonHelper()

// Custom help file URL
const customHelp = new HelpButtonHelper({
    mdUrl: 'https://example.com/docs/widget-help.md',
})

// Without automatic button creation
const manualHelp = new HelpButtonHelper({
    doNotAddButton: true,
    id: 'custom-help',
})
// Later, manually show help
manualHelp.showHelp()
```

## Constructors

### Constructor

```ts
new HelpButtonHelper(settings?: HelpButtonHelperSettings): HelpButtonHelper;
```

#### Parameters

| Parameter   | Type                       |
| ----------- | -------------------------- |
| `settings?` | `HelpButtonHelperSettings` |

#### Returns

`HelpButtonHelper`

## Accessors

### button

#### Get Signature

```ts
get button(): ContextMenuButtonDefinition;
```

Returns the definition of the help button for the context menu.

##### Returns

`ContextMenuButtonDefinition`

The button definition.

---

### helpFileUrl

#### Get Signature

```ts
get helpFileUrl(): string;
```

##### Returns

`string`

## Methods

### addButton()

```ts
addButton(): void;
```

Adds the help button to the context menu if conditions are met.

#### Returns

`void`

#### Throws

If the DOM is not available.

---

### destroy()

```ts
destroy(): void;
```

Destroys the current instance by removing its associated context menu button and
every service object settings field recorded by addButton from the haptic object if they exist.

#### Returns

`void`

Does not return a value.

---

### getHtmlHelpContent()

```ts
getHtmlHelpContent(): Promise<string>;
```

Converts the markdown help content to HTML.

#### Returns

`Promise`\<`string`\>

The HTML content as a string.

---

### getMarkdownHelpContent()

```ts
getMarkdownHelpContent(): Promise<string>;
```

Fetches the markdown content for the help file.

#### Returns

`Promise`\<`string`\>

The markdown content as a string.

#### Throws

If the fetch request fails.

---

### getSettingsButton()

```ts
getSettingsButton(label?: string, buttonOptions?: FormButtonHelperSettings): FormlyFieldConfig<FormlyFieldProps>;
```

Creates a settings button with the provided label and options.

#### Parameters

| Parameter        | Type                                                                      | Default value | Description                        |
| ---------------- | ------------------------------------------------------------------------- | ------------- | ---------------------------------- |
| `label?`         | `string`                                                                  | `...`         | The label for the button.          |
| `buttonOptions?` | [`FormButtonHelperSettings`](../type-aliases/FormButtonHelperSettings.md) | `undefined`   | Additional options for the button. |

#### Returns

`FormlyFieldConfig`\<[`FormlyFieldProps`](../type-aliases/FormlyFieldProps.md)\>

The configuration for the settings button.

---

### showHelp()

```ts
showHelp(): Promise<void>;
```

Displays the help dialog with the help content.
Tracks the button click event and shows the dialog with the help content.

#### Returns

`Promise`\<`void`\>

---

### getMdRenderer()

```ts
static getMdRenderer(): Promise<any>;
```

#### Returns

`Promise`\<`any`\>

---

### openFormWithoutPrimaryButton()

```ts
static openFormWithoutPrimaryButton<FormlyDialogModel extends Record<string, any> = Record<string, any>>(settings: FormlyDialogSettings<FormlyDialogModel>): Promise<false | "" | FormlyDialogModel>;
```

Opens a form dialog without a primary button.

#### Type Parameters

| Type Parameter                                                                                          | Default type                | Description |
| ------------------------------------------------------------------------------------------------------- | --------------------------- | ----------- |
| <a id="type-parameter-formlydialogmodel"></a> `FormlyDialogModel` _extends_ `Record`\<`string`, `any`\> | `Record`\<`string`, `any`\> |             |

#### Parameters

| Parameter  | Type                                          | Description                  |
| ---------- | --------------------------------------------- | ---------------------------- |
| `settings` | `FormlyDialogSettings`\<`FormlyDialogModel`\> | The settings for the dialog. |

#### Returns

`Promise`\<`false` \| `""` \| `FormlyDialogModel`\>

The result of the dialog.
