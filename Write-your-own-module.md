# Architecture of the application

At each startup, raspadmin checks the directory "module" to check for directory, and to import the file "WebManager.py" located in all these directories (it is exists). This file must contain a implementation of the abstract class "WebAbstract". 


# Class design
`from .. import WebStructure`

`class WebAbstract:`
`        def __init__(self, conf):
                raise NotImplementedError()

        def get_html(self,http_context):
                raise NotImplementedError()

        def is_required(self):
                return False

        def get_module_name(self):
                raise NotImplementedError()

        def priority(self):
                return None
`

# The http_context var

http_context
http_get
http_post
url
suburl
ipclient
cookies
sessionid
session
module
servername


# Return object

template=['header.tpl','gpio/gpio.tpl','footer.tpl']
return WebStructure.HttpContext(statuscode=200,content={'summary':summary,'token':sessionvars['posttoken']},template=template,mimetype='text/html')

# Session management
http_context.sessionid
http_context.session

get_vars(sessionid)
add_var(sessionid,name,value)
get_vars(sessionid)