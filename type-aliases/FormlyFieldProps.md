[**@withalleo/alleo-widget**](../README.md)

---

[@withalleo/alleo-widget](../globals.md) / FormlyFieldProps

# Type Alias: FormlyFieldProps

```ts
type FormlyFieldProps = {
    [K in keyof FormlyTemplateOptions as string extends K ? never : number extends K ? never : K]: FormlyTemplateOptions[K]
}
```

Template-specific options of a Formly field (`FormlyFieldConfig.props`): `FormlyTemplateOptions` without its index signature.
