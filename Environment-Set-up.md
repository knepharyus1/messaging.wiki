* Install Git: `sudo yum install git`
* Install Maven: `sudo yum install maven`
* Install Javac: `sudo yum install java-1.7.0-openjdk-devel`
* Install Java: `sudo yum install java-1.7.0-openjdk`
* Download Eclipse from http://www.eclipse.org
* Unpack Eclipse:

    `cd /opt`

    `sudo zcat <PATH_TO_ECLIPSE_PKG> | sudo tar xvf -`

    `cd /usr/local/bin`

    `sudo ln -s /opt/eclipse/eclipse eclipse`

* Open Eclipse and choose "Window -> Preferences -> Maven -> User Settings"
 * In "Global Settings," select "/etc/maven/settings.xml"
* Open Eclipse and choose "File -> New... -> Maven Project"
* Close Eclipse and run: `mvn -Declipse.workspace=<path_to_project> eclipse:configure-workspace`
