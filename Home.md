Welcome to the PS-NCentral-RESTAPI wiki!

Below you will find a list of all API Endpoints with (if created) links to pages explaining the corresponding Powershell CMDlet end it shows if pagination is available and implemented as well as sorting and selecting specific field. If there is no check or x in the corresponding column, the API endpoint doesn't support that feature

# API Categories
## Access Groups
| API Type | API Endpoint | Implementable | Preview | Pagination | Sorting | Output field select | 
| -------- | ------------ | ------------- | ------- | ---------- | ------- | ------------------- |
|POST|/api/org-units/{orgUnitId}/device-access-groups|:heavy_check_mark:|:heavy_check_mark:||||
|GET|/api/org-units/{orgUnitId}/access-groups|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:x:|
|POST|/api/org-units/{orgUnitId}/access-groups|:heavy_check_mark:|:heavy_check_mark:||||
|GET|/api/access-groups|:x:|:heavy_check_mark:||||
|GET|/api/access-groups/{accessGroupId}|:heavy_check_mark:|:heavy_check_mark:||||

## Active Issues
| API Type | API Endpoint | Implementable | Preview | Pagination | Sorting | Output field select | 
| -------- | ------------ | ------------- | ------- | ---------- | ------- | ------------------- |
|GET|/api/org-units/{orgUnitId}/active-issues|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:x:|

## API-Service
| API Category | API Type | API Endpoint | Implementable | Preview | Pagination | Sorting | Output field select | 
| ------------ | -------- | ------------ | ------------- | ------- | ---------- | ------- | ------------------- |
|POST|/api/server-info/extra/authenticated|:x:|:heavy_check_mark:||||
|GET|/api|:x:|||||
|GET|/api/server-info|:heavy_check_mark:|||||
|GET|/api/server-info/extra|:heavy_check_mark:|:heavy_check_mark:||||
|GET|/api/health|:heavy_check_mark:|||||

## Authentication
| API Category | API Type | API Endpoint | Implementable | Preview | Pagination | Sorting | Output field select | 
| ------------ | -------- | ------------ | ------------- | ------- | ---------- | ------- | ------------------- |
|POST|/api/auth/refresh|:heavy_check_mark:|||||
|POST|[/api/auth/authenticate](../Connect‐Ncentral)|:heavy_check_mark:|||||
|GET|/api/auth|:x:|||||
|GET|/api/auth/validate|:heavy_check_mark:|||||

## Custom Properties
| API Type | API Endpoint | Implementable | Preview | Pagination | Sorting | Output field select | 
| -------- | ------------ | ------------- | ------- | ---------- | ------- | ------------------- |
|PUT|/api/org-units/{orgUnitId}/org-custom-property-defaults|:heavy_check_mark:|:heavy_check_mark:||||
|GET|/api/org-units/{orgUnitId}/custom-properties/{propertyId}|:heavy_check_mark:|:heavy_check_mark:||||
|PUT|/api/org-units/{orgUnitId}/custom-properties/{propertyId}|:heavy_check_mark:|:heavy_check_mark:||||
|GET|/api/devices/{deviceId}/custom-properties/{propertyId}|:heavy_check_mark:|:heavy_check_mark:||||
|PUT|/api/devices/{deviceId}/custom-properties/{propertyId}|:heavy_check_mark:|:heavy_check_mark:||||
|GET|/api/org-units/{orgUnitId}/org-custom-property-defaults/{propertyId}|:heavy_check_mark:|:heavy_check_mark:||||
|GET|/api/org-units/{orgUnitId}/custom-properties|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:x:|:x:|
|GET|/api/org-units/{orgUnitId}/custom-properties/device-custom-property-defaults/{propertyId}|:heavy_check_mark:|:heavy_check_mark:||||
|GET|/api/devices/{deviceId}/custom-properties|:heavy_check_mark:|:heavy_check_mark:||||

## Device Filters
| API Type | API Endpoint | Implementable | Preview | Pagination | Sorting | Output field select | 
| -------- | ------------ | ------------- | ------- | ---------- | ------- | ------------------- |
|GET|/api/device-filters|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:x:|

