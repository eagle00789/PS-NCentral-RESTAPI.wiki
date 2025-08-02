Welcome to the PS-NCentral-RESTAPI wiki!

Below you will find a list of all API Endpoints with (if created) links to pages explaining the corresponding Powershell CMDlet end it shows if pagination is available and implemented as well as sorting and selecting specific field. If there is no check or x in the corresponding column, the API endpoint doesn't support that feature

| API Category | API Type | API Endpoint | Implementable | Preview | Pagination | Sorting | Output field select | 
| ------------ | -------- | ------------ | ------------- | ------- | ---------- | ------- | ------------------- |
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
|Authentication|POST|/api/auth/refresh|:heavy_check_mark:|||||
|Authentication|POST|/api/auth/authenticate|:heavy_check_mark:|||||
|Authentication|GET|/api/auth|:x:|||||
|Authentication|GET|/api/auth/validate|:heavy_check_mark:|||||
|Custom Properties|PUT|/api/org-units/{orgUnitId}/org-custom-property-defaults|:heavy_check_mark:|:heavy_check_mark:||||
|Custom Properties|GET|/api/org-units/{orgUnitId}/custom-properties/{propertyId}|:heavy_check_mark:|:heavy_check_mark:||||
|Custom Properties|PUT|/api/org-units/{orgUnitId}/custom-properties/{propertyId}|:heavy_check_mark:|:heavy_check_mark:||||
|Custom Properties|GET|/api/devices/{deviceId}/custom-properties/{propertyId}|:heavy_check_mark:|:heavy_check_mark:||||
|Custom Properties|PUT|/api/devices/{deviceId}/custom-properties/{propertyId}|:heavy_check_mark:|:heavy_check_mark:||||
|Custom Properties|GET|/api/org-units/{orgUnitId}/org-custom-property-defaults/{propertyId}|:heavy_check_mark:|:heavy_check_mark:||||
|Custom Properties|GET|/api/org-units/{orgUnitId}/custom-properties|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:x:|:x:|
|Custom Properties|GET|/api/org-units/{orgUnitId}/custom-properties/device-custom-property-defaults/{propertyId}|:heavy_check_mark:|:heavy_check_mark:||||
|Custom Properties|GET|/api/devices/{deviceId}/custom-properties|:heavy_check_mark:|:heavy_check_mark:||||
|||||||||