[Goto the core controls](https://github.com/benhopper1/v3docs/wiki/Core-Controls)
# Controls

BaseControl
```javascript
options:
	{
		name:false,
		width:false,

		//use with caution, this tells form not add label and container with this control,
		//you have to send the full build and that is trickey,, sugestion, leave this false
		// unless you have great need.
		htmlReady:false,

		//used by CoreCollection Object,,,,Usful for ref querying....
		refKey:'general',
		refType:'unknown',
		
		//here just for you, use for whatever....
		data:{},

		//Will not display on a form, gets ignored ....
		formHide:false,
		//Will not display on a table, gets ignored ....
		tableHide:false,

		//validator options, each control gets its own validator object....
		validator:
			{
				enabled:true,
				required:false,
			},

		//when on a form this puts a line break after the html $('<div></div>');;;;;
		br:false,

		//differes between cntrols but normally the container get this.
		class:'',
		//labels class.....
		labelClass:'col-sm-1',
		//wraper around the control div
		wrapClass:'col-sm-6',
		//controls class....
		controlClass:'',

		//Callbacks---------------------------------------
		onLoad:  function(){},
		onClick: function(el, commonValue, value, text){},
		onFocus: function(el, commonValue, value, text){},
		onBlur:  function(el, commonValue, value, text){},
		onChange:  function(el, commonValue, value, text){},
	}

```






## METHODS
***

Initiates the mask plugin on provided (e,) element. Override to do something better.

```javascript
_maskInput:function(e, mask, maskOptions){}
```

***
This property gets set by getValidator()....Must read to understand nature of this...

```javascript
validator:false,
```

***
This property gets set by createHtml()... usually element is the main div. Could use like: $(this.element).hide();

```javascript
element:false,
```
***
Think singleton. Stores the only instance of validator class for this control. Creates the instance when
one does not exist.
```javascript
getValidator:function(){}
```
***
validates the value or data by calls to validation object..
```javascript
_executeValidation:function(){}
```

***
called after validation. This method then determins if pass/fail and then calls _onValidationError or _onValidationSuccess
```javascript
_onValidation:function(resultStructure){}
```
***
called by _onValidation
```javascript
_onValidationError:function(resultStructure){}
```
***
called by _onValidation
```javascript
_onValidationSuccess:function(resultStructure){}
```
***
```javascript
_onValidationClear:function(resultStructure){}
```
***
could be called by form during a clear.....
```javascript
_clearValidationErrorsAndSuccess:function(){}
```
***
```javascript
toString:function(){ }
```
***
```javascript
init:function(){}
```
***
```javascript
toJson:function(){}
```
***
Clears the control.
```javascript
clear:function(){}
```
***
ignore, will deprecate
```javascript
refresh:function(){}
```

***
creates the html for the control and returns the div...Should be overrided by all controls..
```javascript
createHtml:function(){}
```

***
Put this instant into the CoreColllection(collection of every instant in the core)
might deprecate in favor of more accurate and grouped references..
```javascript
addToCoreCollection:function(){}
```

***
called once html injection has occured and now ready to install plugins or whatever...
```javascript
domReady:function(el){}
```

***
Define how this control handles the enter key....
```javascript
enterKey:function(e){}
```

***
```javascript
setText:function(inValue){}
```
$(this.element).value(theVal)

***
```javascript
getText:function(){}
```
$(this.element).value()

***
```javascript
setValue:function(inValue){}
```

***
```javascript
getValue:function(){}
```

***
```javascript
getCrudText:function(){}
```

***
```javascript
getCrudValue:function(){}
```
***
```javascript
getCrudCommon:function(){}
```
***
```javascript
getJdata:function(idOrNameString, textOrValueStr){}
```
***
```javascript
setCommonValue:function(inValue){}
```
***
```javascript
getCommonValue:function(){}
```
***
```javascript
getElement:function(){}
```

***
```javascript
_setup:function(el, cssClassIdentifier){}
```
***
```javascript
setDisabled:function(disable){}
```
***
```javascript
destroy:function(){}
```
***
```javascript
hide:function(){}
```
***
```javascript
show:function(){}
```