## Device Tasks
| API Type | API Endpoint | Implementable | Preview | Pagination | Sorting | Output field select | 
| -------- | ------------ | ------------- | ------- | ---------- | ------- | ------------------- |
|GET|/api/devices/{deviceId}/scheduled-tasks|:heavy_check_mark:|||||

## Devices
| API Type | API Endpoint | Implementable | Preview | Pagination | Sorting | Output field select | 
| -------- | ------------ | ------------- | ------- | ---------- | ------- | ------------------- |
|GET|/api/devices/{deviceId}/assets/lifecycle-info|:heavy_check_mark:|||||
|PUT|/api/devices/{deviceId}/assets/lifecycle-info|:heavy_check_mark:|||||
|PATCH|/api/devices/{deviceId}/assets/lifecycle-info|:heavy_check_mark:|||||
|POST|/api/device|:heavy_check_mark:|:heavy_check_mark:||||
|GET|/api/org-units/{orgUnitId}/devices|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:x:|
|GET|/api/devices|:heavy_check_mark:||:heavy_check_mark:|:heavy_check_mark:|:x:|
|GET|/api/devices/{deviceId}|:heavy_check_mark:|||||
|GET|/api/devices/{deviceId}/service-monitor-status|:heavy_check_mark:|:heavy_check_mark:||||
|GET|/api/devices/{deviceId}/assets|:heavy_check_mark:|||||
|GET|/api/devices/{deviceId}/activation-key|:heavy_check_mark:|||||
|GET|/api/appliance-tasks/{taskId}|:heavy_check_mark:|||||

## Job Statuses
| API Type | API Endpoint | Implementable | Preview | Pagination | Sorting | Output field select | 
| -------- | ------------ | ------------- | ------- | ---------- | ------- | ------------------- |
|GET|/api/org-units/{orgUnitId}/job-statuses|:heavy_check_mark:|:heavy_check_mark:||||

## Maintenance Windows
| API Type | API Endpoint | Implementable | Preview | Pagination | Sorting | Output field select | 
| -------- | ------------ | ------------- | ------- | ---------- | ------- | ------------------- |
|PUT|/api/devices/maintenance-windows|:heavy_check_mark:|:heavy_check_mark:||||
|POST|/api/devices/maintenance-windows|:heavy_check_mark:|:heavy_check_mark:||||
|DELETE|/api/devices/maintenance-windows|:heavy_check_mark:|:heavy_check_mark:||||
|GET|/api/devices/{deviceId}/maintenance-windows|:heavy_check_mark:|:heavy_check_mark:||||

## Organisation Units
| API Type | API Endpoint | Implementable | Preview | Pagination | Sorting | Output field select | 
| -------- | ------------ | ------------- | ------- | ---------- | ------- | ------------------- |
|GET|/api/service-orgs|:heavy_check_mark:||:heavy_check_mark:|:heavy_check_mark:|:x:|
|POST|/api/service-orgs|:heavy_check_mark:|:heavy_check_mark:||||
|GET|/api/service-orgs/{soId}/customers|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:x:|
|POST|/api/service-orgs/{soId}/customers|:heavy_check_mark:|:heavy_check_mark:||||
|GET|/api/customers/{customerId}/sites|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:x:|
|POST|/api/customers/{customerId}/sites|:heavy_check_mark:|:heavy_check_mark:||||
|GET|/api/sites|:heavy_check_mark:||:x:|:x:|:x:|
|GET|/api/sites/{siteId}|:heavy_check_mark:|:heavy_check_mark:||||
|GET|/api/service-orgs/{soId}|:heavy_check_mark:|:heavy_check_mark:||||
|GET|/api/org-units|:heavy_check_mark:||:x:|:x:|:x:|
|GET|/api/org-units/{orgUnitId}|:heavy_check_mark:|:heavy_check_mark:||||
|GET|/api/org-units/{orgUnitId}/children|:heavy_check_mark:|:heavy_check_mark:|:x:|:x:|:x:|
|GET|/api/customers|:heavy_check_mark:||:x:|:x:|:x:|
|GET|/api/customers/{customerId}|:heavy_check_mark:|:heavy_check_mark:||||

| API Type | API Endpoint | Implementable | Preview | Pagination | Sorting | Output field select | 
| -------- | ------------ | ------------- | ------- | ---------- | ------- | ------------------- |
||||||||
