# Upgrading Bottlenose

Bottlenose doesn't have a stable development process, so upgrading isn't an especially safe thing to do. You probably want to plan for downtime and debugging.

In any case, here's the process:

* export RAILS_ENV=production
* cd ~/bottlenose
* script/remote-backup
* rake db:data:dump
* cd ~
* cp -r bottlenose bottlenose-that-worked
* cd ~/bottlenose
* git pull origin v0.9
* rake db:migrate
* rake install
* whenever -i
* bundle exec rake assets:precompile
* Restart Apache.

And here's how you revert when it breaks:

* export RAILS_ENV=production
* cd ~
* mv bottlenose bottlenose-broken
* mv bottlenose-that-worked bottlenose
* cd ~/bottlenose
* rake db:drop
* rake db:migrate
* rake db:data:load
* rake install
* whenever -i
* bundle exec rake assets:precompile
* Restart Apache.
