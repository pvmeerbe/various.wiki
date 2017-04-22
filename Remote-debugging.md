# Rubymine remote debugging

Remote debugging allows to use the Rubymine IDE to launch and debug a process/program running in another machine/container.

This is possible using diffent setups:
* manually starting a 'rdebug-ide' call on the remote machine  & link Rubymine by creating and launching a "Ruby remote debug" configuration
* Adding a remote SDK in Rubymine & use the normal Run & debug configurations (currently possible via SSH/SFTP/Vagrant & docker container) 

## Manually starting a 'rdebug-ide' call on the remote machine  & link Rubymine by creating and launching a "Ruby remote debug" configuration

* [on a remote system](https://confluence.jetbrains.com/plugins/servlet/mobile#content/view/59935568)
* [using docker container](http://bzzt.io/posts/updated-running-the-rails-debugger-in-a-docker-container-using-rubymine-on-a-mac)
* [ruby-debug-ide gem git repo](https://github.com/ruby-debug/ruby-debug-ide)

## Using remote SDK and SFTP
* [Adding SFTP deployment  & related remote sdk ](https://confluence.jetbrains.com/display/RUBYDEV/Configuring+Remote+Interpreters?desktop=true&macroName=unmigrated-inline-wiki-markup)

## Using remote SDK and SSH
* [step by step instructions](https://www.jetbrains.com/help/ruby/2016.1/configuring-remote-interpreters-via-ssh.html)

This setup requires
* adding a "deployment configuration" in Rubymine to keep source code in sync between Rubymine and the remote machine
* an sshd server running on the remote machine
* rsync to be installed on the remote machine (used to sync the SDK gems from the remote server to Rubymine)

The default run and debug commands from Rubymine can now be used once the remote SDK is configured.

## Using remote SDK with a Docker and docker compose setup

Currently only remote debugging with docker container is supported, docker-compose is not yet available...

* [using docker container (Rubymine feature announcement)](https://blog.jetbrains.com/ruby/2017/02/rubymine-2017-1-eap-8-puppet-module-generation-docker-support/#comment-225513)

Problems have been reported related to user (bundle gems) not being available in the added remote SDK. Solution seems to be adding a _**GEM_PATH**_ environment variable. More info https://youtrack.jetbrains.com/issue/RUBY-17791#comment=27-1957406 


Related Rubymine issues
* [17791 - Ruby remote interpreter with Docker](https://youtrack.jetbrains.com/issue/RUBY-17791)
* [19310 - Support docker-compose](https://youtrack.jetbrains.com/issue/RUBY-19310)
* [19311 - Debug ruby application in Docker container](https://youtrack.jetbrains.com/issue/RUBY-19311)
* [19352 - Using docker-compose: Can't add Docker SDK from existing container](https://youtrack.jetbrains.com/issue/RUBY-19352)


