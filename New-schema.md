Steps for creating a new schema in elstic:

1. In [Api Repo](https://gitlab.linnovate.net/stacksight/api) add the new index name in config/env/production.js in appsunIndexes array. (e.g. appsunIndexes: ['logs', 'events', 'sessions', 'updates', 'health'])

2. Api url should be: https://api.stacksight.io/v0.1/index/:indexName/:typeName (e.g. https://api.stacksight.io/v0.1/index/health/security - token and appId fields are required)

3. Update the mapping file (bin/mapping.sh) in [Api Repo](https://gitlab.linnovate.net/stacksight/api) and run it: sh bin/mapping.sh

4. Add the new schema in models/appsun - model name should be 'app' + schematype name (e.g. applog/appevent/appupdate)
