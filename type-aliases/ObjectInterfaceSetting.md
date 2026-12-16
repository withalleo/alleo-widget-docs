[**@withalleo/alleo-widget**](../README.md)

---

[@withalleo/alleo-widget](../globals.md) / ObjectInterfaceSetting

# Type Alias: ObjectInterfaceSetting

```ts
type ObjectInterfaceSetting = {
    canReset?: boolean
    description: FreeText
    hidden?: boolean
    readonly?: boolean
    runtime?: boolean
    usedWhen?: ObjectInterfaceUsedWhen
    viewerWritable?: boolean
} & (
    | {
          type: 'boolean'
      }
    | {
          enum?: string[]
          examples?: string[]
          maxLength?: number
          nullAccepted?: boolean
          pattern?: string
          type: 'string'
      }
    | {
          enum?: number[]
          examples?: number[]
          exclusiveMinimum?: number
          integer?: boolean
          maximum?: number
          minimum?: number
          type: 'number'
      }
    | {
          examples?: string[]
          transparentAllowed: boolean
          type: 'color'
      }
    | {
          examples?: string[]
          type: 'url'
      }
    | {
          acceptedFileTypes: ObjectInterfaceFileType[]
          type: 'fileId'
      }
    | {
          acceptedObjectTypes: ObjectInterfaceObjectType[]
          type: 'objectId'
      }
    | {
          properties?: Record<IdLike, ObjectInterfaceField>
          type: 'object'
      }
    | {
          examples?: unknown[][]
          items: ObjectInterfaceField
          maxItems?: number
          type: 'array'
      }
)
```

Schema of one widget setting, discriminated by its `type`.

## Type Declaration

### canReset?

```ts
canReset?: boolean;
```

### description

```ts
description: FreeText
```

### hidden?

```ts
hidden?: boolean;
```

### readonly?

```ts
readonly?: boolean;
```

### runtime?

```ts
runtime?: boolean;
```

### usedWhen?

```ts
usedWhen?: ObjectInterfaceUsedWhen;
```

### viewerWritable?

```ts
viewerWritable?: boolean;
```
