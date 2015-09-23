![](http://10.135.5.101/alpha/public/assets/img/portal/relatient_logo.png)
[Controls](https://github.com/benhopper1/v3docs/wiki/Controls)

[LoaderWidget](https://github.com/benhopper1/v3docs/wiki/Loader-Widget)
# Overview
Everything belongs to an inhertance chain. So each control or class or whatever, can be extended into something
more specific. Like TransferNumberControl is inherited from TextControl. It has added masking and validation explicits. It 
also overrides the .getCrudCommon(). This is what gets called during a save. crudCommon is the data suited for database 
storage. Sometimes diplay may differ from storage format of the controls value. Like transfer number. The display value
looks like 1-256-777-8888 and the storage value is 12567778888. So it overrides the getCrudCommon, striping everything
but numeric characters. 

There are more complicated issues that the form and controls take care of. Case select2(MultiselectControl) needs to store the id
of the selected option, not the text. You set the field:{crud:'value',,,.....}. This just lets the control know that crud operations
will be using the id not the text. Also if you look at the jsgrid extend file. You will see an extend for multiselect. The database 
in the last case will be providing one id or a delimited list of ids. That id is usless being diplayed in a table cell. So we had to make the table smart enough
to go look this id up in a hash that gets provided in field:{items:[...]}

You might be wondering 'What in the world is getCrud-COMMON, COMMON ???'. Well common just means the common extraction of a value from html. Two ways to extract
a value from html, generally. Are:
getValue();
getText();
Some information get extracted from $('#hhh').text();
Or
$('#hhh').value(); Even somethings force you to $('sdfd').attr('value')
So both of these methods of extraction exist for all controls. But according to the type of 
control,, getCommonValue will get Overriden calling one or the other.
The programmer can call any of those but getCommonValue should be the safest or garaunteed value...

The select2 is a complicated case of extracting a value. It needs to extract the selected value. Or maybe it needs to extract the 
selected id. All the programer has to do is call the getCommonValue().

We should now be able to extend any of our controls and deliver more sophistication with less effort. Some point in the future I
would like to create an online form builder. A drag drop builder. 