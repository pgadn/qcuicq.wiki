Simple button component.

## Props

| Name  | Type  | Default  | Description  |
|---|---|---|---|
| disabled  | `bool`  | false  | If `true`, component is disabled.  |
| name  | `string`  |   | Provides a name to the button element  |
| size  | `string` <br /><sub>[sm, md, lg]</sub>  | md  | Sets the button size.  |
| style  | `object`  |   | Use to add or override default styles.  |
| text  | `string`  | string  | Sets the button text.  |
| type  | `string`  | button  | Sets the button type.  |
| variant  | `string` <sub>[contained]</sub> | contained  | Sets the base UI style. Only option at the moment is `contained`, but in future versions will include `outlined` and `text`.  |
| onClick  | `func`  |   | Passes a function to the native `onClick` property. <br /><br /> **Signature:** <br /> <sub>`function(event: object) => void`</sub> <br /> _event:_ Event source of the callback. |

## Examples
### Simple
```
<Button
 size="sm"
 text="I Agree"
 onClick={() => console.log("SAVED !")}
/>

<Button
 text="I Agree"
 onClick={() => console.log("SAVED !")}
/>

<Button
 size="lg"
 text="I Agree"
 onClick={() => console.log("SAVED !")}
/>
```
The above example will result to the following:

[[/assets/img/button/small.png|Small Button]]
[[/assets/img/button/medium.png|Medium Button]]
[[/assets/img/button/large.png|Large Button]]