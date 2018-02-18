## Requirements 

* Cron or systemd need to be available at your host
* Alternatively you can use an online service such as https://cron-job.org or https://www.setcronjob.com and execute `https://yoursite.com/core/cron/crontabs.include.php` every 15 minutes.


## Add the dashboard page to your variables.json file

The variables.examples.json does not contain the dashboard link as it need some extra setup.
So you'll need to add an extra value in the menu array:

```
		{
			"type"		:	"link",
			"href"		:	"dashboard",
			"locale"        :	"NAV_DASHBOARD",
			"icon"		:	"fa-area-chart"
		}
```

This entry will add a link to the dashboard page.

## Scheduling automatic dashboard updates

You can use either a systemd timer or a Cron job for this.
### Using Cron

#### Add crontab

To create the dashboard page the crontab script will need to create three JSON files for the dashboard data.
Those files will be added to the core/json/ directory so ensure your crontab user has read and write permissions in this directory. 

Now configure your crontabs:

_Note: It is recommended to do this with sudo because root will always have write access to the directory. Alternatively you can use your Webserver user._

`sudo crontab -e`

Add this line at the bottom:

`*/15 * * * * php /path/to/Worldopole/core/cron/crontabs.include.php >/dev/null 2>&1`

### Using systemd

If you want to use systemd instead of cron, you can also schedule your dashboard updates using a systemd timer.

#### Add a systemd service

You'll have to create a systemd service which will execute the crontabs.include.php file when it's started:
> /etc/systemd/system/worldopole-dashboard.service
```
[Unit]
Description=Worldopole dashboard updater

[Service]
Type=simple
User=http
WorkingDirectory=/path/to/Worldopole/
ExecStart=/usr/bin/php /path/to/Worldopole/core/cron/crontabs.include.php >/dev/null 2>&1
```

Make sure that the user (in this example it's http) you're using to execute the service has read and write permissions in the core/json/ directory. The easiest way to make sure this is the case is to use the one that runs the webserver (usually http or www-data).

Now you'll have to create a systemd timer with the same name as the service which will make sure the service runs every 15 minutes:
> /etc/systemd/system/worldopole-dashboard.timer
```
[Unit]
Description=Update Worldopole dashboard every 15 minutes

[Timer]
OnCalendar=*:0/15
Persistent=true

[Install]
WantedBy=timers.target
```

After the service and timer have been created, you just need to enable and start your timer to make sure it's executed every 15 minutes:

`systemctl enable --now worldopole-dashboard.timer`

To verify that it's working correctly, you can show the list of currently active systemd timers:

`systemctl list-timers`

The output should be something like this:
```
NEXT                          LEFT         LAST                          PASSED     UNIT                       ACTIVATES
Fri 2017-03-31 18:00:00 CEST  56s left     Fri 2017-03-31 17:45:05 CEST  13min ago  worldopole-dashboard.timer worldopole-dashboard.service
```

## Check out your new dashboard and nests page

At the top of your Worldopole site, there should now be an additional menu item called Dashboard. Wait for 30 minutes (because there need to be two data points to display the graphs) or just run `php /path/to/Worldopole/core/cron/crontabs.include.php` twice and you should see the graphs being filled with some data.