This example is specific to [Spark API Authentication](https://sparkplatform.com/docs/authentication/spark_api_authentication). Be sure to use the [correct method](https://sparkplatform.com/docs/authentication/authentication) of authentication for your project.
### File Format
```yml
#/path/to/my/project/config/my_custom_config_folder/settings.yml

development:
  api_key:     'agent_key'
  api_secret:  'agent_secret'
```

### Using the Configuration File
The configuration directory defaults to `'config/spark_api'`.
If you are working in rails SparkApi will assume that the project path will start at Rails.root. Otherwise it will be best to define the path to your project(path_prefix)

If you need your configuration path to be different than `'config/spark_api'` you will want to specify the config_path.

```ruby
require 'spark_api'

# ENV['RAILS_ENV'] or ENV['RACK_ENV']
#if rack or rails is being used it will default to ENV['RAILS_ENV'] or ENV['RACK_ENV']
#if we want to always use the same environment we can define env["SPARK_API_ENV"]
ENV["SPARK_API_ENV"] = 'development' #this will force the use 'development' values in settings.yml
module SparkApi
  module Configuration
    class YamlConfig
      def self.path_prefix
        '/path/to/my/project' #defaults to Rails.root in rails project
      end
      def self.config_path
        'config/my_custom_config_folder' #defaults to 'config/spark_api'
      end
    end
  end
end
SparkApi.activate(:settings) #settings is the name of our .yml file

response = SparkApi.get '/my/account'
puts response.to_yaml
```
You can also specify a config file when using the spark_api cli
```bash
user@host:~$ spark_api -f settings.yml
```

Some of the configuration settings can be inspected within the client.
```ruby
puts SparkApi.client.inspect
```
