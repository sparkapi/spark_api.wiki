All expected errors returned from the API are documented [here](http://sparkplatform.com/docs/supporting_documentation/error_codes). These responses are all raised as SparkApi::ClientError instances or one of various sub classes, and should be handled accordingly. The status and code instance methods are available for deciphering the root problem.

