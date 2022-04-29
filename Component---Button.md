# Button

Simple button component.

| Name  | Type  | Default  | Description  |
|---|---|---|---|
| disabled  | bool  | false  | If `true`, component is disabled.  |
| name  | string  |   |   |
| size  | string [sm, md, lg]  | md  | Sets the button size.  |
| style  | object  |   | Adds additional styles.  |
| text  | string  | string  | Sets the button text.  |
| type  | string  | button  | Sets the button type.  |
| variant  | string [contained] | contained  | Sets the base UI style. Only option at the moment is `contained`, but in future versions will include `outlined` and `text`.  |
| onClick  | func  |   | Pass a function to the native `onClick` property. |

## Examples
### Simple
```
<Button
 size="sm"
 text="Save"
 onClick={() => console.log("SAVED !")}
/>
```