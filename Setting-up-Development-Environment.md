# Setting Up
- Download and install [Vagrant](https://www.vagrantup.com/downloads.html) and [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
- Extract the visualization_vagrant.zip file
- In the terminal, `cd` to the extracted zip directory (it should contain a file named `Vagrantfile`)
- Run `vagrant up` to create the machine, and install the necessary software in it (after the first time, this will simply boot the virtual machine)
- Run `vagrant ssh` to SSH into the virtual machine
- If all works, go to [ltiapps.net/test/tc.php](http://ltiapps.net/test/tc.php) and use the following details to launch:
    - Launch URL: `http://192.168.33.101/launch.php`
    - Consumer key: `examplekey`
    - Consumer secret: `examplesecret`
    - Press "Save Data", then "Launch TP in new window"
- The dashboards are accessible at
    - [http://192.168.33.101/dashboard/content_recommender](http://192.168.33.101/dashboard/content_recommender)
    - [http://192.168.33.101/dashboard/student_skills](http://192.168.33.101/dashboard/student_skills)
    - [http://192.168.33.101/dashboard/scatterplot_recommender](http://192.168.33.101/dashboard/scatterplot_recommender)

# Development
- The project files (this git repository) are available in the `visualization` subdirectory of the directory with your Vagrantfile. Vagrant sets this up as a virtual machine shared folder, which makes it easier to edit files in your normal filesystem but still have the dashboard development server encapsulated in a disposable vm.
- Configuration options are specified in the `defaultconfig.php` file in the directory with your Vagrantfile. That file is symlinked into the actual dashboard config.php, so that actual configuration isn't stored in the git repository.
- The default IP address of this box is 192.168.33.101 , which can be changed in `Vagrantfile`.