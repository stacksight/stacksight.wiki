
```javascript
{
        appId: '12345678', // or domain
        token: '1234567890',
        platform: 'drupal', // drupal, wordpress, mean, meteor, php, node,
        data: [{
        type: 'module', // specfied type of inventory theme | plugin | module | package
        name: 'admin_menu',
        version: '7.x-3.0-rc4',
        label: 'Administration Menu',
        description: 'Provides a dropdown menu to most administrative tasks and other common destinations (to       users with the proper permissions).',
        active: true, //or false
        requires: []
       }]
}

h2. data

```javascript
{
        multisite: {
          owner: email,
          fs-use: // For each site it has variable of file system,
          js/css: if css and js are compressed
        },
        wpml: {
          language: en
        }
        
       }]
}

