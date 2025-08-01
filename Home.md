Welcome to the PS-NCentral-RESTAPI wiki!

Below you will find a list of all API Endpoints with (if created) links to pages explaining the corresponding Powershell CMDlet end it shows if pagination is available and implemented as well as sorting and selecting specific field. If there is no check or x in the corresponding column, the API endpoint doesn't support that feature

| API Category | API Type | API Endpoint  | <span title="Whether it's implementable in the module">Implementable</span> | Preview | Pagination | Sorting | Output field select | 
| ------------ | -------- | ------------- | ------------- | ------- | ---------- | ------- | ------------------- |
|Access Groups|POST|/api/org-units/{orgUnitId}/device-access-groups|:heavy_check_mark:|:heavy_check_mark:||||
|Access Groups|GET|/api/org-units/{orgUnitId}/access-groups|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:x:|
|Access Groups|POST|/api/org-units/{orgUnitId}/access-groups|:heavy_check_mark:|:heavy_check_mark:||||
|Access Groups|GET|/api/access-groups|:x:|:heavy_check_mark:||||
|Access Groups|GET|/api/access-groups/{accessGroupId}|:heavy_check_mark:|:heavy_check_mark:||||
|Active Issues|GET|/api/org-units/{orgUnitId}/active-issues|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:x:|
|API-Service|POST|/api/server-info/extra/authenticated|:x:|:heavy_check_mark:||||
|API-Service|GET|/api|:x:|||||
|API-Service|GET|/api/server-info|:heavy_check_mark:|||||
|API-Service|GET|/api/server-info/extra|:heavy_check_mark:|:heavy_check_mark:||||
|API-Service|GET|/api/health|:heavy_check_mark:|||||
|||||||||