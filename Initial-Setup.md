## Checking Minimum Requirements
Ensure that these are installed on your server before you start.

 1. Node.js 8 and above.
 2. MongoDB 3.6.3 and above.

## Getting ribbon
In order to get *ribbon* onto your server, you have to clone the repository.

`git clone https://github.com/jtpox/ribbon.git`

## Installing Dependencies
*ribbon* does not come with dependencies and will not work without them.

`cd ribbon` to enter the folder where you cloned *ribbon*.

`npm install` to install all dependencies in *package.json*.


## Configuring ribbon
For *ribbon* to know which database to use, open `config/database.json` and change the values to fit.
`config/server.json` allows you to change the theme, admin theme, site name and server port that *ribbon* will use.

## Starting ribbon
`node ribbon.js` to start running *ribbon*.

`pm2 start ribbon.js` to run *ribbon* using pm2.

## Database Essentials
To install the minimum database information for *ribbon* to work, visit the `<website_url>/install` to run the installation.

## Recommendations
It will be best to run an NGINX proxy through to *ribbon*. If you do, enable `underscores_in_headers`. More information can be found [here](http://nginx.org/en/docs/http/ngx_http_core_module.html#underscores_in_headers).
