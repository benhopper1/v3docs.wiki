### How To Extended Controls
Why would I extend a control?
To create specific behavior. This is a place where we can create default options, specific validation calls etc. Saves us a 
lot of time and space. This helps us cut down on the amount of options and callbacks being written over and over. Should be considered
once you notice redundant efferts.

Case Transfer Phone Number,
Used everywhere, has specific masking, specific validation, input from user, value differs 
between storage and display(12564662496 / 1-256-466-2496 ).

I could use the normal textControl or extend textControl into a new class....
If I use the normal textControl I will have to incude several callbacks, masking options, validation options etc.. each
and everytime I use textControl for a transferNumber. An exuasting idea and lots of debug time.

Here is an example of the extend:
```javascript
//==================================================================
//--  TRANSFER NUMBER CONTROL (Extending TextControl)  -------------
//==================================================================
var TransferNumberControl;
(function($, parent){
	parent = new parent();
	TransferNumberControl = function(inOptions){ 
		this.options = $.extend(true, {}, parent.options,
			{

				name:false,
				width:false,
				class:'',
				items:false,
				mask:{
						maskInput:'1-000-000-0000',
						placeholder: '_-___-___-____',
					},
				validator:
					{
						enabled:true, type:'transferNumber',
						onValidation:function(resultStructure){
							// --- we could do something here ---
						}
					},

			},inOptions
		);
		this.init();
	}
	
	TransferNumberControl.inheritsFrom( parent );
	TransferNumberControl.prototype = $.extend(TransferNumberControl.prototype, 
		{

			//OVERRIDE, lets get rid of non numeric chars for storage only
			getCrudCommon:function(){
				var currentValue = this.getCommonValue();
				return currentValue.replace(/[^\d]/g,'');
			},
			//OVERRIDE, lets force validation also, when input is not from user...
			setValue:function(inValue){
				if(this.element){$(this.element).val(inValue).attr('value', inValue);	}
				//force mask to be added after new data inserted to input...
				$(this.element).trigger('keyup');
				this._executeValidation();
			},

		}
	);
})(jQuery, TextControl);

```

Notice we overRode getCrudCommon, setValue and added the specific options for a transferNumber.

Here is an example of its use:

...
```javascript
fields:
	[
			//-- TRANSFER NUMBER ----------------------------------------
			{ 	br:true, title:'Transfer Phone Number', class:'col-sm-6', labelClass:'', wrapClass:'', controlClass:'', 
				name: "TransferPhone", type: "text", subType: "TransferNumberControl",
			},
	]
```
Note the subType. We specify a sub type which informs the form to create an instance of TransferNumberControl versus using
text. The reason we could not just use type is because of situations where a table would also use this same option to
create an entry inside of a table. The table does not create an instance of the control but uses type:'' to decide how
to display the fields value. Every time a table is used there also is a form so these have to work together from the same options.
