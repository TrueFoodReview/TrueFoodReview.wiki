Welcome to the TrueFoodReview wiki!

Creating the postgresql server

first install homebrew
http://brew.sh/

then install postgresql via brew
http://www.gotealeaf.com/blog/how-to-install-postgresql-on-a-mac

then we need to create a db and get it up and running

Start manually:

pg_ctl -D /usr/local/var/postgres -l /usr/local/var/postgres/server.log start

Stop manually:

pg_ctl -D /usr/local/var/postgres stop -s -m fast

bhtruong [7:48 PM]
After installing postgres, run 'initdb /usr/local/var/postgres -E utf8’ inside terminal

bhtruong [7:49 PM]
Start the server, then you can do commands like ‘createdb mydb'

bhtruong [7:49 PM]
And ‘psql mydb’ to enter your newly created db


once that's up we need to make sure it's working with the server js.

to do that we need to install
npm install -g pg and npm install --save pg
then we need to npm install -g pg-hstore and npm install --save pg-hstore



