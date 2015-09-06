#### https://api.stacksight.io/v0.1/index/updates/update

The fields appId and token are required.

```javascript
[
	{
		// name of the package, required
		title: 'Drupal core',
		// timestamp of the update (seconds), optional
		release_ts: 1430973154,
		// current version, required
		current_version: '7.37',
		// available version, required
		latest_version: '7.39',
		// similar to event's protocol, represents the title of index item, also the default icon;
		// possible values: core, module, plugin, theme, widget, library;
		// required
		type: 'core',
		// status of the update;
		// available values: 
		// 	1 (critical) - Project is missing security update(s)
		// 	2 (Current release has been unpublished and is no longer available)
		// 	3 (Current release is no longer supported by the project maintainer)
		// 	4 (Project has a new release available, but it is not a security release)
		// 	5 (Project is up to date.)
		// required;
		status: 1
		// short description, optional
		description: 'Includes: Bartik, Block, Color, Comment, etc...'
		// link to project page, optional
		link: 'https://www.drupal.org/project/drupal',
		// more info about that release, optional
		release_link: 'https://www.drupal.org/drupal-7.39-release-notes',
		// download update, optional
		download_link: 'http://ftp.drupal.org/files/projects/drupal-7.39.tar.gz',
		// 1-click action to update or help page to update, optional
		update_link: 'https://www.drupal.org/node/2557083',
	},
	{ ... },
	{ ... }
]
```