# Setting Up
- Download and install [Vagrant](https://www.vagrantup.com/downloads.html)
- Extract the visualization_vagrant.zip file
- In the terminal, cd to that directory, which contains `Vagrantfile` from the extracted zip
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

# Development
- The project files (this git repository) are available in the `visualization` subdirectory of the directory with your Vagrantfile.
- Configuration options are specified in the `defaultconfig.php` file in the directory with your Vagrantfile.