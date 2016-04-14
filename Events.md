## A new data structure for events
```javascript
{
	'action',	// 'created', 'deleted', 'updated', 'added', 'activated', 'deactivated', 'accessed', 'file_updated', 'logged_in', 'logged_out', 'wrong_password', 'installed', etc...
	'type',		// 'attachment', 'menu', 'options', 'plugin', 'post', 'taxonomy', 'theme', 'user', 'widget', 'settings' etc...
	'subtype',	// article, page, image. May not be applicable
	'id',		// id of the object. May not be applicable
	'name',		// name of the object
	'desc',		// the description of an event, optional, if it is set - will override default description, allows HTML "a" tag (cause could contain links)
	'url',		// a url of causing object, for example a url of the post. May not be applicable
	'data',		// an array, optional, could contain data for image and other widgets
	'user',		// user object that initiated an event. May not be applicable
	'icon',		// font awesome icon code, if it is set - will override default styling
	'icon_col',	// font awesome hex color code, if it is set - will override default icon color
}

```
### Example for object_subtype = 'image'
```javascript
{
	'action',	: 'uploaded'
	'type',		: 'file',
	'subtype',	: 'image',
	'id',		: 255,
	'url'		: 'http://example.com/user/cool-post',
	'desc',		: '<a href="http://example.com/user/lior1">Lior Kesos</a> has uploaded an image in <a href="http://example.com/user/cool-post">cool post</a>',
    'name'      :'cool post',
	'data'		: {
		'file_name' : 'origin name of image!',
		'type'		: 'image/png',
		'size'		: 357654 // size in bytes!,
		'url'		: 'http://example.com/cool_img.png',
	},
	'user'		: {
		'name' : 'Lior Kesos', // Login or real name
		'url'		: 'http://example.com/user/lior1', // profile page of the user. May not be applicable
	}
}
```

## Status

| Project  |       Status     | Documentation |
|----------|:----------|------:|
| Wordpress | Alpha |[[wordpress events]]|
| Drupal | Alpha    |[[Drupal events]]|
| Mean.io | Beta    |[[mean.io events]]|
| Meteor |Alpha     |[[meteor events]]|

## Types

**A structure of types/subtypes will be "flat"**

| Type/Subtype  |       Font     | Color |
|----------|:----------|------:|
| taxonomy | fa-pie-chart |#de1b16|
| user | fa-user | #8664aa |
| settings | fa-cog | #fbe939 |
| image | fa-picture-o | #de8628 |
| file| fa-file-o | #394bfb |
| cron | fa-cogs | #b9fb39 |
| content | fa-file-text | #8FD5FF |
| system | fa-cubes | #c79696 |
| actions | fa-certificate | #fd8e00|

**Important! The actual icon should be set by the key "subtype", if it is empty, then take the key "type".**

**No more the key "key" in data structure, cause it is not descriptive at all.**

## Design

![event design](https://www.evernote.com/shard/s4/sh/31acd56c-f475-4cc8-9d0c-8ba9f09613e2/bfe109e7854d5b115503b36a2d3b085d/deep/0/(2)-Stack-Sight-Preview-Mode---InVision.png)



#### A data structure for stacksight event
```javascript
{
	'action',	// 'init' , 'updated', ''
	'type',		// 'stacksight'
	'name',		// 'stacksight'
	'desc',		// the description of an event, optional, if it is set - will override default description, allows HTML "a" tag (cause could contain links)
	'url',		// a url to stacksight  settings page
	'data' { // an array, optional, could contain data for image and other widgets
           'stacksight': {
                'version',
                'features' : {
                    'logs' : {
                        'enable': true
                     }
                },
                'variables': {
                     'STACKSIGHT_GROUP' : 'asd',
                     'STACKSIGHT_APP_ID' : '123',
                     'STACKSIGHT_DEBUG' : true
                 }
            }    
        } ,		
	'user',		// user object that initiated an event. May not be applicable
	'icon',		// font awesome icon code, if it is set - will override default styling
	'icon_col',	// font awesome hex color code, if it is set - will override default icon color
}

```

