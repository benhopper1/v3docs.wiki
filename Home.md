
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
route:public_path + 'modax/reports/AppointmentReports_Init'

transType:'post'

data:{params:{command:'read'}}

responseData:false

onPageLoading:function(page){}

onPageLoaded:function(page, responseData){}

### }
### sections:{

### }




***
## METHODS:

## EVENTS:
## EXAMPLES: