Here are the scripts used in this video:

## Proxmox Helper Script:

### Run this script on your Proxmox Instance using the terminal:

```
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/tools/pve/post-pve-install.sh)"
```

## Running the Proxmox Post-Install Script Manually:

If you would like to run these steps manually instead of using the helper script, follow the instructions below.

### Modifying Proxmox Repository Configuration

First, log in to your Proxmox server using SSH.
Open a terminal and connect using:

```
ssh root@Your-Proxmox-IP-Address
```

Example:

```
ssh root@10.10.10.50
```

Navigate to the repository configuration directory:

```
cd /etc/apt/sources.list.d/
```
### Disable the Proxmox PVE Enterprise Repository

```
nano pve-enterprise.sources
```

Add the following line at the end of the file:

`Enable: false`

The file should look like this:

```
Types: deb
URIs: https://enterprise.proxmox.com/debian/pve
Suites: trixie
Components: pve-enterprise
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
Enabled: false
```

To enable the repository you can remove the ``Enabled: false`` line, so the repository will look like this:

```
Types: deb
URIs: https://enterprise.proxmox.com/debian/pve
Suites: trixie
Components: pve-enterprise
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
```

To disable the Ceph repositories, it's the same idea: edit the Ceph repository with the command:

```
nano ceph.sources
```

Add the `Enabled: false` line at the bottom.

```
Types: deb
URIs: https://enterprise.proxmox.com/debian/ceph-squid
Suites: trixie
Components: enterprise
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
Enabled: false
```

And to re-enable the repository, you need to remove the ``Enabled: false`` line

```
Types: deb
URIs: https://enterprise.proxmox.com/debian/ceph-squid
Suites: trixie
Components: enterprise
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
```

You can also use the No Subscription repository for Ceph:

```
Types: deb
URIs: http://download.proxmox.com/debian/ceph-squid
Suites: trixie
Components: no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
```

To add the No Subscription repository:

Create a new file using the command ``touch proxmox.sources``
Then edit the file using the command: ``nano proxmox.sources``

Then add paste the following lines in the file:

```
Types: deb
URIs: http://download.proxmox.com/debian/pve
Suites: trixie
Components: pve-no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
```

### Updating Proxmox

Usually the helper script will ask you to update the system at the end, but you can update the system after adding your repositories:

```
apt update && update dist-upgrade -y
```

### Removing the subscription Nag message

This one is a bit more complex, but what we want to do is navigate to the following location:

```
cd /usr/share/javascript/proxmox-widget-toolkit
```

The file that we want to edit is called: "**proxmoxlib.js**" and before we edit this file, I will create a backup copy of the file with the following command:

```
cp proxmoxlib.js proxmoxlib.js.bak
```

Afterwards, you want to edit the file with the command:

```
nano proxmox.js
```

This is a very large file, but we can search for what we want, so we'll press **"CTRL + W"** on our keyboard and search for **"No valid subscription"**.

And we want to find this sections of the script:

```
        checked_command: function (orig_cmd) {
            Proxmox.Utils.API2Request({
                url: '/nodes/localhost/subscription',
                method: 'GET',
                failure: function (response, opts) {
                    Ext.Msg.alert(gettext('Error'), response.htmlStatus);
                },
                success: function (response, opts) {
                    let res = response.result;
                    if (
                        res === null ||
                        res === undefined ||
                        !res ||
                        res.data.status.toLowerCase() == 'NoMoreNagging'
                    ) {
                        Ext.Msg.show({
                            title: gettext('No valid subscription'),
                            icon: Ext.Msg.WARNING,
                            message: Proxmox.Utils.getNoSubKeyHtml(res.data.url),
                            buttons: Ext.Msg.OK,
                            callback: function (btn) {
                                if (btn !== 'ok') {
                                    return;
                                }
                                orig_cmd();
                            },
                        });
                    } else {
                        orig_cmd();
                    }
                },
            });
        },
```
And replace this block of code with this:

```
           checked_command: function (orig_cmd) {
                                  orig_cmd();
                    
           },
```
Then we'll and we'll run the command 
```
systemctl restart pveproxy
```

And that should get rid of the annoying subscription nag message when you log into Proxmox.

## Turning off the Cluster features

Then the helper script, turns off the HA feature if you request it, to turn it back on, use these commands:

### Re-Enabling High Availability (HA):
```
systemctl enable pve-ha-lrm 
systemctl start pve-ha-lrm 
systemctl enable pve-ha-crm 
systemctl start pve-ha-crm
```

### Turning on Corosync:

You can re-enable Corosync with the following command.

```
systemctl enable corosync
systemctl start corosync
```

## Modify the Default Storage Partitions

By default, Proxmox will format your storage into a Local Volume and a Local-LVM Volume. The Local Volume is able to store ISO Files, Backup Files and Container Templates but not Virtual Machine disk files for either VMs or Contains and the Local-LVM Storage can store Virtual Machine Disk but not ISO Files, Backup Files and Container Templates.

So what we can do is remove the Local-LVM partition and add that space to the Local Partition:

Back in my command line, I will enter the command:

```
root@pm1:~# lvs
  LV   VG  Attr       LSize   Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
  data pve twi-a-tz--  17.71g             0.00   1.58
  root pve -wi-ao---- <25.03g
  swap pve -wi-ao----  <7.38g
```

We can see that my ``data`` partition is 17.71g and my ``root`` partition is 25.05g. SO we can remove the ``data`` partition with the following command:

```
root@pm1:~# lvremove /dev/pve/data
Do you really want to remove active logical volume pve/data? [y/n]: y
  Logical volume "data" successfully removed.
```

Then we'll do another ``lvs``

```
root@pm1:~# lvs
  LV   VG  Attr       LSize   Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
  root pve -wi-ao---- <25.03g
  swap pve -wi-ao----  <7.38g
```

We can see that the ``data`` partition is now gone. So next, we'll extend the ``root`` partition to take up the space that the ``data`` partition left back. Then we'll do a ``lvs`` command to confirm that the root partition indeed took up the remaining space.

```
root@pm1:~# lvextend -l +100%FREE /dev/pve/root
  Size of logical volume pve/root changed from <25.03 GiB (6407 extents) to 52.12 GiB (13343 extents).
  Logical volume pve/root successfully resized.
root@pm1:~# lvs
  LV   VG  Attr       LSize  Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
  root pve -wi-ao---- 52.12g
  swap pve -wi-ao---- <7.38g
```

## Configuring Nested Virtualization

### Verify Virtualization on the Proxmox Host

This command will tell you if you CPU is AMD or Intel.

- VT-x = Intel
- AMD-V = AMD

```
lscpu | egrep "Virtualization|Vendor"
```

### Intel base CPU configuration

```
echo "options kvm-intel nested=Y" > /etc/modprobe.d/kvm-intel.conf
```
```
modprobe -r kvm_intel
```
```
modprobe kvm_intel
```

### Verify

```
cat /sys/module/kvm_intel/parameters/nested
```

## AMD base CPU configuration

```
echo "options kvm-amd nested=1" > /etc/modprobe.d/kvm-amd.conf
```
```
modprobe -r kvm_amd
```
```
modprobe kvm_amd
```


### Verify

```
cat /sys/module/kvm_amd/parameters/nested
```




