```javascript
[
	{
		type: 'security' // could be security, seo, backup
		title: 'Security Strength Meter',
		desc: 'For information, updates and documentation, please visit the AIO WP Security & Firewall Plugin Page', // Optional
                widget:{
                  title:'optional title for the widget', 
                  type:'range',  // could be range, boolean, graph
                  //if point_max and point_cur is empty - rely only checklist
		  point_max: 470,	// max available points to gain
		  point_cur: 35,	// current amount of the points

                }
		
		// list of some notices to user of what might be undone yet, could be a link.
		// Optional only if point_max, point_cur are not empty
		checklist: [
			'Firewall not active',
			'<a href="http://stacksight.io/wp-admin?plugin=stacksight">File permissions wrong</a>'
		],
		// plugin settings url
		plugin_url: 'http://stacksight.io/wp-admin?plugin=stacksight'
	},
	{

	},
	{

	}
]

```