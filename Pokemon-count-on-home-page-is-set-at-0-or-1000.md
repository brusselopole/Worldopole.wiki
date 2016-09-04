# What happen ? 

Worldopole is time based to display informations on what's happenning right now. 
So it's **really important** to setup your host correctly regarding timezone. 

## How to do it ? 

First check if your server have the same TimeZone as you. 
You can do it on an SSH terminal using the `date` command. 
Your server should be running at the same TimeZone as you are. 

## Your server is on a different Timezone. 

If you can configure your server, please use 

Ubuntu/Debian
`sudo dpkg-reconfigure tzdata` 

RHEL/SLES/Fedora/CentOS
`sudo timedatectl`

Other distributions
`
cp /usr/share/zoneinfo/CONTINENT/CITY /etc/localtime
ln -s /usr/share/zoneinfo/CONTINENT/CITY /etc/localtime
`


## If you cannot modify server Timezone. 

You'll need to configure your variables.json timezone and time_interval regarding your host Timezone, not your. 
