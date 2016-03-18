Welcome to the bigrivers2016 wiki!

How to install this in your local WAMP stack?
- download and install XAMPP webserver
- request access to github repo (send your github id to: petersnoek@davinci.nl)
- connect your github client to a local folder (for example: use sourcetree, clone repo to c:\xampp\htdocs\bigrivers2016)
- use sourcetree or other git client to pull latests sources from development branch (ask Nicky or Peter how to do this)
- download and install composer (https://getcomposer.org/)
- check if composer can be run from within any folder: open dosbox, go to folder c:\xampp\htdocs\bigrivers2016, enter command: composer   (should show composer help)
- check if laravel can be run from within any folder: open dosbox, enter: laravel  
- in dosbox, run: composer install  (now all missing dependencies will download to \vendor folder; takes a few minutes)
- create mysql user "bigrivers2016" and database "bigrivers2016", and any password
- copy .env.example to .env 
- edit .env file, and add database name, username, password. save this file.
- in dosbox, run: php artisan migrate   (deze maakt alle benodigde database tabellen aan)
- in dosbox, run: php artisan key:generate  (voor een uniek app id in .env)

