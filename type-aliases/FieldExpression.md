[**@withalleo/alleo-widget**](../README.md)

---

[@withalleo/alleo-widget](../globals.md) / FieldExpression

# Type Alias: FieldExpression\<T = `any`\>

```ts
type FieldExpression<T = any> = string | ((field: FormlyFieldConfig) => T) | Observable<T> | Signal<T>
```

A value or an expression (string, function, Observable, or Signal) evaluated against the field.

## Type Parameters

| Type Parameter                    | Default type |
| --------------------------------- | ------------ |
| <a id="type-parameter-t"></a> `T` | `any`        |
