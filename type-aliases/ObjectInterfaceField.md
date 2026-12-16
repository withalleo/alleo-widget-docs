[**@withalleo/alleo-widget**](../README.md)

---

[@withalleo/alleo-widget](../globals.md) / ObjectInterfaceField

# Type Alias: ObjectInterfaceField

```ts
type ObjectInterfaceField = {
    acceptedFileTypes?: ObjectInterfaceFileType[]
    acceptedObjectTypes?: ObjectInterfaceObjectType[]
    description?: FreeText
    enum?: (string | number)[]
    integer?: boolean
    items?: ObjectInterfaceField
    maximum?: number
    maxLength?: number
    minimum?: number
    nullAccepted?: boolean
    pattern?: string
    properties?: Record<IdLike, ObjectInterfaceField>
    transparentAllowed?: boolean
    type: ObjectInterfaceValueType
}
```

Schema of a nested property or array item inside an object or array setting.

## Properties

### acceptedFileTypes?

```ts
acceptedFileTypes?: ObjectInterfaceFileType[];
```

---

### acceptedObjectTypes?

```ts
acceptedObjectTypes?: ObjectInterfaceObjectType[];
```

---

### description?

```ts
description?: FreeText;
```

---

### enum?

```ts
enum?: (string | number)[];
```

---

### integer?

```ts
integer?: boolean;
```

---

### items?

```ts
items?: ObjectInterfaceField;
```

---

### maximum?

```ts
maximum?: number;
```

---

### maxLength?

```ts
maxLength?: number;
```

---

### minimum?

```ts
minimum?: number;
```

---

### nullAccepted?

```ts
nullAccepted?: boolean;
```

---

### pattern?

```ts
pattern?: string;
```

---

### properties?

```ts
properties?: Record<IdLike, ObjectInterfaceField>;
```

---

### transparentAllowed?

```ts
transparentAllowed?: boolean;
```

---

### type

```ts
type: ObjectInterfaceValueType
```
