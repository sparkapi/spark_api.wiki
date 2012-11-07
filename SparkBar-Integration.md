Applications that wish to integrate the [Spark Bar](http://sparkplatform.com/docs/supporting_documentation/spark_bar_integration) in their application must use an [OpenID/OAuth 2 key](http://sparkplatform.com/docs/authentication/openid_oauth2_authentication).  [Spark API Auth](http://sparkplatform.com/docs/authentication/spark_api_authentication) keys will **not** be compatible with the Spark Bar.

See also [Hybrid Authentication](Hybrid-Authentication), which is a prerequisite to obtaining your OAuth 2 access token.

This client library provides easy integration using an active OAuth2 session. Once the access token is available, simply call the sparbar_token method from the OAuth2 client authenticator:

# Example
    SparkApi:013:0> SparkApi.client.authenticator.sparkbar_token
    "f35ae53ea5e9c3118a056dd56be33ca5"


# Spark Platform Documentation
[Spark Bar Integration](http://sparkplatform.com/docs/supporting_documentation/spark_bar_integration)
