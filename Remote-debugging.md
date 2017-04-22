Remote debugging allows to use the Rubymine IDE to launch and debug a process/program running in another machine/container.

This is possible using diffent setups:
* Directly using 'rdebug-ide' gem on remote machine in combination with the "Ruby remote debug" RubyMine configuration
* Adding a remote SDK in Rubymine & use the normal Run & debug configurations (currently possible via SSH/SFTP/Vagrant & docker container) 

# Directly using 'rdebug-ide' 

This setup requires
1. Include the [ruby-debug-ide](https://github.com/ruby-debug/ruby-debug-ide) gem into the  rails repository
1. Manually starting a 'rdebug-ide' call on the remote machine
1. link Rubymine by creating and launching a "Ruby remote debug" configuration

* [step by step info on a remote system](https://confluence.jetbrains.com/plugins/servlet/mobile#content/view/59935568)
* [step by step info using docker container](http://bzzt.io/posts/updated-running-the-rails-debugger-in-a-docker-container-using-rubymine-on-a-mac)

# Using remote SDK

Different methods are available for configuring a  remote SDK. 
The default run and debug commands from Rubymine can be used once the remote SDK is configured.

## local gems with bundle
Problems have been reported related to user (bundle gems) not being available in the added remote SDK. Rubymine uses the "gem environment gempath" call to detect remote gems to sync. Make sure the bundle gems directory is shown here. This can be achieved by ensuring a _**GEM_PATH**_ environment variable is set ( special attention is required when SSH is used as remote SDK, add env variable in .bashrc). 

More info 
* https://youtrack.jetbrains.com/issue/RUBY-17791#comment=27-1957406 (via docker-compose; GEM_PATH problem)
* https://youtrack.jetbrains.com/issue/RUBY-19347 (via SSH ; rsync problem  & GEM_PATH problem)

## Rsync to keep local copy and remote gemset in sync
As of RubyMine 2016.3 rsync is used to speed up syncing of the gemset local copy. This requires
* rsync to be installed on the machine running RubyMine
* rsync to be installed on the remote machine

More information:
* [announcement](https://blog.jetbrains.com/ruby/2016/09/rubymine-2016-3-eap-is-open/)
* [detailed info](https://confluence.jetbrains.com/display/RUBYDEV/Faster+Remote+Gem+Downloading+with+Rsync)


## Using SFTP & Deployment configuration
* [step by step info](https://confluence.jetbrains.com/display/RUBYDEV/Configuring+Remote+Interpreters?desktop=true&macroName=unmigrated-inline-wiki-markup)

## Using Vagrant
* [step by step info](https://www.jetbrains.com/help/ruby/2017.1/configuring-remote-interpreters-via-vagrant.html)

## Using SSH
* [step by step instructions](https://www.jetbrains.com/help/ruby/2017.1/configuring-remote-interpreters-via-ssh.html)

This setup requires
* adding a "deployment configuration" in Rubymine to keep source code in sync between Rubymine and the remote machine
* an sshd server running on the remote machine
* rsync to be installed on the remote machine AND on the machine running RubyMine, used to sync the SDK gems from the remote server to Rubymine( see https://youtrack.jetbrains.com/issue/RUBY-19347#u=1492700684969 & https://youtrack.jetbrains.com/issue/RUBY-18555#tab=History )

## Using Docker and docker compose setup

* [using docker container (Rubymine feature announcement)](https://blog.jetbrains.com/ruby/2017/02/rubymine-2017-1-eap-8-puppet-module-generation-docker-support/#comment-225513)
* [step by step info](https://blog.jetbrains.com/ruby/2017/03/rubymine-2017-1-rc1-improved-docker-support/)
* [RubyMine docs](https://www.jetbrains.com/help/ruby/2017.1/configuring-remote-interpreters-via-docker.html)

From rubymine blog (10/3/2017 , version 2017.1) : 
> Please note that RubyMine doesn’t support Docker Compose — уеt. We are planning to add it along with the ability to debug Ruby/Rails apps.


This is planned for release 2017.2 (July 2017).

* [RubyMine Roadmap](https://confluence.jetbrains.com/display/RUBYDEV/Development+Roadmap?desktop=true&macroName=unmigrated-wiki-markup)
* [Changelogs](https://confluence.jetbrains.com/plugins/servlet/mobile#content/view/85756803)

Related Rubymine issues
* [17791 - Ruby remote interpreter with Docker](https://youtrack.jetbrains.com/issue/RUBY-17791)
* [19310 - Support docker-compose](https://youtrack.jetbrains.com/issue/RUBY-19310)
* [19311 - Debug ruby application in Docker container](https://youtrack.jetbrains.com/issue/RUBY-19311)
* [19352 - Using docker-compose: Can't add Docker SDK from existing container](https://youtrack.jetbrains.com/issue/RUBY-19352)
* [18379 - Run and debug an app inside of a docker-compose service](https://youtrack.jetbrains.com/issue/RUBY-18379)



