# Note

SLK uses a few softwares that has to be installed separately. The following section describes how to install all of them.

# Step by Step

### STEP 1: Install and Configure Hadoop

All the tests has been made using Hadoop 0.20.2 with Java 7. SLK may present unexpected behavior with newer versions.
Never forget to set the $HADOOP_HOME enviroment variable.

### STEP 2: Install and Configure Hive

All the tests has been made using Hive 0.6.0. SLK may present unexpected behavior with newer versions.
Never forget to set the $HIVE_HOME enviroment variable.

### STEP 3: Install and Configure Likwid

**A modified release of Likwid 4 has been included on SLK package. Please, use this release or SLK may not work.**

1 - Log as root

2 - Enable the MSR module at the kernel:

    $ modprobe msr

3 - Go to Likwid directory (you can move the directory, if necessary)

4 - Make and install

    $ make
    $ make install

6 - Add this line to your .bashrc (change if necesary):

    export LD_LIBRARY_PATH=/usr/local/lib
    export LIKWID_HOME="/home/soft/likwid/"
    if test -d "$LIKWID_HOME"; then
	    export PATH="$LIKWID_HOME/sbin:$LIKWID_HOME/bin/:$PATH"
    fi

7 - Type the following comands:

    $ setcap cap_sys_rawio+ep /usr/local/bin/likwid-perfctr
    $ setcap cap_sys_rawio+ep /usr/local/bin/likwid-topology
    $ setcap cap_sys_rawio+ep /usr/local/sbin/likwid-accessD
    $ chmod 666 /dev/cpu/*/msr
    $ chown root:root /usr/local/sbin/likwid-accessD
    $ chmod 7155 /usr/local/sbin/likwid-accessD


8 - Type 'likwid-perfctr -a' and see if it works.

If you need more information about Likwid, please visit the official wiki of the tool by clicking [here](https://github.com/RRZE-HPC/likwid/wiki).

### STEP 4: Install and configure PostgreSQL

1 - Install postgreSQL

2 - Create an user for SLK

3 - Create a database for SLK

4 - Grant all access to the database

### STEP 5: Install and configure Apache Server and PHP5

Apache server and PHP5 are nedeed to run the web interface.
The web interface files can be found at SLK/src/www. You can either move the entire directory to your www localhost directory or either set your www localhost folder to the path given. Both solutions must work.

### STEP 6: Install and Configure SLK

1 - Go to the main directory of SLK

2 - Modify 'config' following the instructions given there

3 - Insert the following line to your .bashrc (change if necessary):

 	export SALAAK_HOME="	/home/{username}/salaak/"
	if test -d "$SALAAK_HOME"; then
		export PATH="$SALAAK_HOME/sbin:$LIKWID_HOME/bin/:$PATH"
	fi	

3 - Run the SLK's install script:

    $ sh install.sh
