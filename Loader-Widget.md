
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
### sections:
This can be a normal json structure or a function returning the json structure. Using as a function allows the structure to be called after the init data is back from the page load. The function passes in page and the response data from the page's ajax response. This is important to be able to fill the select2 or whatever control may need data returned by ajax.
### function(page, ajaxResponse){}
OR
### {
### }

example:
`ffffff
               g
`
var loaderWidget = new LoaderWidget
    (
        {
            // -- OPTIONS HERE --------
            containerDiv:'#ReportContainer',
        },
        {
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


***
## METHODS:

## EVENTS:
## EXAMPLES: