![](https://github.com/benhopper1/v3docs/blob/master/page_layout2.jpeg)
***
![](https://github.com/benhopper1/v3docs/blob/master/page_layout3.jpeg width="48")
***
<img src="https://github.com/benhopper1/v3docs/blob/master/page_layout3.jpeg" width="90%">
***
# Loader Widget:

***

var loaderWidget = new LoaderWidget(_options_, _pages_)

## OPTIONS:
* containerDiv:'#divInYourView'

***

## PAGES:
This information is used to load the init data or whatever from a modax that is using mavrick response.
This is where we can get information to populate select controls etc... , before the build of the html or DOM creates....

### page:{

containerType:'existingDivContainer'  // This is optional, default = 'silentAccordionContainer', view srcCode
containerExtraData:{}                // When specifying containerType, you can send data to the method..

route:public_path + 'modax/reports/AppointmentReports_Init'

transType:'post'

data:{params:{command:'read'}}

responseData:false

onPageLoading:function(page){}

onPageLoaded:function(page, responseData){}

### }
### sections:
This can be a normal json structure or a function returning the json structure. Using as a function allows the structure to be called after the init data is back from the page load. The function passes in page and the response data from the page's ajax response. This is important to be able to fill the select2 or whatever control may need data returned by ajax.
### function(page, ajaxResponse){}
OR
### {
### }

example:
```javascript
var loaderWidget = new LoaderWidget
	(
		{
			// -- OPTIONS HERE --------
			containerDiv:'#ReportContainer',
		},
		{
			// -- PAGES HERE --------
            appointmentReports:
				{
					page:
						{
							route:'...',
							transType:'post',
							data:{params:{command:'read'}},
							responseData:false,
							onPageLoading:function(page){},
							onPageLoaded:function(page, responseData){},
						},
					sections:function(selfPage, selfResponseData){
						var result = 
							{
								report:
									{
										type:'AccordionFormControl',
										title:'Appointment Reports',
										autoExpand:true,
										refKey:'apptReportForm',
										form:{ ... },
										fields: [{...},{...}],
									},
								anotherSection:{...},
								anotherSection2:{...},
							}
						return result;
					},
			anotherPage:{...},
			anotherPage2:{...},
		}
	);

```
***
## METHODS:

***
Used to extract the hash from the current url and load that particular page / tab.
```javascript
loadByUrlHash(){}
```
example:
```javascript
$(document).on('submenuClick',function(e, inHash){
	loaderWidget.load(inHash.replace('#', ''));
});
```


***
You will be providing the name to load that particular page / tab.
```javascript
load:function(name){}
```

example:
```javascript
//loads by hash or by first tab,
$(document).ready(function(){
	loaderWidget.loadByUrlHash();
});
```
***


## EVENTS:
## EXAMPLES: