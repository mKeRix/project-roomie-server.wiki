# Installation

## Requirements
* NodeJS v4 or higher
* npm

## Steps

Grab the source from GitHub:

`git clone https://github.com/mKeRix/project-roomie-server.git`

Install all the dependencies:

`cd project-roomie-server
npm install`

Run the application and access it via the configured port using your browser:

`npm start`

## Making sure the server is always running

Download the forever plugin and the service file generator using npm:

`sudo npm install -g forever forever-service`

Install a new service for the server:

`sudo forever-service install project-roomie-server -s /home/pi/project-roomie-server/bin/www`

Now you can start the server using the `service project-roomie-server start` command. It will automatically start on each reboot. 