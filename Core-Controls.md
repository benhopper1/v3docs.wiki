# Core Controls


NOTE:
The best part about using these controls is they provide good references to itself and the other controls, forms etc..
To get a feel for the refs avaiable just:
```javascript
console.dir(formRef);
```
Inside of a callback.....


All the controls use the same base class 'BaseControl' So they have a very similiar if not exact interface.



***

## ButtonControl
This control is used to display a button/icon/button with icon/button with icon and caption
Also has a nice call back when clicked, passing instances refs of the form, button. And html element to button.
### options
(options not listed in base control options)
```javascript
{

				// this control sends all html that forms needs
				htmlReady:true,

				//caption inside button
				buttonCaption:'myButton',

				//label used by form, beside or above button
				labelCaption:'myCaption',

				// class specific to button
				buttonClass:'',

				// class specific to button
				iconClass:'',
				icon:false, // left / right

}
```

Example:
```javascript
	{ 	name: "printSetupBut", addClass:{'.form-group':'col-md-4', 'a':'button button-rounded button-primary button-small'}, 
		wrapClass:'col-md-4', labelClass:'', title:'Print Setup Sheet', labelHide:true, seeTitle:true, type: "button",
		onClick:function(e, el, inValue, buttonRef, formRef){
			window.open(inValue);
		},
	},
```