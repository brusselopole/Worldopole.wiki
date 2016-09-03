## Requirements 

CRON needs to be available at your host. 


## Add the page to your variables.json file. 

The variables.examples.json does not contain the dahsboard link as it need some extra setup.
So you'll need to add an extra value in the menu array : 


`{`
`"type"			: "link",`
`"href"			: "dashboard",`
`"text"			: "Dashboard",`
`"icon"			: "fa-tachometer"`
`}`

This entry will add a link to the dashboard page. 

## Add CRONTAB 

To create the dashboard page our crontab script we'll need to create 3 JSON files with all datas. 
Those files will be added in core/json/ so ensure your crontab user can read/write in the directory. 


### BASH SETUP 

`crontab -e`

Add line : 

`*/15 * * * *   php FILEPATH_TO_YOUR_SCRIPT/core/cron/crontabs.include.php >/dev/null 2>&1`


Your datas will be updated each 15 minutes from there. 

