# Controls

BaseControl
options:
refKey
refType
data
formHide
validator
{
enabled:true,
required:false,
},
br
class
labelClass
wrapClass
controlClass





## METHODS
***

```javascript
_maskInput:function(e, mask, maskOptions){}
```
Initiates the mask plugin on provided (e,) element. Override to do something better.

***
```javascript
validator:false,
```
This property gets set by getValidator()....Must read to understand nature of this...

***
```javascript
element:false,
```
This property gets set by createHtml()... usually element is the main div. Could use like: $(this.element).hide();
***
```javascript
getValidator:function(){}
```
Think singleton. Stores the only instance of validator class for this control. Creates the instance when
one does not exist.
***
```javascript
_executeValidation:function(){}
```
validates the value or data by calls to validation object..

***
```javascript
_onValidation:function(resultStructure){}
```
called after validation. This method then determins if pass/fail and then calls _onValidationError or _onValidationSuccess
***
```javascript
_onValidationError:function(resultStructure){}
```
called by _onValidation
***
```javascript
_onValidationSuccess:function(resultStructure){}
```
called by _onValidation
***
```javascript
_onValidationClear:function(resultStructure){}
```
***
```javascript
_clearValidationErrorsAndSuccess:function(){}
```
could be called by form during a clear.....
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
```javascript
clear:function(){}
```
This calls .clear() of all controls collected
***
```javascript
refresh:function(){}
```
ignore, will deprecate

***
```javascript
createHtml:function(){}
```
creates the html for the control and returns the div...Should be overrided by all controls..

***
```javascript
addToCoreCollection:function(){}
```
Put this instant into the CoreColllection(collection of every instant in the core)
might deprecate in favor of more accurate and grouped references..

***
```javascript
domReady:function(el){}
```
called once html injection has occured and now ready to install plugins or whatever...

***
```javascript
enterKey:function(e){}
```
Define how this control handles the enter key....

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

