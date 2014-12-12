## OrangeFS Testing

OrangeFS is tested with the OrangeFS test program and buildbot. The
OrangeFS test program is a series of python scripts that (1) create a
series of instances via Openstack or AWS (2) Build, install, and
configure OrangeFS (3) run the OrangeFS tests. Buildbot provides a front
end for the OrangeFS test program. The OrangeFS test program can also be
run directly from the command line.

The OrangeFS buildbot server is located at:
<http://buildbot-ofs.clemson.edu>. Use the development server for your
branch testing

Go to builders-\>Your builder. Select the options you want on the left
and click "force build" when you are ready. You can run one build at a
time.

'''OrangeFS buildbot testing has five steps:'''

1\. Get the latest test scripts from SVN

2\. Run the test scripts. This sets up the virtual cluster, builds,
installs, and tests OrangeFS. This can take a LONG time.

3\. Print out the test results

4\. Grep the results for failure status.

5\. Printout all commands run by buildbot on the virtual cluster. This
is extremely useful for debugging and finding out exactly what command
failed.

If all five are green in the waterfall view, then everything has passed.

'''Common failures by step:'''

1\. SVN error. This is very rare.

2\. Script failed to complete.

3\. No tests ran.

''2 = RED, 3 = RED:''

''If the script fails quickly, this is often due to a problem building
the image or a problem with OpenStack networking.''

''If the script failed later, this may be due to a problem building or
running OrangeFS.''

''2 = RED, 3 = GREEN:''

''Either the script timed out during testing or the developer selected
the "Stop all tests on test failure" option.''

4\. Tests ran but failed.

''Check Step 3 to see the output of the entire OFSTest.log file.''

5\. Should always be green.

''This is a log of every single shell command run by the OrangeFS test
program and any other debug information the script decided to print to
it.''

If you want to stop a build, click on the current build and click "Stop
This Build"
