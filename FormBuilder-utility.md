## FormBuilder
A unified component that renders a form according to the data passed via props.

In order to use the component, you're gonna need:
1. Import `FormBuilder` itself
2. Import `FormBuilderTypes`

```typescript
import { FormBuilder, FormByuilderTypes } from "@/utils"
```
_______

### Form Component
```jsx
<FormBuilder.Form<Meeting>
	formProps={{ name: 'reportForm' }}
	fields={getReportFormFields(students as FormBuilderTypes.SelectOption[])}
	schema={reportSchema}
	onSubmit={handleSaveMeeting}
/>
```

- `Meeting` is the type of the entity that would be created by the `FormBuilder`
- `formProps` - you can pass any additional props that should be applied to the `<form>` tag
- `fields` - array of objects with the type `Field`
  ```typescript
  type Field = {
	type: FIELD_TYPES
	name: string
	label?: string
	value?: string | number
	defaultValue?: string
	placeholder?: string
	required?: boolean
	options?: SelectOption[]
  }
  ```
- `schema` - `yup` schema for validating the fields of the form
-`onSubmit` -  this callback function will be called by the form submit; it receives the values, which will be type-checked by the type you assigned to the form component.

_______

### Input Component

```jsx
<FormBuilder.Input
  type={FormBuilderTypes.FIELD_TYPES.MULTI_SELECT}
  label={label}
  defaultValue={defaultValue}
  options={options} 
  value={value}
  control={control} 
  doRegister={() => register(fieldName, { ...restProps })} 
  classes={classes} 
  error={errors?.[fieldName] as FieldError}
/>
```

- pass **`options` prop**, ONLY if the `type` is `SELECT` or `MULTI_SELECT`
- pass **`control` prop** ONLY if the `type` is `MULTI_SELECT`. The value for it is the control function you receive from `useForm` hook
- **`doRegister` prop** - is simply a call of the `register` function from the `useForm` return statement
- **`classes` prop** - you can use your own or the default classes, which can be accessed like `FormBuilder.defaultClasses`
 