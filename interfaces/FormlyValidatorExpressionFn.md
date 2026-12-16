[**@withalleo/alleo-widget**](../README.md)

---

[@withalleo/alleo-widget](../globals.md) / FormlyValidatorExpressionFn

# Interface: FormlyValidatorExpressionFn\<T\>

Validator with an expression and an error message.

## Type Parameters

| Type Parameter                    |
| --------------------------------- |
| <a id="type-parameter-t"></a> `T` |

## Properties

| Property                                      | Type                                                                                                    |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| <a id="property-expression"></a> `expression` | \| `string` \| [`FormlyValidatorFn`](../type-aliases/FormlyValidatorFn.md)\<`T`\>                       |
| <a id="property-message"></a> `message`       | \| `string` \| ((`error`: `any`, `field`: `FormlyFieldConfig`) => `string` \| `Observable`\<`string`\>) |
