Below are the various options for the OFSTest configuration files.

```no-highlight
# name of output logfile
log_file="OFSTest.log"

#------------------------------
#
# node control/ec2 variables
#
#------------------------------

# are we using OpenStack/EC2
using_ec2=False

# Location of the ec2rc.sh file
ec2rc_sh=""

# path of ssh key used to access all nodes
ssh_key_filepath=""

# list of differing keypaths if applicable
# TODO: Add multikey functionality.
ssh_key_filepaths=[]

# Internal ec2 key name. Must be consistant accross nodes.
ec2_key_name=""

# Number of new ec2 nodes to be created. 
# If == 0, then using existing nodes.
number_new_ec2_nodes=0

# Image name to be launched for ec2 instance.
# Must be consistant across nodes.
ec2_image=""

# ec2 machine type (e.g. m1.medium)
# Must be consistant across nodes.
ec2_machine=""

# Should the nodes be deleted after testing?
ec2_delete_after_test=False

# EC2 domain
ec2_domain=None

# Associate external ip address with EC2 nodes.
ec2_associate_ip=False

# list of node ip addresses. If a private network is used, this is the
# Internal network.
# elements are separated by spaces
#node_ip_addresses=192.168.56.10 192.168.56.11 192.168.56.12
node_ip_addresses=[]

# list of addresses accessible from the local machine.
# if node_ip_addresses is accessible, this need not be set.
node_ext_ip_addresses=[]

# single username to access all nodes
node_username="ec2-user"

# usernames for login of individual nodes, if necessary
node_usernames=[]

# no longer needed
ofs_fs_name=None

#------------------------------
#
# OrangeFS configuration
#
#------------------------------

# location of OrangeFS source
ofs_resource_location=""

# What package is the OrangeFS source? SVN, TAR, Local Dir, Node? 
ofs_resource_type=""


# Additional options for pvfs2genconfig to generate Orangefs.conf file
pvfs2genconfig_opts=""

#------------------------------
#
# build options
#
#------------------------------


# --enable-fuse
install_fuse=False
    
# --prefix=
install_prefix=None

# --with-db=
db4_prefix="/opt/db4"

# add --with-kernel option
install_OFS_client=True

# add --enable=shared
install_shared=False

# --enable-strict
enable_strict=True

# disable security. Options are "Key" and "Cert"
ofs_security_mode=None

# build the kernel module?
ofs_build_kmod=True

# compile with -g debugging option?
ofs_compile_debug=True

# list of patches to patch OrangeFS source
ofs_patch_files=[]

# username of svn user. Allows checkout instead of export
svn_username=None

# Additional options for configure
configure_opts=""

#------------------------------
#
# installation options
#
#------------------------------


# Mount the filesystem after setup
mount_OFS_after_setup=True

# Mount filesystem using the fuse module instead of kernel module.
ofs_mount_as_fuse=False

# Install OrangeFS tests
install_tests=True

# Install and start the OrangeFS server software
install_OFS_server=True

# Install MPI software, including Torque
install_MPI=False

# Additional installation option
install_opts=""


#------------------------------
#
# existing installation options
#
#------------------------------


# location of suite of testing benchmarks
ofs_extra_tests_location=None

# location of PVFS2TAB_FILE. Mountpoint will be read from file
ofs_pvfs2tab_file=None

# location of orangefs on the main node
ofs_source_location=None

#Location of OrangeFS.conf file
ofs_config_file=None

# Delete data on OrangeFS partition
delete_existing_data=False

# OrangeFS mount point
ofs_mount_point=None

# Override the hostname given by hostname command. Will force the
# hostname to be the value provided. Needed to workaround
# a bug on some ec2 setups.
ofs_host_name_override=[]


#------------------------------
#
# Test Flags
#
#------------------------------

run_sysint_tests=False
run_usrint_tests=False
run_vfs_tests=False
run_fuse_tests=False
run_mpi_tests=False
       
```
