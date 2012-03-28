## Pre-requisites

### Ruby

You can find out which version you are running by executing:

	ruby -v

You must have at least MRI 1.8.7, although we also test under MRI 1.9.2
and JRuby 1.6.5.

Information on installing Ruby can be found here: [[http://www.ruby-lang.org/en/downloads]]

For installing Ruby and related goodies on Ubuntu, this may be helpful: [[http://www.rubyinside.com/how-to-install-a-ruby-18-stack-on-ubuntu-810-from-scratch-1566.html]]

### Git Client

Some of the rubygems required by blacklight are hosted in git repositories. 

Information on getting the git client installed can be found here:

	[[http://git-scm.com/]]
	[[http://book.git-scm.com/2_installing_git.html]]

If you are behind a firewall, you may need to open port 9418 for Git.


### Install Blacklight's Ruby Gem dependencies:
You will need Rails gem version 2.3.11.  You can check if you have it installed:
  `gem list`
  
If you need to install rails 2.3.11:
 `sudo gem install -v=2.3.11 rails`
	
### Database dependencies
You can choose to use any database that has ruby on rails bindings, but sqlite and MySQL are used most commonly and are documented here. sqlite is not neccesarily recommended for production, but works great for quickly testing or proof of concept. 
 
* if you are using sqlite3:
	`sudo gem install sqlite3-ruby`

If you want to use sqlite, you will need to install sqlite3 and its ruby bindings

  On Red Hat Fedora the command is: 
	  `sudo yum install sqlite sqlite-devel ruby-sqlite3`

  On OSX macports (for older versions of OS X, 10.5+ include SQLite out
of the box) the command is: 
    `sudo brew install sqlite3 rb-sqlite3`

  On FreeBSD the commands are: 
```bash	  
  cd /usr/ports/databases/rubygem-sqlite3
  make install clean
```

* if you are using MySQL, make sure MySQL is installed, and run:
	`sudo gem install mysql2`

### Dependencies included with Blacklight

* Additional gems are declared in the Blacklight gemspec and will be installed when you run `bundle install`.
