# Loader Widget:
var loaderWidget = new LoaderWidget(_options_, _pages_)

## OPTIONS:
* containerDiv:'#divInYourView'

## PAGES:
route:public_path + 'modax/reports/AppointmentReports_Init'
transType:'post',
data:{params:{command:'read'}},
responseData:false,
onPageLoading:function(page){},
onPageLoaded:function(page, responseData){},`



## METHODS:

## EVENTS:
## EXAMPLES: