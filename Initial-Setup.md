## Checking Minimum Requirements
Ensure that these are installed on your server before you start.

 1. Node.js 8 and above.
 2. MongoDB 3.6.3 and above.

The reason for choosing these requirements is that ribbon is guaranteed to work on it.

## Getting ribbon
In order to get *ribbon* onto your server, you have to clone the repository.

`git clone -b stable https://github.com/jtpox/ribbon.git`

## Configuring ribbon
For *ribbon* to know which database to use, open `.env` and change the values to fit.

## Installing Dependencies and Database.
`npm run setup` will run the install.js script to write the necessary database entries for *ribbon* to start working.

## Starting ribbon
`node dist/ribbon.js` to start running *ribbon*.

`pm2 start dist/ribbon.js` to run *ribbon* using pm2.

## Recommendations
It will be best to run an NGINX proxy through to *ribbon*. If you do, enable `underscores_in_headers`. More information can be found [here](http://nginx.org/en/docs/http/ngx_http_core_module.html#underscores_in_headers).

For statistics to be recorded, you have to add the X-Forwarded-For header.
```
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
```
