Link to view (2019-SEP-11): https://msit.microsoftstream.com/video/e98c386c-b5a8-4a6a-9802-4a66ce01ad41

## Notes

### Example Log Entries
* Maybe clarify `request-id` to `client-request-id`.  Add `client-request-id` should be unique per pipeline invocation.
* Make `try=` from the request log optional.
* List the fields necessary to log; don't dictate the format.
* Add "allow list of headers/query params" - redact everything else.
* Add "time period for request - response" to list of things to log.
* Add slow request as a WARNING
* Add potential additional requirement - if `AZURE_LOGFILE=<file>` is set, then log to that file.  Checked on process start.

As an example, the .NET SDK can be used across IoT Core, Xamarin, Desktop, Kubernetes/Docker, Functions, and traditional services (such as App Service, cloud services, or VMs).  Many of those environments do not support logging or have different logging requirements to a point that "one size fits all" is not appropriate.

### Fulcrum Logging
* Architects strongly believe default logging is a bad idea for a library.
  * Proposal is REJECTED
* There should be defined logging formats.
* Do not write to the same file - pick a file per process.
* Need to rotate logs.
