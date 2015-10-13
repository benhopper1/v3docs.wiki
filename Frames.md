***

# Using Frames:

Frames can be added to any form easily. Each frame has row and column. This defines its position with in the form. Frames also 
have other methods for hiding, transitions etc... The frame helps position the controls precisly on the form. It also alows for 
visual grouping, alignment, scaling.

***
### Getting started:
First thing is to add frames options to the content structure like:

```javascript
...
  content:
	{
		frames:
			[
				//############# ROW ##########
				// Centered with one column....
				{
					row:0, column:0,
					rowClass:'col-md-12 row-centered',class:'col-md-9 col-centered',
				},
				//############# ROW ##########
				//Another row with two columns
				{
					row:1, column:0,
					rowClass:'col-md-12',class:'col-md-6',
				},
				{
					row:1, column:1,
					class:'col-md-6',
				},
			],
		fields:[...],
		...
```

This gets the frames built and injected onto the form. Note each row can contain many columns and the rowClass should
only be placed in the first of every row(see above). The rowClass should contain the bootstrap col-md-? and this will
set the width of the row. The class:'????' sets the class for the column.

***

Now we are ready to instruct our controls where to be placed on the form. Directly on the form or into a frame that is on the form.
Very easily done by adding frame:{row:0,column:0}, to our field options on the specific control like:


```javascript
...
  content:
	{
		frames:
			[
				// -- Frame options --
			],
		fields
			[
				{frame:{row:0,column:0}, title:'Patient Id', name: "PatID", 	addClass:{'input':'mDescription'}, type: "text",  width: 65 , },
				{frame:{row:0,column:0}, title:'Phone', 	 name: "FormatPhone", 	addClass:{'input':'mDescription'}, width:'8%' , type: "text", subType: "TransferNumberControl",},
				{frame:{row:1,column:0}, title:'Cell Phone', name: "cellphone", 	addClass:{'input':'mDescription'}, width:'8%' , type: "text", subType: "TransferNumberControl",},
			],
		...
	}
```

Notice that you can add multiple controls to the same frame. That's all there is to it. Happy coding:)