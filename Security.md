Notes about Security Changes:

Email from Sam

    Hello,
    
    In a little bit I’ll be committing to trunk support for the new certificate-based security mode. This mode supplements the key-based security already in trunk.
    
     
    
    The configure.in file has been changed, so it’s best to do a “make clean”, “./prepare” and “./configure …” after updating to the new code.
    
     
    
    For configure, the --enable-security option is no longer used; the new options are --enable-security-key and --enable-security-cert for the preferred modes. Leaving off these options will disable security.
    
     
    
    Instructions for key-based security are still in doc/robust-security-config.tex. Instructions for cert-based security aren’t available yet, but I will be writing them up soon. However, it will be helpful to just run in no-security mode, to track down any bugs in the common code. I will be working on automated testing for the security modes; the current testing should work for no-security mode, as there are no configuration changes to make.
    
     
    
    Now here’s a conceptual change that will affect future code. In certificate mode, a credential doesn’t contain the uid and group(s) of the user; these are set to PVFS_UID_MAX which is 32-bit INT_MAX. Instead the server maps these values when needed. Currently our only mapping back-end is LDAP. (You’ll therefore need OpenLDAP for --enable-security-cert.) The mapping is based on the user certificate’s subject string.
    
     
    
    Let’s call the uid used by the system, i.e. the one in /etc/passwd, the “local uid”. The uid used by OrangeFS will be called the “OrangeFS uid”. Prior to cert-based security, these were always the same. Now they can be different.
    
     
    
    Here are the ramifications:
    
    Client-side apps can never assume that a local uid is the same as an OrangeFS uid. Currently no apps do this. It’s best to just call PVFS_util_gen_credential_defaults() and treat the credential as opaque. If you need to set the owner/group of a file, use getuid() or getpwnam() etc. to get the desired value, rather than pulling it out of the credential. (* see footnote)
    
     
    
    Server-side apps also shouldn’t pull values directly from the credential. If you need a uid, first ask why. If it’s just to check permissions, a capability should be used. (Capabilities are generated in the get-attr SM.) If you do need a uid then, regardless of the security mode, use PINT_map_credential(). Here’s an example:
    
     
    
                    #include “pint-uid-map.h”
    
     
    
    int my_function(PVFS_credential *cred, …)
    
    {
    
                    PVFS_uid uid;
    
                    uint32_t num_groups;
    
                    PVFS_gid group_array[PVFS_REQ_LIMIT_GROUPS];
    
                    int ret;
    
     
    
                    ret = PINT_map_credential(cred, &uid, &num_groups, group_array);
    
                    if (ret != 0) error…;
    
     
    
                    some_uid = uid;
    
                    some_group = group_array[0];
    
     
    
                    return ret;
    
    }
    
     
    
    To repeat, PINT_map_credential should be used in any security mode. (In no- and key-based security, it just pulls the values out of the credential.) The group array can be static like above. The group_array[0] is the primary gid.
    
    The most common server-side use for credentials is setting owner/groups of files. Hopefully I’ve taken care of the current ops like mkdir, crdirent etc.
    
     
    
    There is still plenty to be done, such as support for alternate clients like Windows and WebDAV.
    
     
    
    As always if you encounter any issues let me know. I’m very committed to getting the automated testing working so we can find issues.
    
     
    
    Thanks,
    
    Sam S.
    
     
    
    * Yes this email has a footnote :-) … Obviously if you use a uid from getuid() but this local uid doesn’t match the OrangeFS uid, that could be a problem. Ideally they could use nsswitch against LDAP so they would be the same. The other option is to defer to the server to do the mapping from the credential, although this would need to be coded depending on the situation.
