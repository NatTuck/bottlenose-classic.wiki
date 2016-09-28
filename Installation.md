# Bottlenose Installation

## Server Setup

* Get an Ubuntu 16.04 server with root access.
  * You want at least 4G of RAM and (user submissions + 10G) of disk space
  * Must have btrfs filesystem for decent auto-grading performance
* Install Passenger with Nginx
  * https://www.phusionpassenger.com
* Create a "bottlenose" user.
* Install RVM as "bottlenose"
  * http://rvm.io/
* Install latest stable Ruby with RVM
  * Make sure to rvm use --default it.
* Install postgresql (server, client, and libpq-dev)
* Create the bottlenose database user
 * sudo su - postgres
 * createuser -d bottlenose
* Clone Bottlenose into ~bottlenose
* gem install bundler; bundle install
  * capybara-webkit is for testing, it requires libqtwebkit-dev, or can be commented out of the Gemfile for production
* Create database
  * RAILS_ENV=production rake db:create
* Load schema, generate assets
  * RAILS_ENV=production rake upgrade
* Set up for auto-grading
  * sudo adduser bottlenose lxd ; relog
  * sudo dpkg-reconfigure -p medium lxd ; setup network bridge
  * cd ~/bottlenose/grading ; ./setup-base.sh
* ... more

# Bottlenose Installation (old instructions)

## Setting up the Server

* Get an Ubuntu 14.04 server with root access. 
 * Bottlenose is designed to run happily on a single VPS.
 * You probably want at least 2GB of RAM and 20GB of disk space.
* Install Passenger
 * https://www.phusionpassenger.com/
 * Your document root wants to be /home/user/bottlenose/public
* Install RVM
 * http://rvm.io/
* Install the latest version of Ruby.
 * rvm install 2.2.0
 * rvm use --default 2.2.0
* Install PostgreSQL
 * sudo apt-get install postgresql-9.1
* Create the bottlenose database user
 * sudo su - postgres
 * createuser bottlenose
 * Shall the new role be a superuser? (y/n) n
 * Shall the new role be allowed to create databases? (y/n) y
 * Shall the new role be allowed to create more new roles? (y/n) n

## Installing Bottlenose

* cd ~
* git clone https://github.com/NatTuck/bottlenose.git
* cd bottlenose
* bundle install
* rake db:create
* rake db:migrate
* rake install
* whenever -i
* bundle exec rake assets:precompile
* Restart Apache.

## Configuring Bottlenose

* Go to your Bottlenose URL in a browser.
* Enter your email address in the "Lost your authentication link?" form.
* Click the link in your email.
* Click 'Settings'
* Change the site email address from the default.
* Set up a remote server for [[Backups]]


