## OrangeFS Automated Testing System

'''Problem:'''

While various OrangeFS testing systems have been designed in the past,
currently, no single system allows developers to easily test the system
or to be notified of possible problems caused by changes to the source
tree. Current testing systems are either inadequate, too narrow in scope
of functionality, too cumbersome for developers to use, not scalable to
different possible test cases or environments, or too difficult to
maintain and expand functionality.

'''Goals:'''

The goal of the OrangeFS Automated Testing System (OFSTest) is to create
a single testing suite that meets the following goals:

1\. Able to test the functionality of all major areas of
OrangeFS.[BR](BR)

2\. Easily extensible and maintainable to allow for easy addition of new
functionality tests.[BR](BR)

3\. Portable to a variety of different OrangeFS installations and
systems.[BR](BR)

4\. Customizable to be able to test multiple configurations of OrangeFS.
[BR](BR)

5\. Easy for developers to use in order to encourage more frequent and
thorough testing during development, leading to better, higher quality
code.[BR](BR)

6\. Automated, to allow for continuous integration testing. [BR](BR)

'''What is OFSTest?:'''

The OFSTest system is a series of Python scripts that does the
following:

1\. Create new virtual nodes on an OpenStack/EC2 cloud, if
necessary.[BR](BR)

2\. Gather information about the nodes in the proposed OrangeFS
cluster.[BR](BR)

3\. Download the OrangeFS source from SVN, tarball, a local directory,
or a directory on the cluster.[BR](BR)

4\. Compile and deploy OrangeFS on the cluster.[BR](BR)

5\. Run various functionality tests on the cluster.[BR](BR)

6\. Log results of the functionality tests. [BR](BR)

'''Requirements:'''

What you need to run OFSTest from the command line. (as of 10/16/2013)

On the machine running OFSTest:

1\. python and python-boto[BR](BR)

2\. If using OpenStack/EC2, the ec2-credentials need to be downloaded
from the OpenStack interface.[BR](BR)

On the (virtual) cluster:

1\. Passwordless SSH access to the nodes in your cluster for a single
user.[BR](BR)

2\. Passwordless sudo access for that user.[BR](BR)

'''Running OFSTest:

Command Line:'''

The most powerful option for running OrangeFS test is the command line.

Download the current version of OrangeFS from svn.

<http://www.orangefs.org/svn/orangefs/branches/OFSTest>

The script "start\_test" will start the test. The syntax is as follows:

./start\_test -f \<configuration file\> -d \<output directory\>

The OrangeFS configuration file configures the options for the OrangeFS
test. You can read more about [OFSTest Config File
Options](OFSTest%20Config%20File%20Options) here.

The output directory is created if it does not exist. All output is
stored in the output directory.

'''Results:'''

The results of the tests are printed to the OFSTest.log file. The output
of each individual test is printed to it's own log file. The output logs
contain:

1\. The command that was run from the OFSTest machine [BR](BR)

2\. The return code[BR](BR)

3\. stdout[BR](BR)

4\. stderr[BR](BR)

'''Web Interface'''

Developers who do not need the power and flexibility of the command line
may prefer the web interface. The web interface is designed with
buildbot.

buildbot provides the automated build testing for OrangeFS.

Additionally, developers may authenticate to buildbot and run their own
custom builds against any SVN branch. Each authenticated user will have
their own custom builder and buildslave for testing.

The current location of the official OrangeFS buildbot is
<http://buildbot-ofs.clemson.edu:8010/>
