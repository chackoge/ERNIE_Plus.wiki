== Linux VM ==
=== Create a VM in Oracle Cloud (OCI) ===

# Select Oracle Linux image
# Ashburn AD2 region
# Customize shape:
#* AMD
#* 64 CPU cores
#* 128 GB VM
# Put it into a private subnet
# Wait until the VM is created. Enable Bastion in plug-ins.
# Create a session on the bastion.
# Copy and paste SSH command from the bastion session context menu
#* The command can be actually much simplified to <code>ssh -J {bastion session host} {user}@{machine private IP}</code>
#* OCI provides only private DNS, so a publicly available host has to be accessed by IP until you associate a hostname yousrself: via <code>/etc/hosts</code>, configuring your own DNS records or using a Dynamic DNS third-party service.

==== Configure groups and users ====

# Increase <code>sudo</code> timeout: set <code>sudo sed --in-place --regexp-extended 's/(Defaults.*env_reset).*/\1,timestamp_timeout=60/' /etc/sudoers</code>
# Create the core team group: <code>sudo groupadd devs</code>
# [ ] TBD. Create end user group: <code>sudo groupadd devs</code>
# Configure SSH: upload and copy [https://github.com/NETESOLUTIONS/ERNIE/blob/master/Config/Linux/etc/ssh/sshd_config sshd_config] file to <code>/etc/ssh/</code>

== Interactive Tools ==

* DNF – The Next Generation Package Management Utility: <code>yum install dnf -y</code>
* <code>Midnight Commander</code>, an Orthodox File Manager (OFM): <code>sudo yum install -y mc</code>
** ''v4.8.27 package errors out with dnf, but works with yum!''
* <code>glances</code>, advanced <code>top</code>-like server resource stats: <code>sudo dnf install -y glances</code>
* [ ] TBD. SELinux troubleshooting tool: <code>sudo dnf install -y setroubleshoot</code>
* <code>AJPClient vBugFix</code>
*# [https://bz.apache.org/bugzilla/attachment.cgi?id=25106 Download] (see [https://bz.apache.org/bugzilla/show_bug.cgi?id=47242 ASF Bugzilla – Bug 47242 request for AJP command line client])
*# <code>sudo mv -v ajpc.jar /usr/local/bin/</code>

== Script Tools ==

* PCRE grep: <code>sudo dnf install -y pcre-tools</code>
* GNU Parallel: <code>sudo dnf install -y parallel</code>

=== Storage ===

* Add attached block storage of 4 TB

=== Postgres ===
