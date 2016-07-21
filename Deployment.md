## Deployment dependencies

* **[Ansible (version 2.x)](http://docs.ansible.com/)**
  - Install `ansible` via apt (Ubuntu), yum (Fedora), [homebrew][homebrew] (OS
    X), etc. See the [Ansible installation
    instructions](http://docs.ansible.com/intro_installation.html) for detailed,
    platform-specific information.

[homebrew]: http://brew.sh/
[cask]: http://caskroom.io/

## Production

Provision a newly created production server:

```
./deploy/run-playbook.sh init production
```

Deploy `master` branch to the provisioned production server:

```
./deploy/run-playbook.sh deploy production
```

### Notes

* You should be able to restart the bot service with the following command (you'll need to enter your sudo password), and all active integration bots should disconnect and reconnect:
  * `ssh -t skillsbot.bocoup.com sudo service slack_bot restart`

## Vagrant

In order to test deployment before actually deploying to production, follow these instructions:

### Additional dependencies
* **[VirtualBox](https://www.virtualbox.org/)**
  - [Download](https://www.virtualbox.org/wiki/Downloads) (All platforms)
  - Install `virtualbox` via [homebrew cask][cask] (OS X)
* **[Vagrant](https://www.vagrantup.com/)**
  - [Download](http://docs.vagrantup.com/v2/installation/) (All platforms)
  - Install `vagrant` via [homebrew cask][cask] (OS X)
* **[vagrant-hostsupdater](https://github.com/cogitatio/vagrant-hostsupdater)**
  - Install with `vagrant plugin install vagrant-hostsupdater` (All platforms)

### Set up a slack app for testing

By default, production secrets are baked into the upstart script. This is great for deploying the app to the production server, but isn't great for testing. _Testing MUST be done on a totally separate slack app, using a totally separate database._

If you haven't already created a dev slack app and database per the [Development](https://github.com/bocoup/skillsbot/wiki/Development) instructions, do so now. If you have already created one, you may need to modify it, per the following:

Note these amendments to the Development instructions:

* _Don't_ run ngrok.
* _Do_ use <https://skillsbot.loc> and <https://skillsbot.loc/authorize> for the slack app URLs.
* _Don't_ actually run the server with the `npm run start-dev` command, or any of the instructions following it.
* _Do_ add the Bocoup db secrets to your `.env` file via the instructions in step 1 of the [Importing Bocoup expertise data](https://github.com/bocoup/skillsbot/wiki/Development#importing-bocoup-expertise-data) section.

### Create the vagrant box

1. Initialize and provision the vagrant vm
 * `vagrant up`
1. Change `/etc/init/slack_bot.conf` upstart script environment vars to dev values for testing
 * See the [modify the upstart script](#modifying-the-upstart-script) section for specific instructions.

#### Modify the upstart script

1. Ssh into the vagrant box and edit the bot upstart script:
 * `ssh -t skillsbot.loc sudo vim /etc/init/slack_bot.conf`
2. In Vim, enter the following case-sensitive commands:
  * `/env` then the `<Enter>` key
    * move the cursor to the first occurrence of `env`
  * `dip`
    * delete the paragraph under the cursor
  * `k`
    * move up one line
  * `:r !sed 's/^/env /' /mnt/vagrant/.env` then the `<Enter>` key
    * insert the contents of your `.env` file below the cursor, prepending `env ` to each line
  * `:wq` then the `<Enter>` key
    * save changes and quit


If you make a mistake and need to reset the upstart script to its default values, run:

```
./deploy/run-playbook.sh configure vagrant --tags=services
```

### Deploy and test the slack app

1. Depending on what version of the app you want to deploy, run one of the following commands (you can run any of these commands at any time to re-deploy)
 * Deploy the local `HEAD` commit:
   * `./deploy/run-playbook.sh deploy vagrant local=true`
 * Deploy the origin `master` branch:
   * `./deploy/run-playbook.sh deploy vagrant`
 * Deploy the origin commit SHA `abcdef`:
   * `./deploy/run-playbook.sh deploy vagrant commit=abcdef`
1. Visit <https://skillsbot.loc> and add the app to the Bocoup slack team for testing
1. You should be able to interact with the bot in DM, like `/dm @skillsbot_yourname help`

### Notes

* You should be able to restart the bot service with the following command, and all active integration bots should disconnect and reconnect:
  * `ssh skillsbot.loc sudo service slack_bot restart`
* You should be able to restart the vagrant vm with the following command, and all active integration bots should reconnect automatically when the box restarts:
  * `ssh skillsbot.loc sudo shutdown -r now`