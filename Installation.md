# Bottlenose Installation

Bottlenose can be installed as a standard Rails app with one
additional step to support assignment submissions and automatic
grading: just type "make && make install" in the sandbox/src directory
to install the sandbox binary. This requires sudo access and will
install a setuid binary.

Bottlenose has been tested on Ubuntu 14.04 with WEBrick and Phusion Passenger.

As a reminder, this is how you set up postgres:

    # apt-get install postgresql-9.1
    # su - postgres
    $ createuser bottlenose
    Shall the new role be a superuser? (y/n) n
    Shall the new role be allowed to create databases? (y/n) y
    Shall the new role be allowed to create more new roles? (y/n) n