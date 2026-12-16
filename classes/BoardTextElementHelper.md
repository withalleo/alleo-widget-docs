[**@withalleo/alleo-widget**](../README.md)

---

[@withalleo/alleo-widget](../globals.md) / BoardTextElementHelper

# Class: BoardTextElementHelper

Provides utilities for reading and writing text content from various board objects.

Handles text extraction and manipulation across multiple object types including containers,
sticky notes, notepads, text labels, and text-based widgets. Supports multiple formats
(plain text, HTML, Markdown) and provides consistent APIs for heterogeneous object types.
Essential for widgets that need to process or generate text content from board objects.

## Example

```typescript
// Check if object supports text operations
const obj = BoardObjectHelper.getBoardObjectById(objectId)
if (BoardTextElementHelper.isSupported(obj)) {
    // Get text content
    const texts = await BoardTextElementHelper.getTextContent(obj, {
        format: TextInputFormat.Text,
    })
    console.log('Text:', texts.join('\n'))

    // Set text content
    await BoardTextElementHelper.setTextContent(obj, ['New content'], {
        format: TextInputFormat.Text,
        append: false,
    })
}

// Extract text from container and all children
const containerText = await BoardTextElementHelper.getTextContent(containerObj)
```

## Constructors

### Constructor

```ts
new BoardTextElementHelper(): BoardTextElementHelper;
```

#### Returns

`BoardTextElementHelper`

## Methods

### getTextContent()

```ts
static getTextContent(object: RealIBoardObject, options?: GetTextContentOptions): Promise<string[]>;
```

Extracts text content from a board object in the specified format.

Recursively extracts text from containers (including child objects), retrieves
content from notepads, sticky notes, text labels, and text-based widgets.
Returns an array of text strings, one per object or content section.

#### Parameters

| Parameter  | Type                                                                | Description                            |
| ---------- | ------------------------------------------------------------------- | -------------------------------------- |
| `object`   | [`RealIBoardObject`](../interfaces/RealIBoardObject.md)             | The board object to extract text from. |
| `options?` | [`GetTextContentOptions`](../type-aliases/GetTextContentOptions.md) | Configuration for text extraction.     |

#### Returns

`Promise`\<`string`[]\>

Array of text strings extracted from the object and its children.

#### Static

---

### isSupported()

```ts
static isSupported(object: RealIBoardObject): boolean;
```

Determines if a board object supports text content operations.

Checks if the object is one of the supported types: Container, StickyNote, Text label,
Notepad, or text-based widgets (string, number, boolean). Use this before attempting
text operations to ensure compatibility.

#### Parameters

| Parameter | Type                                                    | Description                                 |
| --------- | ------------------------------------------------------- | ------------------------------------------- |
| `object`  | [`RealIBoardObject`](../interfaces/RealIBoardObject.md) | The board object to check for text support. |

#### Returns

`boolean`

True if text operations are supported, false otherwise.

#### Static

---

### setTextContent()

```ts
static setTextContent(
   object: RealIBoardObject,
   text: string[],
   options?: SetTextContentOptions
): Promise<void>;
```

Sets the text content of a board object.

#### Parameters

| Parameter  | Type                                                                | Description                           |
| ---------- | ------------------------------------------------------------------- | ------------------------------------- |
| `object`   | [`RealIBoardObject`](../interfaces/RealIBoardObject.md)             | The board object.                     |
| `text`     | `string`[]                                                          | The text content to set.              |
| `options?` | [`SetTextContentOptions`](../type-aliases/SetTextContentOptions.md) | The options for setting text content. |

#### Returns

`Promise`\<`void`\>

#### Throws

Will throw an error if the object type is unsupported for writing text content.

---

### subscribeToTextChanges()

```ts
static subscribeToTextChanges(object: RealIBoardObject, callback: () => void): () => void;
```

Listens for text edits on the underlying Fabric object.

For a container, also listens to every object inside it, and checks every 2 seconds whether objects were added,
removed, or reordered; such a change also calls the callback.

#### Parameters

| Parameter  | Type                                                    | Description                           |
| ---------- | ------------------------------------------------------- | ------------------------------------- |
| `object`   | [`RealIBoardObject`](../interfaces/RealIBoardObject.md) | Linked board object.                  |
| `callback` | () => `void`                                            | Function to call for each edit event. |

#### Returns

A function that removes the listeners, or undefined if the object cannot be observed.

() => `void`
