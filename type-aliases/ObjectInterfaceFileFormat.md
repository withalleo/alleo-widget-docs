[**@withalleo/alleo-widget**](../README.md)

---

[@withalleo/alleo-widget](../globals.md) / ObjectInterfaceFileFormat

# Type Alias: ObjectInterfaceFileFormat

```ts
type ObjectInterfaceFileFormat = {
    agentNotes: FreeText[]
    description: FreeText
    hasBoardObject: boolean
    id: IdLike
    name: FreeText
    onePerBoard: boolean
    resizeable: boolean
    service: boolean
    settings: Record<IdLike, ObjectInterfaceSetting>
    writeTogether?: IdLike[][]
}
```

Structure of a widget's `public/assets/interface.json` file.

## Properties

### agentNotes

```ts
agentNotes: FreeText[];
```

---

### description

```ts
description: FreeText
```

---

### hasBoardObject

```ts
hasBoardObject: boolean
```

---

### id

```ts
id: IdLike
```

---

### name

```ts
name: FreeText
```

---

### onePerBoard

```ts
onePerBoard: boolean
```

---

### resizeable

```ts
resizeable: boolean
```

---

### service

```ts
service: boolean
```

---

### settings

```ts
settings: Record<IdLike, ObjectInterfaceSetting>
```

---

### writeTogether?

```ts
writeTogether?: IdLike[][];
```
