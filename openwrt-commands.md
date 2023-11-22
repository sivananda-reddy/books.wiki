1.Install packages needed for OpenWrt in Ubuntu
$ sudo apt update; sudo apt install -y build-essential ccache ecj fastjar file g++ gawk gettext git java-propose-classpath libelf-dev libncurses5-dev libncursesw5-dev libssl-dev python python2.7-dev python3 unzip wget python3-distutils python3-setuptools rsync subversion swig time xsltproc zlib1g-dev
2.	Download DoodleLabs OpenWRT repo
$ git clone git@bitbucket.org:doodlelabs/lede.git (For main DoodleLabs OpenWRT code)
$ git clone git@bitbucket.org:doodlelabs/luci.git (For Luci code)
3.	Configure the build 
$ cd to lede directory
$ ./config.sh (for normal build) OR
$ ./config.sh -h (list all build options)
4.	Build the firmwares 
$ make -j$(nproc) // Fast compiling (First build takes about several hours. Subsequent build takes 10-30mins)
$ make -j16 V=s // For 8 core processor 16 threads are possible, so maximum 16 can be given. 
$ make // Slow compiling
5.	Final firmwares are in bin/targets/ar71xx/generic/
doodle-labs-firmware-*-smartradio_tx99_rwart-squashfs-sysupgrade.bin: TX99 firmware – for HW team development (created by ./config.sh -t option)
doodle-labs-firmware-*-smartradio_rwart-squashfs-sysupgrade.bin: ART partition writable firmware – for development
doodle-labs-firmware-*-smartradio -squashfs-sysupgrade.bin: Normal firmware – for customer
3.2	Some directory of interests
lede/package/doodlelabs : Contains DoodleLabs major codes/customization
lede/build_dir/target-mips_24kc_musl/linux-ar71xx_generic/backports-4.19.161-1/drivers/net/wireless/ath/ath9k: Mac802.11 ath9k driver for DoodleLab device (Note that this is under build_dir, not part of the lede git repo)
3.3	Other make options in the build environment
$ make menuconfig  // Display menu to config the build
$ make prereq // check packages dependencies
Building single Packages
-	When developing or packaging software, it is convenient to be able to build only the package in question (e.g. with package jsonpath):
$ make package/utils/jsonpath/compile V=s
-	 Or if a rebuild: $ make package/ut/{clean,compile} V=s
Compile all OpenWrt packages
$ CONFIG_ALL=y make -i
Skipping failed packages
-	If you are building everything (not just the packages to make a flashable image), you will probably want to keep building all packages even if some have compile errors and won't be built.
$ make -i <make options>
Clean
-	$ make clean // deletes contents of the directories /bin and /build_dir. make clean does not remove the toolchain, and it also avoids cleaning architectures/targets other than the one you have selected in your .config. It is a good practice to do make clean before a build to ensure that no outdated artefacts have been left from the previous builds. That may not be necessary always, but as a general rule it helps to ensure quality builds.
-	$ make dirclean // deletes contents of the directories /bin and /build_dir and additionally /staging_dir and /toolchain (=the cross-compile tools), /tmp (e.g data about packages) and /logs. 'Dirclean' is your basic “Full clean” operation.
-	$ make distclean // nukes everything you have compiled or configured and also deletes all downloaded feeds contents and package sources. CAUTION: In addition to all else, this will erase your build configuration (<buildroot_dir>/.config). Use only if you need a “factory reset” of the build system!

3.4	Advanced build option
Working with patches: https://openwrt.org/docs/guide-developer/build-system/use-patches-with-buildsystem


Use the iw command to display peer links or a table of reachable nodes in your mesh

dev <devname> set txpower <auto|fixed|limit> [<tx power in mBm>]

iw dev phy0 set txpower limit 316

iw dev wlan0 station dumpG
iw dev $MESH_IFACE mpath dump

umount /overlay; firstboot -y && reboot


git tag -a firmware-2022-09_ce_certification -m "message" // Tag the latest HE
git tag -a <tag_name> <commit_sha> -m "message" // Tag to the commit



git push --tags // Push the tags to remote

git push --delete origin tagname   // Delete tag on remote


 * [new tag]               firmware-2022-09_CE_certificatation -> firmware-2022-09_CE_certificatation
 * [new tag]               firmware-2022-09_ce_certification -> firmware-2022-09_ce_certification




git tag -d <tag_name>  //Delete the tag on local

fes_apply_defaults.sh	
fes_update.sh radio1
/usr/share/.doodlelabs/fes/RM-2450-2L-X

def_cc="ZJ"

iw phy phy1 interface add mon1 type monitor flags active
iw dev
iw dev wlan0 del
ifconfig mon1 up

include/net/cfg80211.h

debug in kernel

printk(KERN_ERR "failed to register ath10k pci driver: %d\n",
                       ret);
					   
					   package/kernel/mac80211/patches/ath/9593-mac80211-fix-mcs-rate-change.patch
					   
change / charectures in vim with empty

:%s#stringwith/##g		   
					   
					   -	Current version of the firmware
$ cat /etc/banner
-	Kernel and System log
Kernel log
$ dmesg
System log
$ cat /var/log/messages
-	List all install packages
$ opkg list_installed
-	iw command 
$ iw list // List all interfaces
$ iw wlan0 info // Information about Wlan0
$ iw phy0 info // Information about Phy0

$ iw wlan0 set txpower fixed 2000 //Set transmit power (2000=20 dBm, /100)
$ iw wlan0 set txpower auto

$ iw dev wlan0 station dump // Dump all information of wlan0
$ iw dev wlan0 station del <MAC_ID>  // delele station from wlan0

$ iw wlan1 set bitrates ht-mcs-2.4 2 // Force to use MCS 15
$ iw wlan0 set bitrates // Back to MCS auto


 git commit  -s -m "tx99: Adding tx99 scripts for 11g mode"
 
See https://wireless.wiki.kernel.org/en/users/documentation/iw for more information
-	fes_model.sh command
To check current firmware type
$ fes_model.sh //Result show only get option mean normal firmware, with get|set option mean RWART firmware
To read current model
$ fes_model.sh get //Show current device model e.g: RM-915-2J-X
To change current model
$ fes_model.sh set new_model //Only work in RWART firmware, set new device model, reboot device for new model to take effect
-	UCI services and options 
Change firewall option and restart firewall
$ uci set firewall.Allow_iperf3.enabled=1
$ uci commit
$ /etc/init.d/firewall restart

Change antenna option and restart radio
$ uci set wireless.radio0.rxantenna=1 // or “1 2” – for using both antenna
$ uci set wireless.radio0.txantenna=1
$ uci commit
$ wifi

Change wirelss channel and restart radio
$ uci set wireless.radio0.channel=120 
$ uci commit
$ wifi
-	iperf3 command

Start iperf3 server
$ iperf3 -s
	Start iperf3 client and measure the throughput (default duration in 10s)
$ iperf3 -c aaa.bbb.xxx.yyy // aaa.bbb.xxx.yyy is IP address of iperf3 server. If iperf3 client shows “Connection refused”, likely reason is firewall port 5201 is not opened in iperf3 server

-	Change mode mesh to ap/wds client etc
/usr/share/simpleconfig/setup.sh mesh 
Other mode can be: meshmerize | mesh_and_ap | mesh_gw | mesh_multi | wds_ap | wds_ap_gw | wds_client 

set serverip 192.168.1.100
set ipaddr 192.168.1.103
saveenv
tftpboot 0x80060000 dl.bin
sf erase 0xC0000 +${filesize}
sf write 0x80060000 0xC0000 ${filesize}
reset


 ath_dbg(common, CHAN_CTX,
                "Remove VIF (addr: %pM, type: %d, p2p: %d) from channel context: %d MHz (%d MHz)\n",
                vif->addr, vif->type, vif->p2p,
                conf->def.chan->center_freq,
                ath9k_cmn_chan_center_to_physical(conf->def.chan->center_freq, hw->wiphy));
				
ath9k_cmn_get_channel(sc->hw, ah, &chandef);
ath9k_init_band_txpower

struct ieee80211_channel *chan;
struct ath_hw *bh = sc->sc_ah;
struct ath_common *common = ath9k_hw_common(ah);
ath9k_cmn_get_channel(sc->hw, bh, &chandef);


find fes version
----------------
dl-prism-ctrl 0 15

/usr/share/simpleconfig/setup.sh -e false mesh ap_
no_fes

meshif <netdev> bridge_loop_avoidance




struct ath_hw *ah = sc->sc_ah;
struct ieee80211_hw *hw = sc->hw;
struct cfg80211_chan_def *chandef = &sc->cur_chan->chandef;


 iw wlan1 set bitrates ht-mcs-2.4 3
 
 print_mac
 sdata->vif.addr
 
 print interface name
 sdata->name
 
 Replace "backports-4.19.161-1/" to empty
 :%s#backports-4.19.161-1/##g
 
 
 https://whereby.com/simonwunderlich
 
 
 set_bss_code_flow
 ------------------
 https://www.ece.iastate.edu/~kothari/LinuxResults/results-2.6.28/types/cfg80211_registered_device.mtx/cfg80211_registered_device.mtx%20nl80211_set_bss%20linux_2.6.28_net_wireless_nl80211.c.dot.fix.dot-%20HL.dot.png
 
 main branch
 -------------------
 git checkout remotes/origin/doodlelabs/openwrt-v19.07
 
 git push origin --delete test
 
 
 debug_example
 -------------------
 printk("ieee80211_tx_h_rate_ctrl: File=%s line=%d tx->sdata->name=%s  sdata->vif.bss_conf.basic_rates=%d\n ",__FILE__,__LINE__,tx->sdata->name,tx->sdata->vif.bss_conf.basic_rates);
 printk("\nieee80211_prep_connection: File=%s Line=%s sdata->name=%s sdata->vif.bss_conf.basic_rates=%d\n",__FILE__,__LINE__,sdata->name,sdata->vif.bss_conf.basic_rates);


get ip address from mac
------------------------------
. /usr/share/simpleconfig/get_ip_from_mac.sh 



III.	Build the firmware for the DoodleLabs Smart Radio
3.1	Build the firmwares
1.	Install packages needed for OpenWrt in Ubuntu
$ sudo apt update; sudo apt install -y build-essential ccache ecj fastjar file g++ gawk gettext git java-propose-classpath libelf-dev libncurses5-dev libncursesw5-dev libssl-dev python python2.7-dev python3 unzip wget python3-distutils python3-setuptools rsync subversion swig time xsltproc zlib1g-dev
2.	Download DoodleLabs OpenWRT repo
$ git clone git@bitbucket.org:doodlelabs/lede.git (For main DoodleLabs OpenWRT code)
$ git clone git@bitbucket.org:doodlelabs/luci.git (For Luci code)
3.	Configure the build 
$ cd to lede directory
$ ./config.sh (for normal build) OR
$ ./config.sh -h (list all build options)
4.	Build the firmwares 
$ make -j$(nproc) // Fast compiling (First build takes about several hours. Subsequent build takes 10-30mins)
$ make -j16 V=s // For 8 core processor 16 threads are possible, so maximum 16 can be given. 
$ make // Slow compiling
5.	Final firmwares are in bin/targets/ar71xx/generic/
doodle-labs-firmware-*-smartradio_tx99_rwart-squashfs-sysupgrade.bin: TX99 firmware – for HW team development (created by ./config.sh -t option)
doodle-labs-firmware-*-smartradio_rwart-squashfs-sysupgrade.bin: ART partition writable firmware – for development
doodle-labs-firmware-*-smartradio -squashfs-sysupgrade.bin: Normal firmware – for customer
3.2	Some directory of interests
lede/package/doodlelabs : Contains DoodleLabs major codes/customization
lede/build_dir/target-mips_24kc_musl/linux-ar71xx_generic/backports-4.19.161-1/drivers/net/wireless/ath/ath9k: Mac802.11 ath9k driver for DoodleLab device (Note that this is under build_dir, not part of the lede git repo)
3.3	Other make options in the build environment
$ make menuconfig  // Display menu to config the build
$ make prereq // check packages dependencies
Building single Packages
-	When developing or packaging software, it is convenient to be able to build only the package in question (e.g. with package jsonpath):
$ make package/utils/jsonpath/compile V=s
-	 Or if a rebuild: $ make package/ut/{clean,compile} V=s
Compile all OpenWrt packages
$ CONFIG_ALL=y make -i
Skipping failed packages
-	If you are building everything (not just the packages to make a flashable image), you will probably want to keep building all packages even if some have compile errors and won't be built.
$ make -i <make options>
Clean
-	$ make clean // deletes contents of the directories /bin and /build_dir. make clean does not remove the toolchain, and it also avoids cleaning architectures/targets other than the one you have selected in your .config. It is a good practice to do make clean before a build to ensure that no outdated artefacts have been left from the previous builds. That may not be necessary always, but as a general rule it helps to ensure quality builds.
-	$ make dirclean // deletes contents of the directories /bin and /build_dir and additionally /staging_dir and /toolchain (=the cross-compile tools), /tmp (e.g data about packages) and /logs. 'Dirclean' is your basic “Full clean” operation.
-	$ make distclean // nukes everything you have compiled or configured and also deletes all downloaded feeds contents and package sources. CAUTION: In addition to all else, this will erase your build configuration (<buildroot_dir>/.config). Use only if you need a “factory reset” of the build system!
3.4	Advanced build option
Working with patches: https://openwrt.org/docs/guide-developer/build-system/use-patches-with-buildsystem
IV.	Coding style and working with Git

git log --all --grep='string'

ubus call system signal '{ "pid": 123, "signum": 9 }'
ubus call central-config config '{"dest":"all","delay":0,"apply":true,"config":{"ip":"'${ip}'"}}' &
ubus call central-config mass-upgrade '{"dest":"all","mass-upgrade":{"ip":"'${ip}'","port":"'${port}'"}}' &
ubus -v list central-config


dmesg -n

get ip address from interface
------------------------------

ip="$(ifconfig | grep -A 1 'br-wan' | tail -1 | cut -d ':' -f 2 | cut -d ' ' -f 1)"


dl-central-config: initial commit
------------------------------------
commit 42a7ba16e0809fa782e42d314cec54e93e204614
Author: Linus Lüssing <ll@simonwunderlich.de>
Date:   Tue Nov 9 21:16:52 2021 +0100

scp -r hostapd-wpad-mesh-openssl/  doodle@10.0.51.167:~/

command to create softlink
-------------------------------
ln -s RM-generic-2H RM-4123-2KM-XW



command to check fes_radio or non_fes
----------------------------------------
Go to fes model file, check for fes_on_dev. 
fes_on_dev=51, wlan1 is fes radio, 
fes_on_dev=61, wlan0 is fes radio


We have a script to check that too, it is on /usr/share/simpleconfig/get_phy_fes.sh or get_fes_phy.
You need to run sh get_fes_phy.sh

"which" cpmmand
which ath9k_watchdog
/usr/sbin/ath9k_watchdog

echo "hello" | socat - udp-datagram:10.223.255.255:22222,sp=22222,broadcast


printf("Station %s (on %s)", mac_addr, dev);
dev->ifindex
nla_put_u32(msg, NL80211_ATTR_IFINDEX, dev->ifindex) 
nla_put_u32(msg, NL80211_ATTR_IFINDEX, wdev->netdev->ifindex))


c-band-october commit 
================================
C-band-2022-10-commit
hostapd_setup_bss

git push --set-upstream origin C-band-2022-10-commit
git checkout -b 2022_08_31_tx99_11g_script
git push --delete origin 25_08_2022_socat_rate


revert and push into remore branch
-------------------------------------
git status
git pull
git log
git reset 1fd03985eef5694416b005764ba8701ff7067352
git log
git push -f
git log
git pull
ls

 main branch
 -------------------
 git checkout remotes/origin/doodlelabs/openwrt-v19.07
 git push origin --delete test

while (sleep 2) do
cp /tmp/statusn.json /tmp/status.json
done

while :; do echo "This is an infinite loop"; done

/etc/init.d/ath9k_watchdog stop
iw phy phy0 interface add mon0 type monitor flags active
ip link set dev mon0 up
iw dev phy0 set channel 7 NOHT
echo 10 > /sys/kernel/debug/ieee80211/phy1/ath9k/chanbw
iw dev mon0 set bitrates ht-mcs-2.4 1


For ath9k debugging, you can use the debug flag like this:
---------------------------------------------------------------
echo 0xffff > /sys/kernel/debug/ieee80211/phy0/ath9k/debug

You can find out more here:


http://linuxwireless.sipsolutions.net/en/users/Drivers/ath9k/debug/__v13.htmlhttps://wireless.wiki.kernel.org/en/users/drivers/ath9k/debug

en/users/Drivers/ath9k/debug - Linux Wireless

print last messgaes in console
-------------------------
tail /var/log/messages

debug 
-------
echo "reseting wifi" > /dev/kmsg

git push --set-upstream origin 2022_08_25_ath9k_watchdog_reset_wlan0_fix

helix
----------
echo "16" > /sys/class/gpio/export
        [ -d "/sys/class/gpio/gpio16" ] || sleep 1
        echo "out" > /sys/class/gpio/gpio4/direction    
        echo "1" > /sys/class/gpio/gpio4/value
		
We can use the following GPIO to control the LED:
2J: GPIO2
2L: GPIO1
2K/2KL: Using sr-ctrl-usb to control the unit's LED

II.	Smart Radio Products
2.1	General information
We provide mainly embedded, external and wearable smart radio products.
The products are differentiated by their model name. Take the model RM-2250-2J-XE as an example: RM means Radio Model. This is the product for 2250Mhz frequency (2250), new PCB v3 (2J), extreme version (X), external usage(E). 

git vscode extension
-------------------------
https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens

command to check pic counter and set value
---------------------------------------------
sr-ctrl-usb 0 9 <-- to check the counter
sr-ctrl-usb 1 9 value <--- to set new value

min_shift=55
max_shift=55
step_shift=1
min_gainIndex=14
max_gainIndex=14
step_gainIndex=1
hide_shift=1
hide_gain=1
hide_integrated_radio_shift=1
hide_fes_disable=0
hide_fes_powerdown=1
driver_handles_fes_shift=1
min_integrated_radio_shift=55
max_integrated_radio_shift=55
defchan=1
defbw=5
chanbw_list="5000 10000"
defdistance=4000
def_cc="ZJ"
single_cc_sr="ZJ"
bandwidth=6
bandwidth_in=6
bandwidth_step=1
fes_on_devid=61

Debugging
-------------------
Logging to kernel log
echo “log message ” > /dev/kmsg
use dmesg to read all kernel message



add debugs in luci
-------------------------
luci.sys.exec("echo hi > /dev/kmsg")
console.log("GIRL")


local file = io.open("/dev/kmsg", "w")

-- Write variable values to /dev/kmsg
file:write("firmware: " .. firm .. "\n")


debug javascript code by developer tool in chrom by adding  

Logging to system log
------------------------
logger -t name_in_log "Log messages"
e.g logger -t sysutils "/usr/bin/sysutils created"
System log is stored in /var/log/messages



to check usage of cpi
---------------------------
top -n1


sysutils


ports = uci:get("network", bridge, "ports")
                if ports then
                        if not util.contains(ports, webway) then
                                table.insert(ports, webway)
                                uci:set("network", bridge, "ports", ports)
                        end
                else



lua file
============
m.redirect = luci.dispatcher.build_url("admin/network/wireless")


flashtime on firmware-2022-06-EUD-beta,
pancake -> on 2K real unit 400,402 with keep settings, 275 without keep settings
2J -> on 2J real unit 348,345 with keep settings, 300 without keep settings
helix -> on 2L real unit 375 with keep settings, 243,254,260 without keep settings


RM-2355-2K-XW: sec with keep settings
RM-2355-2K-XW:271 sec without keep settings

RM-2450-2L-X:396 sec with keep settings
RM-2450-2L-X:271 sec without keep settings

RM-2450-2J-P: 396 sec with keep settings
RM-2450-2J-P: 271 sec without keep settings

RM-2450-2K-P: 406 sec with keep settings
RM-2450-2K-P: 271 sec without keep settings

RM-2450-2KL-XW: 406 sec with keep setting
RM-2450-2KL-XW: 281 sec without keep settings



iw dev mon0 set freq 4820 HT20


 while (sleep 2) do
 cat reset | grep "User reset"
 done

RM-5500-2KM-XW
RM-4900-2KM-XW
uci -q set system.@system[0].submodel="RM-5200-2KM-XW"
uci commit system
fes_apply_defaults.sh
fes_update.sh radio0
fes_update.sh radio1
wifi




[  179.947529] ath: phy1: driver is in invalid state unable to use TX99
[  189.651214] ath: phy1: driver is in invalid state unable to use TX99




iw dev mon0 set channel 172 HT20



fops_chanbw.write_file_chan_bw   --------Setting channel bandwidth 
fops_chanbw.read_file_chan_bw	  -------Read file bandwidth



ptint phyid
-----------------
printk("%sath: %s: %pV",
                       level, wiphy_name(common->hw->wiphy), &vaf);
					   
					   
					   
					   
//#define CPTCFG_ATH_DEBUG 1
//#ifdef CPTCFG_ATH_DEBUG

#define ath_dbg(common, dbg_mask, fmt, ...)                             \
do {                                                                    \
                ath_printk(KERN_DEBUG, common, fmt, ##__VA_ARGS__);     \
} while (0)
#if 0
//do {                                                                  \
//      if ((common)->debug_mask & ATH_DBG_##dbg_mask)                  \
//              ath_printk(KERN_DEBUG, common, fmt, ##__VA_ARGS__);     \
} while (0)
#endif

#define ATH_DBG_WARN(foo, arg...) WARN(foo, arg)
#define ATH_DBG_WARN_ON_ONCE(foo) WARN_ON_ONCE(foo)

//#else

//static inline  __attribute__ ((format (printf, 3, 4)))
//void _ath_dbg(struct ath_common *common, enum ATH_DEBUG dbg_mask,
//           const char *fmt, ...)
//{
//}
//#define ath_dbg(common, dbg_mask, fmt, ...)                           \
        _ath_dbg(common, ATH_DBG_##dbg_mask, fmt, ##__VA_ARGS__)

//#define ATH_DBG_WARN(foo, arg...) do {} while (0)
//#define ATH_DBG_WARN_ON_ONCE(foo) ({                          \
        int __ret_warn_once = !!(foo);                          \
        unlikely(__ret_warn_once);                              \
})

//#endif /* CPTCFG_ATH_DEBUG */




./config.sh -t; date; make -j16; date

first time power meter usage instructions in ubuntu :

 In a terminal session
 sudo su
 pip install --upgrade libusb1==1.8.0
 echo 'ACTION=="add", SUBSYSTEM=="usb", ATTRS{idVendor}=="20ce", MODE="0666"' > 
/etc/udev/rules.d/70-MiniCircuits-PWR.rules
 udevadm control --reload
 exit
 
usage example :
python PM.py 4600





git show 6b4064f01de5f9a749f488f08f532372a0da95e4
git show 8311ec9d78e8e5d434154c37b9353b040502d170
git show 76f5f0e081ea77f839b072a0e8af81520e134122
git show a920c776920c836f532345c169b0875225ee3f48
git show a9654093d536d576be7c7f748c318b4d06bc6604
git show af4d8380b8b62b2ad8340297fffda1d9ac31f285
git show be733ce0d55aacad08ad4da616ace8614941d9e2
git show d2836660621367d604b9f170066b787e69515fde
git show d322138867e0db9602caf471cff90bfac0bdf344
git show 25360803d2f70c9469f89698203ed2861eedf813



impeortant :   include/uapi/linux/nl80211.h: nl80211_commands



set_channel_calling_flow:
------------------------------

net/wireless/nl80211.c : nl80211_set_wiphy()-> __nl80211_set_channel()



debug logs:
-------------
[  154.078258]
[  154.078258] SIVA: function: ar9003_hw_set_channel centers.synth_center=33563
[  154.866446]
[  154.866446] SIVA:calling ath9k_hw_reset from main function: Reset to 2412 MHz, HT40: 0 fastcc: 0
[  154.878409] SIVA:Function: ath9k_hw_reset calling:
[  154.878418]
[  154.878418] SIVA: function: ar9003_hw_set_channel centers.synth_center=33563
[  154.895052]
[  154.895052] SIVA:ath9k_config: ath_chanctx_set_channel
[  154.902043]
[  154.902043] SIVA:calling ath9k_hw_reset from main function: Reset to 2412 MHz, HT40: 0 fastcc: 0
[  154.913953] SIVA:Function: ath9k_hw_reset calling:
[  154.913962]
[  154.913962] SIVA: function: ar9003_hw_set_channel centers.synth_center=33563
[  155.050062]
[  155.050062] SIVA:setting channel: __nl80211_set_channel
[  155.057070]
[  155.057070] SIVA:nl80211.c:__nl80211_set_channel
[  155.063381]
[  155.063381] SIVA: nl80211_parse_chandef
[  155.068862]
[  155.068862] SIVA:nl80211_parse_chandef
[  155.074269]
[  155.074269] SIVA:ieee80211_get_channel
[  155.079678] SIVA: values: chandef->chan=0 chandef->width=0 chandef->center_freq1=5600
[  155.079683]
[  155.079683] SIVA:Primary channel not allowed
[  155.093797] nl80211_parse_chandef failed
[  155.093803]
[  155.093803] SIVA:nl80211_can_set_dev_channel:setting channel is failed
[  339.899555] SIVA: function: ar9003_hw_set_channel centers.synth_center=33575
[  339.918905]
[  339.918905] SIVA:calling ath9k_hw_reset from main function: Reset to 4600 MHz, HT40: 0 fastcc: 0
[  339.930907] SIVA:Function: ath9k_hw_reset calling:
[  339.930917]
[  339.930917] SIVA: function: ar9003_hw_set_channel centers.synth_center=33575
[  339.949449]
[  339.949449] SIVA:ath9k_config: ath_chanctx_set_channel
[  339.956719]
[  339.956719] SIVA:calling ath9k_hw_reset from main function: Reset to 4600 MHz, HT40: 0 fastcc: 0
[  339.968716] SIVA:Function: ath9k_hw_reset calling:
[  339.968725]
[  339.968725] SIVA: function: ar9003_hw_set_channel centers.synth_center=33575
[  340.339232]
[  340.339232] SIVA:setting channel: __nl80211_set_channel
[  340.346332]
[  340.346332] SIVA:nl80211.c:__nl80211_set_channel
[  340.352639]
[  340.352639] SIVA: nl80211_parse_chandef
[  340.358181]
[  340.358181] SIVA:nl80211_parse_chandef
[  340.363628]
[  340.363628] SIVA:ieee80211_get_channel
[  340.369037] SIVA: values: chandef->chan=-2105499000 chandef->width=0 chandef->center_freq1=4600
[  340.369045]
[  340.369045] SIVA:ieee80211_get_channel
[  340.383488]
[  340.383488] SIVA: success
[  340.383494]
[  340.383494] cfg80211_set_monitor_channel
[  340.554102] SIVA:Setting channel bandwidth 10000 kHz
[  340.559390]
[  340.559390] SIVA:ath9k_config: ath_chanctx_set_channel
[  340.566708]
[  340.566708] SIVA:calling ath9k_hw_reset from main function: Reset to 4600 MHz, HT40: 0 fastcc: 0
[  340.578719] SIVA:Function: ath9k_hw_reset calling:


get phy info
------------

SIVA:caling: get_phy_special_ch_assign phy_id=1

Apply patch to iw
---------------------
package/network/utils/iw/patches/9508-Add-support-for-C-band-frequency-shift-4-5Ghz.patch



if ((strncmp(dev_name, "wlan", 4)) && (strncmp(dev_name, "mon", 3)))
                goto gpif_warn_exit;

        dev_name[0] = '0';
        dev_name[1] = '0';
        dev_name[2] = '0';
        dev_name[3] = '0';

in driver settting tx99 power by
-----------------------
static void ar9003_hw_tx99_set_txpower(struct ath_hw *ah, u8 txpower) -> ar9003_hw_tx_power_regwrite()


/* Set tx power registers to array of values passed in */
int ar9003_hw_tx_power_regwrite(struct ath_hw *ah, u8 * pPwrArray)



all tx_99 eeprom functions: ath9k/ar9003_eeprom.c
--------------------------------
const struct eeprom_ops eep_ar9300_ops = {
        .check_eeprom = ath9k_hw_ar9300_check_eeprom,
        .get_eeprom = ath9k_hw_ar9300_get_eeprom,
        .fill_eeprom = ath9k_hw_ar9300_fill_eeprom,
        .dump_eeprom = ath9k_hw_ar9003_dump_eeprom,
        .get_eeprom_ver = ath9k_hw_ar9300_get_eeprom_ver,
        .get_eeprom_rev = ath9k_hw_ar9300_get_eeprom_rev,
        .set_board_values = ath9k_hw_ar9300_set_board_values,
        .set_addac = ath9k_hw_ar9300_set_addac,
        .set_txpower = ath9k_hw_ar9300_set_txpower,
        .get_spur_channel = ath9k_hw_ar9300_get_spur_channel,
        .get_eepmisc = ar9003_get_eepmisc
};

create debug_fs files here: ath9k_tx99_init_debug()
ath9k/tx99.c : ath9k_tx99_init_debug () -> write_file_tx99_power   -> tx99_set_txpower    // write tx_99 power in from debug file
ath9k/tx99.c : ath9k_tx99_init_debug () -> file_operations fops_tx99 -> write_file_tx99   -> ath9k_hw_tx99_set_txpower -> tx99_set_txpower -> ar9003_hw_tx_power_regwrite    // start tx99 from debug file
sending the power to tx_99 driver : ath9k_hw_tx99_start()
write into the ath9k registers : ar9002_hw_tx99_start()


mostly used files in drivers/net/wireless/ath/ath9k
------------------------------------------------------
hw.c                                          // Support for Atheros 802.11n wireless LAN cards
channel.c
common.c
common-init.c
ar9003_eeprom.c
xmit.c
ar9002_phy.c
tx99.c
ar9003_phy.c

ath9k debug logs wwhile "./start.sh" form tx99 FW
--------------------------------------------
SIVA:TPC enabled
SIVA:ath9k_hw_ar9300_set_txpower
Srite target power array to registers chan->channel=2412
SIVA:for frequency=2412, calibration correction = 11 9 0 frequency=2412
SIVA:TPC initializations
SIVA:TPC enabled
Srite target power array to registers chan->channel=4600
SIVA:for frequency=4600, calibration correction = -28 -32 0 frequency=4600
SIVA:TPC initializations
SIVA:TPC enabled
SIVA:ath9k_hw_ar9300_set_txpower
Srite target power array to registers chan->channel=4600
SIVA:for frequency=4600, calibration correction = -28 -32 0 frequency=4600
SIVA:TPC initializations
SIVA:TPC enabled
SIVA:write_file_tx99_power
SIVA:write_file_tx99_power tx_power=14
SIVA:function ar9003_hw_tx99_set_txpower txpower=14
SS:/scripts_lima_phy1# ./start.sh
SIVA:function:ath9k_tx99_init
SIVA:ath9k_hw_ar9300_set_txpower
Srite target power array to registers chan->channel=4600
SIVA:for frequency=4600, calibration correction = -28 -32 0 frequency=4600
SIVA:TPC initializations
SIVA:TPC enabled
SIVA:ath9k_tx99_init: calling ath9k_hw_tx99_set_txpower sc->tx99_power)=14
SIVA:function ar9003_hw_tx99_set_txpower txpower=14
SIVA:ath9k_tx99_send
Sr9003_hw_tx99_start
SIVA:TXDP[3] = 32e0000 (a32e0000)



hw.c -> ar9003_eeprom.c








Kernel crash
---------------------


[ 1117.233857] [<832c1d6c>] ath_start_rfkill_poll+0x98/0x424 [ath9k]
[ 1117.240318] [<82e8a590>] wiphy_regulatory_register+0x74/0x8c [cfg80211]
[ 1117.247179] [<82e8093c>] wiphy_register+0x664/0x9d0 [cfg80211]
[ 1117.253337] [<80c01190>] ieee80211_register_hw+0x7d4/0xb38 [mac80211]
[ 1117.260189] [<832c2fac>] ath9k_init_device+0xb38/0xc20 [ath9k]
[ 1117.266401] [<832d0eb8>] ath_chanctx_set_channel+0xa94/0xb88 [ath9k]
[ 1117.273074] [<8023e3a4>] pci_assign_irq+0xb4/0xd0
[ 1117.277935] [<80237408>] pci_device_probe+0x98/0x140
[ 1117.283075] [<8026ca30>] really_probe+0x138/0x2a8
[ 1117.287934] [<8026cc44>] __driver_attach+0xa4/0xdc
[ 1117.292880] [<8026ac64>] bus_for_each_dev+0x5c/0xbc
[ 1117.297915] [<8026bf9c>] bus_add_driver+0xf4/0x214
[ 1117.302863] [<8026d4c0>] driver_register+0xac/0xfc
[ 1117.307933] [<832e8034>] init_module+0x34/0x64 [ath9k]
[ 1117.313334] [<80060a50>] do_one_initcall+0xd0/0x1a0
[ 1117.318388] [<800d6958>] do_init_module+0x74/0x1ec
[ 1117.323336] [<800d5b4c>] load_module+0x1f48/0x2338
[ 1117.328281] [<800d606c>] SyS_init_module+0x130/0x18c
[ 1117.333415] [<800719cc>] syscall_common+0x34/0x58
[ 1117.338271] Code: 02002025  8c420000  8e031188 <8c420010> 00021040  0ccb0efc  a46203a8  8e021188  02202025
[ 1117.348352]
[ 1117.350557] ---[ end trace 378a3fba6d03cde9 ]---
[ 1117.362172] Kernel panic - not syncing: Fatal exception
[ 1117.372795] Rebooting in 3 seconds..



#!/bin/ash
if [ "$(sr_personality --helix)" == "true" ]; then
        if [ "$(sr_personality --single-antenna)" == "true" ]; then
                dl-prism-ctrl 1 7 3
        else
                dl-prism-ctrl 1 7 1
        fi
fi



#!/bin/ash
if [ "$(sr_personality --helix)" == "true" ]; then

        if [ "$(sr_personality --single-antenna)" == "true" ]; then
                dl-prism-ctrl 1 7 2
        else
                dl-prism-ctrl 1 7 0
        fi
fi



root@smartradio-:~# echo "1" > /sys/class/gpio/gpio4/value
root@smartradio-:~# echo "0" > /sys/class/gpio/gpio4/value


 Add new opendroneid package
-----------------------------
git commit (20d203c3c79

1.config.in.common
2.package/opendroneid/Makefile
3./etc/init.d/opendroneid
4.files/etc/uci-defaults/99_droneid






mosquitto:Added server and client packages by default

commit 5f68cf38d440aaeca09ec1074f4c1a7bd8626e48
Author: Mario Lopes <ml@simonwunderlich.de>
Date:   Wed Mar 20 18:20:36 2019 +0100

    mosquitto: Added server and client packages by default

    Signed-off-by: Mario Lopes <ml@simonwunderlich.de>

diff --git a/config.in.common b/config.in.common
index 8aab7143c0..9c4799224c 100644
--- a/config.in.common
+++ b/config.in.common
@@ -39,6 +39,9 @@ CONFIG_PACKAGE_hidapi=y
 CONFIG_PACKAGE_wpad-mesh=y
 CONFIG_PACKAGE_ser2net=y
 CONFIG_PACKAGE_nmap=y
+CONFIG_PACKAGE_mosquitto-client-ssl=y
+CONFIG_PACKAGE_mosquitto-ssl=y
+CONFIG_PACKAGE_lua-mosquitto=y
 CONFIG_ATH9K_CHANBWS="0, 26000, 13000, 10000, 7000, 5000, 3000"
 CONFIG_ATH9K_DYNACK=y
 # CONFIG_PACKAGE_wpad-mini is not set
diff --git a/config.sh b/config.sh
index 1311404016..5e150d842d 100755
--- a/config.sh
+++ b/config.sh
@@ -15,6 +15,9 @@ echo "### install packages into build environment"
 ./scripts/feeds install kmod-batman-adv
 ./scripts/feeds install ser2net
 ./scripts/feeds install nmap
+./scripts/feeds install mosquitto-client-ssl
+./scripts/feeds install mosquitto-ssl
+./scripts/feeds install lua-mosquitto

 echo "### preparing config"
 
 
 
 way to debug unexpected reboots.
 -------------------------------------
 uci set system.@system[0].log_file='/opt/messages'
uci commit

after that reboot. If you only want to see kernel messages, run 
cat /opt/messages | grep kern
The system log should simply be appended to the same file after each reboot

setting default channel in driver
------------------------------------
12.778028] [<80137a24>] __kmalloc_track_caller+0x118/0x1bc
[   12.783805] [<8010f70c>] kmemdup+0x2c/0x60
[   12.788048] [<803578c0>] __devinet_sysctl_register+0x58/0x130
[   12.793978] [<80357a38>] devinet_sysctl_register+0xa0/0xf0
[   12.799640] [<80357b78>] inetdev_init+0xf0/0x198
[   12.804408] [<80357ca8>] inetdev_event+0x88/0x594
[   12.809265] [<8009f67c>] notifier_call_chain+0x4c/0xa0
[   12.814569] [<8009f7fc>] raw_notifier_call_chain+0x14/0x20
[   12.820241] [<802e094c>] register_netdevice+0x5a4/0x6a8
[   12.825770] [<83319b88>] ieee80211_if_add+0x594/0x698 [mac80211]
[   12.832054] [<83301334>] ieee80211_register_hw+0x978/0xb38 [mac80211]
[   12.838908] [<82c02fd0>] ath9k_init_device+0xb5c/0xc44 [ath9k]
[   12.845119] [<82c112a8>] ath_chanctx_set_channel+0xa94/0xb88 [ath9k]
[   12.851790] [<8023e3a4>] pci_assign_irq+0xb4/0xd0
[   12.856645] [<80237408>] pci_device_probe+0x98/0x140
[   12.861783] [<8026ca30>] really_probe+0x138/0x2a8
[   12.866645] [<8026cc44>] __driver_attach+0xa4/0xdc
[   12.871591] [<8026ac64>] bus_for_each_dev+0x5c/0xbc
[   12.876626] [<8026bf9c>] bus_add_driver+0xf4/0x214
[   12.881574] [<8026d4c0>] driver_register+0xac/0xfc
[   12.886627] [<833f0034>] init_module+0x34/0x64 [ath9k]
[   12.892032] [<80060a50>] do_one_initcall+0xd0/0x1a0
[   12.897088] [<800d6958>] do_init_module+0x74/0x1ec
[   12.902037] [<800d5b4c>] load_module+0x1f48/0x2338
[   12.906982] [<800d606c>] SyS_init_module+0x130/0x18c
[   12.912116] [<800719cc>] syscall_common+0x34/0x58





hostapd:

from netifd execute commmand in kernel/mac80211/files/lib/netifd/wireless/mac80211.sh




Mon Mar  8 23:02:58 2021 daemon.err wpa_supplicant[4279]: Using interface wlan1 with hwaddr 00:30:1a:4f:24:18 and ssid ""
Mon Mar  8 23:02:58 2021 daemon.notice wpa_supplicant[4279]: wlan1: interface state UNINITIALIZED->ENABLED
Mon Mar  8 23:02:58 2021 daemon.notice wpa_supplicant[4279]: wlan1: AP-ENABLED
Mon Mar  8 23:02:58 2021 daemon.notice wpa_supplicant[4279]: wlan1: joining mesh simpleconfig

Mon Mar  8 23:03:01 2021 kern.info kernel: [  131.912158] IPv6: ADDRCONF(NETDEV_CHANGE): wlan0: link becomes ready
Mon Mar  8 23:03:01 2021 kern.info kernel: [  131.919054] br-wan: port 3(wlan0) entered blocking state
Mon Mar  8 23:03:01 2021 kern.info kernel: [  131.924613] br-wan: port 3(wlan0) entered forwarding state
Mon Mar  8 23:03:01 2021 kern.info kernel: [  131.935259] batman_adv: bat0: Adding interface: wlan1
Mon Mar  8 23:03:01 2021 kern.info kernel: [  131.940675] batman_adv: bat0: Interface activated: wlan1
Mon Mar  8 23:03:01 2021 daemon.notice hostapd: wlan0: interface state UNINITIALIZED->ENABLED
Mon Mar  8 23:03:01 2021 daemon.notice hostapd: wlan0: AP-ENABLED
Mon Mar  8 23:03:01 2021 daemon.notice netifd: Interface 'mesh_dev' is now up
Mon Mar  8 23:03:01 2021 daemon.notice netifd: Network device 'wlan0' link is up
Mon Mar  8 23:03:01 2021 daemon.notice netifd: wan (2802): udhcpc: performing DHCP renew
root@smartradio-301a4f2d97:/#




                if (lr->initiator == NL80211_REGDOM_SET_BY_DRIVER &&
                    request_wiphy && request_wiphy == wiphy &&
                    request_wiphy->regulatory_flags & REGULATORY_STRICT_REG) {


umount /overlay; firstboot -y && reboot

uci -q set system.@system[0].submodel="RM-5700-2KM-XW"
uci commit system
 
/etc/init.d/wearable-ctrld restart



uci -q set system.@system[0].submodel="RM-5500-2KM-XW"
uci -q set system.@system[0].submodel="RM-5060-2KM-XW"
uci -q set system.@system[0].submodel="RM-915-2KM-XW"
uci commit system
/etc/init.d/wearable-ctrld stop
fes_apply_defaults.sh
fes_update.sh radio0
fes_update.sh radio1
wifi
/etc/init.d/wearable-ctrld restart

sub_model0="RM-4600-2KM-XW"
sub_model1="RM-4870-2KM-XW"
sub_model2="RM-4965-2KM-XW"
sub_model3="RM-5060-2KM-XW"
sub_model4="RM-5500-2KM-XW"
~

git diff --no-index  db.txt  db.txt_new > diff


ath_set_channel
ath9k_hsr_enable

command to relod the ath9k driver in shell script
---------------------------------------
rewrite_ath9k_modparm "${ath9k_modparm}"




steps to change ART partition to read/write
--------------------------------------------------

1.config.sh -k
2.enable -- make menuconfig -> Kernel modules -> Other modules -> kmod-art-read-write
  enable CONFIG_PACKAGE_blockdev same as above
3.copy mod-art-read-write_4.14.221+1.0-1_mips_24kc.ipk and blockdev_2.34-1_mips_24kc.ipk to target
4.opkg install --force-depends /tmp/kmod-art-read-write_4.14.221+1.0-1_mips_24kc.ipk
   insmod art-read-write ## will set the R/W opposite setting on ART
5.opkg install /tmp/blockdev_2.34-1_mips_24kc.ipk
  blockdev --setrw /dev/mtdblock2

cleanup
------------
rmmod art-read-write' #will unload the module so it can be loaded again
opkg remove blockdev' #will remove the package from the system
opkg remove kmod-art-read-write' #will remove the package from the system


ubus call central-config config '{"dest":"primary","delay":0,"apply":true,"config":{"ip":"'${ip}'","avg":'${noise}'}}' &
ubus call central-config mass-upgrade '{"dest":"primary","delay":0,"apply":true,"file":{"ip":"10.223.159.214"}}'



git config --list
git config --global user.name " Sivananda reddy Bogireddy "
git config --global user.email "Sivananda reddy Bogireddy <sivananda.bogireddy@doodlelabs.com>"

this is having all the commits


origin/C-band-2022-10-commit


uci set wireless.radio1.channel=32
uci commit
wifi
iw wlan1 info

monitor network traffic on individual interfaces or overall network usage.
----------------------------------------------------------------------------
bmon -p wlan0 -b


alfred command to send message all the nodes
---------------------------------------------

client:

alfred -i br-wan -b none&

echo "10.223.76.47" | alfred -s 64

 
while true ; do alfred -r 200 ; sleep 1; done  

Master:

alfred -i br-wan -m -b none&
alfred -f -i br-wan -m -b bat0

alfred -r 64


Degug ath9k:
------------------
list of ath9k operations
-------------------------------
struct ieee80211_ops ath9k_ops = {
        .tx                 = ath9k_tx,
        .start              = ath9k_start,
        .stop               = ath9k_stop,
        .add_interface      = ath9k_add_interface,
        .change_interface   = ath9k_change_interface,
        .remove_interface   = ath9k_remove_interface,
        .config             = ath9k_config,
        .configure_filter   = ath9k_configure_filter,
        .sta_state          = ath9k_sta_state,
        .sta_notify         = ath9k_sta_notify,
        .conf_tx            = ath9k_conf_tx,
        .bss_info_changed   = ath9k_bss_info_changed,
        .set_key            = ath9k_set_key,
        .get_tsf            = ath9k_get_tsf,
        .set_tsf            = ath9k_set_tsf,
        .reset_tsf          = ath9k_reset_tsf,
        .ampdu_action       = ath9k_ampdu_action,
        .get_survey         = ath9k_get_survey,
        .rfkill_poll        = ath9k_rfkill_poll_state,
        .set_coverage_class = ath9k_set_coverage_class,
        .flush              = ath9k_flush,
        .tx_frames_pending  = ath9k_tx_frames_pending,
        .tx_last_beacon     = ath9k_tx_last_beacon,
        .release_buffered_frames = ath9k_release_buffered_frames,
        .get_stats          = ath9k_get_stats,
        .set_antenna        = ath9k_set_antenna,
        .get_antenna        = ath9k_get_antenna,


ath9k_init_device() --> intialize ath9k driver (setting fes_on_devid,fes_freq_shift,fes_freq_bw,fes_freq_bw_in,fes_freq_bw_step,Bring up device(ath9k_init_softc()), Initialize regulatory,Setup TX DMA,Setup RX DMA,Register with mac80211)

ieee80211_register_hw->(create default channel(cfg80211_chandef_create()))

starting point of the driver:   ath9k_start():init_channel: driver will come up this init channel defaultly -> ath9k_hw_reset()

Drivers/net/wireless/ath/ath9k/ar9003_phy.c : ar9003_hw_set_channel() -> This api is setting actual frequency on chip 


ath_pci_probe->ath9k_config()->ath_set_channel()->ath_set_channel()->ath_fes_set_channel() -> set channel in fes


ath_reset ---> reset the chip


printk(KERN_ERR"SIVA:Kernel_log: %s updating ath9k_fes_on_devid %d, fes_on_devid %d", __func__,ath9k_fes_on_devid, sc->hw->wiphy->fes_on_devid);


setting channel frequenci in fes
-------------------------------------------
ath_fes_set_chan_call_user()



flow:
ath9k_init_debug


mac80211 debug/flow
----------------------
 * mac80211 is the Linux stack for 802.11 hardware that implements
 * only partial functionality in hard- or firmware. This document
 * defines the interface between mac80211 and low-level hardware
 * drivers.


include/net/mac80211.h it is having all callbacks from mac80211 to the driver
 
structure of mac80211 operations: it is having all callbacks from mac80211 to the driver :   Ex-add interface,del intarface,change interface, add station,del station,dump station, get chanel
net/mac80211/cfg.c:cfg80211_ops mac80211_config_ops()

/**
 * DOC: Frame format in mac80211 subsystem
 *
 * As a general rule, when frames are passed between mac80211 and the driver,
 * they start with the IEEE 802.11 header and include the same octets that are
 * sent over the air except for the FCS which should be calculated by the
 * hardware.
 *
 * There are, however, various exceptions to this rule for advanced features:
 *
 * The first exception is for hardware encryption and decryption offload
 * where the IV/ICV may or may not be generated in hardware.
 *
 * Secondly, when the hardware handles fragmentation, the frame handed to
 * the driver from mac80211 is the MSDU, not the MPDU.
 
 /**
 * enum nl80211_iftype - (virtual) interface types
 *
 * @NL80211_IFTYPE_UNSPECIFIED: unspecified type, driver decides
 * @NL80211_IFTYPE_ADHOC: independent BSS member
 * @NL80211_IFTYPE_STATION: managed BSS member
 * @NL80211_IFTYPE_AP: access point
 * @NL80211_IFTYPE_AP_VLAN: VLAN interface for access points; VLAN interfaces
 *	are a bit special in that they must always be tied to a pre-existing
 *	AP type interface.
 * @NL80211_IFTYPE_WDS: wireless distribution interface
 * @NL80211_IFTYPE_MONITOR: monitor interface receiving all frames
 * @NL80211_IFTYPE_MESH_POINT: mesh point
 * @NL80211_IFTYPE_P2P_CLIENT: P2P client
 * @NL80211_IFTYPE_P2P_GO: P2P group owner
 * @NL80211_IFTYPE_P2P_DEVICE: P2P device interface type, this is not a netdev
 *	and therefore can't be created in the normal ways, use the
 *	%NL80211_CMD_START_P2P_DEVICE and %NL80211_CMD_STOP_P2P_DEVICE
 *	commands to create and destroy one
 * @NL80211_IF_TYPE_OCB: Outside Context of a BSS
 *	This mode corresponds to the MIB variable dot11OCBActivated=true
 * @NL80211_IFTYPE_MAX: highest interface type number currently defined
 * @NUM_NL80211_IFTYPES: number of defined interface types
 *
 * These values are used with the %NL80211_ATTR_IFTYPE
 * to set the type of an interface.
 *
 */
 
 
 
 
 below nl command call 
	{
                .cmd = NL80211_CMD_SET_WIPHY,
                .doit = nl80211_set_wiphy,
                .policy = nl80211_policy,
                .flags = GENL_UNS_ADMIN_PERM,
                .internal_flags = NL80211_FLAG_NEED_RTNL,
        },
		
		
		
register device by		mac80211/cfg.c -> .set_wiphy_params = ieee80211_set_wiphy_params()
		



/**
 * ieee80211_restart_hw - restart hardware completely
 *
 * Call this function when the hardware was restarted for some reason
 * (hardware error, ...) and the driver is unable to restore its state
 * by itself. mac80211 assumes that at this point the driver/hardware
 * is completely uninitialised and stopped, it starts the process by
 * calling the ->start() operation. The driver will need to reset all
 * internal state that it has prior to calling this function.
 *
 * @hw: the hardware to restart

		
driver getting reload by ieee80211_restart_hw()->ieee80211_restart_work()->ieee80211_reconfig()->ieee80211_hw_config(local, hw_reconf_flags) -> drv_config() -> ath9k_config()  ->ath9k_reinit_softc()
																																												->ath9k_cmn_reinit_channels_rates()
																																												->chanbw_init()
																																												-> ath_chanctx_set_channel()




net/wireless/nl80211.c -> this file having all the NL commands/apis from user space

fastband switching iw command flow : net/wireless/nl80211.c -> nl80211_fes_param_update -> rdev_set_wiphy_params  -->cfg80211_notify_fes_wiphy()
																												  -->cfg80211_chandef_create()
																											      -->__ieee80211_fes_set_freq()
																												  
																												  
																												  
																												  
																												  
																												  
 MLME stands for MAC sublayer Management Entity

files explained in mac80211 subsustem
--------------------------------------------
The mac802.11 subsystem is the part of the Linux kernel that handles wireless communication using the IEEE 802.11 standard.
It consists of several files that work together to implement wireless networking capabilities. Here's an overview of some of the key files:

ieee80211_i.h: This file contains data structures and function prototypes for the mac802.11 subsystem.

ieee80211.h: This header file contains the main data structures used by the mac802.11 subsystem, such as the ieee80211_hw structure, which represents a wireless network interface card (NIC).

ieee80211_module.c: This file contains the initialization and cleanup functions for the mac802.11 kernel module. It also registers the mac802.11 subsystem with the Linux kernel.

ieee80211_ioctl.h: This file contains definitions for the ioctl commands used to configure wireless NICs.

ieee80211_tx.c: This file contains the functions used to transmit data over a wireless network. It includes functions for frame assembly, fragmentation, and transmission.

ieee80211_rx.c: This file contains the functions used to receive data over a wireless network. It includes functions for frame parsing, error checking, and decryption.

ieee80211_sta.c: This file contains the functions used to manage wireless stations (i.e., devices connected to an access point). It includes functions for authentication, association, and disassociation.

ieee80211_channel.c: This file contains functions for managing wireless channels. It includes functions for channel scanning, selection, and configuration.

ieee80211_crypto.c: This file contains functions for implementing wireless security protocols. It includes functions for encryption, decryption, and key management


mac802.11 subsystem

The mac802.11 subsystem in the Linux kernel provides support for wireless networking and is responsible for implementing the 802.11 wireless LAN standard.
Here is a brief overview of the function flow in the mac802.11 subsystem:

Device initialization: When a wireless device is detected by the Linux kernel, the mac802.11 subsystem initializes the device and registers it with the kernel.

Configuration and association: The mac802.11 subsystem allows users to configure wireless devices and associate them with wireless access points (APs) or other wireless devices in ad-hoc mode.

Scanning and probing: The mac802.11 subsystem supports wireless scanning and probing to detect available wireless networks and access points.

Authentication and encryption: The mac802.11 subsystem provides support for authentication and encryption protocols used in wireless networking, such as WPA and WPA2.

Data transmission and reception: Once a wireless device is associated with an access point or other wireless device, the mac802.11 subsystem handles the transmission and reception of data packets.

Power management: The mac802.11 subsystem provides support for power management features that allow wireless devices to conserve battery life when not in use.

Mesh networking: The mac802.11 subsystem also supports wireless mesh networking, allowing wireless devices to communicate with each other directly without the need for an access point.










Initialize nl80211 driver interface

wpa_priv.c: main.c->wpa_priv_interface_init->wpa_priv_receive->(iface->driver->init2()) ->wpa_driver_nl80211_init()->wpa_driver_nl80211_drv_init()->wpa_driver_nl80211_finish_drv_init()->wpa_driver_nl80211_capa()->wpa_driver_nl80211_get_info()->nl80211.c->NL80211_CMD_SET_WIPHY->nl80211_dump_wiphy->nl80211_send_wiphy()
                          nl80211_new_interface()->nl80211_send_iface-->rdev_get_channel()
																		nl80211_send_chandef()
																		rdev_get_tx_power()
	
Imp Note: wpa_supplicant_init will get initialise first then add interface from wpa 	

main.c --> wpa_supplicant_init
	   --> wpa_supplicant_add_iface	-> wpa_supplicant_init_iface() -> wpa_supplicant_driver_init ()wpa_priv_interface_init()->wpa_priv_receive->(iface->driver->init2()) ->wpa_driver_nl80211_init()->wpa_driver_nl80211_drv_init()->wpa_driver_nl80211_finish_drv_init()->wpa_driver_nl80211_capa()->wpa_driver_nl80211_get_info()->nl80211.c->NL80211_CMD_SET_WIPHY->nl80211_dump_wiphy->nl80211_send_wiphy()
                          nl80211_new_interface()->nl80211_send_iface-->rdev_get_channel()
																		nl80211_send_chandef()
																		rdev_get_tx_power()												
																		
																		
wpa_driver_bsd_event_receive->wpa_priv.c:supplicant_event->events.c->supplicant_event_global->supplicant_event() is calling the all the events from wpa	


wpa_supplicant_connect->wpa_supplicant_associate->


pdfcoffee.com_linux-wifi-developer-guide-1-pdf-free.pdf		--> 802.11 Development process								
																		
																		
wpa_driver_nl80211 operations:
																		
const struct wpa_driver_ops wpa_driver_nl80211_ops = {
        .name = "nl80211",
        .desc = "Linux nl80211/cfg80211",
        .get_bssid = wpa_driver_nl80211_get_bssid,
        .get_ssid = wpa_driver_nl80211_get_ssid,
        .set_key = driver_nl80211_set_key,
        .scan2 = driver_nl80211_scan2,
        .sched_scan = wpa_driver_nl80211_sched_scan,
        .stop_sched_scan = wpa_driver_nl80211_stop_sched_scan,
        .get_scan_results2 = wpa_driver_nl80211_get_scan_results,
        .abort_scan = wpa_driver_nl80211_abort_scan,
        .deauthenticate = driver_nl80211_deauthenticate,
        .authenticate = driver_nl80211_authenticate,
        .associate = wpa_driver_nl80211_associate,
        .global_init = nl80211_global_init,
        .global_deinit = nl80211_global_deinit,
        .init2 = wpa_driver_nl80211_init,
        .deinit = driver_nl80211_deinit,
        .get_capa = wpa_driver_nl80211_get_capa,
        .set_operstate = wpa_driver_nl80211_set_operstate,
        .set_supp_port = wpa_driver_nl80211_set_supp_port,
        .set_country = wpa_driver_nl80211_set_country,
        .get_country = wpa_driver_nl80211_get_country,
        .set_ap = wpa_driver_nl80211_set_ap,
        .set_acl = wpa_driver_nl80211_set_acl,
        .if_add = wpa_driver_nl80211_if_add,
        .if_remove = driver_nl80211_if_remove,
        .send_mlme = driver_nl80211_send_mlme,
        .get_hw_feature_data = nl80211_get_hw_feature_data,
        .sta_add = wpa_driver_nl80211_sta_add,
        .sta_remove = driver_nl80211_sta_remove,
        .hapd_send_eapol = wpa_driver_nl80211_hapd_send_eapol,
        .sta_set_flags = wpa_driver_nl80211_sta_set_flags,
        .sta_set_airtime_weight = driver_nl80211_sta_set_airtime_weight,
        .hapd_init = i802_init,
        .hapd_deinit = i802_deinit,
        .set_wds_sta = i802_set_wds_sta,
        .get_seqnum = i802_get_seqnum,
        .flush = i802_flush,
        .get_inact_sec = i802_get_inact_sec,
        .sta_clear_stats = i802_sta_clear_stats,
        .set_rts = i802_set_rts,
        .set_frag = i802_set_frag,
        .set_tx_queue_params = i802_set_tx_queue_params,
        .set_sta_vlan = driver_nl80211_set_sta_vlan,
        .sta_deauth = i802_sta_deauth,
        .sta_disassoc = i802_sta_disassoc,
        .read_sta_data = driver_nl80211_read_sta_data,
        .set_freq = i802_set_freq,
        .send_action = driver_nl80211_send_action,
        .send_action_cancel_wait = wpa_driver_nl80211_send_action_cancel_wait,
        .remain_on_channel = wpa_driver_nl80211_remain_on_channel,
        .cancel_remain_on_channel =
        wpa_driver_nl80211_cancel_remain_on_channel,
		 .probe_req_report = driver_nl80211_probe_req_report,
        .deinit_ap = wpa_driver_nl80211_deinit_ap,
        .deinit_p2p_cli = wpa_driver_nl80211_deinit_p2p_cli,
        .resume = wpa_driver_nl80211_resume,
        .signal_monitor = nl80211_signal_monitor,
        .signal_poll = nl80211_signal_poll,
        .channel_info = nl80211_channel_info,
        .send_frame = nl80211_send_frame,
        .set_param = nl80211_set_param,
        .get_radio_name = nl80211_get_radio_name,
        .add_pmkid = nl80211_add_pmkid,
        .remove_pmkid = nl80211_remove_pmkid,
        .flush_pmkid = nl80211_flush_pmkid,
        .set_rekey_info = nl80211_set_rekey_info,
        .poll_client = nl80211_poll_client,
        .set_p2p_powersave = nl80211_set_p2p_powersave,
        .start_dfs_cac = nl80211_start_radar_detection,
        .stop_ap = wpa_driver_nl80211_stop_ap,
#ifdef CONFIG_TDLS
        .send_tdls_mgmt = nl80211_send_tdls_mgmt,
        .tdls_oper = nl80211_tdls_oper,
        .tdls_enable_channel_switch = nl80211_tdls_enable_channel_switch,
        .tdls_disable_channel_switch = nl80211_tdls_disable_channel_switch,
#endif /* CONFIG_TDLS */
        .update_ft_ies = wpa_driver_nl80211_update_ft_ies,
        .update_dh_ie = nl80211_update_dh_ie,
        .get_mac_addr = wpa_driver_nl80211_get_macaddr,
        .get_survey = wpa_driver_nl80211_get_survey,
        .status = wpa_driver_nl80211_status,
        .switch_channel = nl80211_switch_channel,
#ifdef ANDROID_P2P
        .set_noa = wpa_driver_set_p2p_noa,
        .get_noa = wpa_driver_get_p2p_noa,
        .set_ap_wps_ie = wpa_driver_set_ap_wps_p2p_ie,
#endif /* ANDROID_P2P */
#ifdef ANDROID
#ifndef ANDROID_LIB_STUB
        .driver_cmd = wpa_driver_nl80211_driver_cmd,
#endif /* !ANDROID_LIB_STUB */
#endif /* ANDROID */
        .vendor_cmd = nl80211_vendor_cmd,
        .set_qos_map = nl80211_set_qos_map,
        .set_wowlan = nl80211_set_wowlan,
        .set_mac_addr = nl80211_set_mac_addr,
#ifdef CONFIG_MESH
        .init_mesh = wpa_driver_nl80211_init_mesh,
        .join_mesh = wpa_driver_nl80211_join_mesh,
        .leave_mesh = wpa_driver_nl80211_leave_mesh,
        .probe_mesh_link = nl80211_probe_mesh_link,
#endif /* CONFIG_MESH */
        .br_add_ip_neigh = wpa_driver_br_add_ip_neigh,
        .br_delete_ip_neigh = wpa_driver_br_delete_ip_neigh,
        .br_port_set_attr = wpa_driver_br_port_set_attr,
        .br_set_net_param = wpa_driver_br_set_net_param,
 .add_tx_ts = nl80211_add_ts,
        .del_tx_ts = nl80211_del_ts,
        .get_ifindex = nl80211_get_ifindex,
#ifdef CONFIG_DRIVER_NL80211_QCA
        .roaming = nl80211_roaming,
        .disable_fils = nl80211_disable_fils,
        .do_acs = wpa_driver_do_acs,
        .set_band = nl80211_set_band,
        .get_pref_freq_list = nl80211_get_pref_freq_list,
        .set_prob_oper_freq = nl80211_set_prob_oper_freq,
        .p2p_lo_start = nl80211_p2p_lo_start,
        .p2p_lo_stop = nl80211_p2p_lo_stop,
        .set_default_scan_ies = nl80211_set_default_scan_ies,
        .set_tdls_mode = nl80211_set_tdls_mode,
#ifdef CONFIG_MBO
        .get_bss_transition_status = nl80211_get_bss_transition_status,
        .ignore_assoc_disallow = nl80211_ignore_assoc_disallow,
#endif /* CONFIG_MBO */
        .set_bssid_blacklist = nl80211_set_bssid_blacklist,
#endif /* CONFIG_DRIVER_NL80211_QCA */
        .configure_data_frame_filters = nl80211_configure_data_frame_filters,
        .get_ext_capab = nl80211_get_ext_capab,
        .update_connect_params = nl80211_update_connection_params,
        .send_external_auth_status = nl80211_send_external_auth_status,
        .set_4addr_mode = nl80211_set_4addr_mode,
};
                                                  
M L M E
--------------------
MLME Stands for Media Access Control (MAC) Sublayer Management Entity. MLME is the 
management entity where the Physical layer (PHY) MAC state machines reside. Examples of 
states a MLME may assist in reaching:
 Authenticate
 Deauthenticate
 Associate
 Disassociate
 Reassociate
 Beacon
 Probe
 Timing Synchronization Function (TSF)

mac80211's MLME management implementation is currently handled 
by net/mac80211/ieee80211_sta.c. This handles only the STA MLME




The Station Management state machine is a sub-state machine in the MAC (Media Access Control) layer of the IEEE 802.11 standard. 
It is responsible for managing the operation of a wireless station, including scanning for available networks, association and disassociation from a network, and handling power management. 
The Station Management state machine can be in one of the following states:

IDLE: In this state, the station is not associated with any access point and is waiting for a trigger event, such as a user request to scan for available networks.

SCAN: In this state, the station is scanning for available networks. The station will listen for beacon frames from access points and then update its internal list of available networks.

JOIN: In this state, the station is attempting to join a network. The station will select an access point from the list of available networks and attempt to associate with it.

AUTHENTICATE: In this state, the station is authenticating itself with the selected access point. The station will send an authentication request to the access point and wait for a response.

ASSOCIATE: In this state, the station is negotiating the connection parameters with the access point. The station will send an association request to the access point, and the access point will respond with the negotiated parameters.

REASSOCIATE: In this state, the station is re-establishing its connection to an access point after a disruption. The station will send a reassociation request to the access point and wait for a response.

DISASSOCIATE: In this state, the station is terminating its connection with the access point. The station will send a disassociation request to the access point and wait for a response.

DEAUTHENTICATE: In this state, the station is terminating its authentication with the access point. The station will send a deauthentication request to the access point and wait for a response.

The Station Management state machine transitions between these states based on events such as user requests,
 receipt of frames from access points, or internal timeouts.
 For example, if the station receives a beacon frame from an access point while in the IDLE state, it will transition to the SCAN state.
 Similarly, if the station successfully authenticates and associates with an access point, it will transition to the ASSOCIATE state. 
 The Station Management state machine plays a critical role in managing the operation of a wireless station and ensuring seamless connectivity to the wireless network.
 
 
 
 logread after driver comes up and before in mesh mode : wpa_supplicant/main.c: main()wpa_supplicant_init()->->wpa_supplicant_add_iface->wpa_supplicant_init_iface->wpa_supplicant_driver_init
 
 
 ---------------------------------------------------------
 Thu May  5 13:31:35 2022 daemon.notice wpa_supplicant[7303]: Successfully initialized wpa_supplicant
Thu May  5 13:31:35 2022 daemon.notice wpa_supplicant[7303]: Note: nl80211 driver interface is not designed to be used with ap_scan=2; this can result in connection failures
Thu May  5 13:31:36 2022 daemon.err wpa_supplicant[7335]: Using interface wlan0 with hwaddr 00:30:1a:4f:26:d9 and ssid ""
Thu May  5 13:31:36 2022 daemon.notice wpa_supplicant[7335]: wlan0: interface state UNINITIALIZED->ENABLED
Thu May  5 13:31:36 2022 daemon.notice wpa_supplicant[7335]: wlan0: AP-ENABLED
Thu May  5 13:31:36 2022 daemon.notice netifd: radio0 (6497): command failed: Link has been severed (-67)
Thu May  5 13:31:36 2022 user.notice mac80211: Failed command: iw dev wlan0 set mesh_param mesh_ttl 31
Thu May  5 13:31:36 2022 daemon.notice wpa_supplicant[7335]: wlan0: joining mesh simpleconfig
Thu May  5 13:31:36 2022 user.notice chan-switch: phy0: Switched to channel 50, 2250 MHz
Thu May  5 13:31:36 2022 daemon.notice wpa_supplicant[7335]: wlan0: CTRL-EVENT-CONNECTED - Connection to 00:00:00:00:00:00 completed [id=0 id_str=]
Thu May  5 13:31:36 2022 daemon.notice wpa_supplicant[7335]: wlan0: MESH-GROUP-STARTED ssid="simpleconfig" id=0
Thu May  5 13:31:36 2022 kern.info kernel: [  170.568959] IPv6: ADDRCONF(NETDEV_CHANGE): wlan0: link becomes ready
Thu May  5 13:31:36 2022 daemon.notice netifd: Network device 'wlan0' link is up
Thu May  5 13:31:36 2022 daemon.notice netifd: Interface 'mesh_dev' is enabled
Thu May  5 13:31:36 2022 daemon.notice netifd: Interface 'mesh_dev' has link connectivity
Thu May  5 13:31:36 2022 daemon.notice netifd: Interface 'mesh_dev' is setting up now
Thu May  5 13:31:36 2022 kern.info kernel: [  170.891576] batman_adv: bat0: Adding interface: wlan0
Thu May  5 13:31:36 2022 kern.info kernel: [  170.891606] batman_adv: bat0: Interface activated: wlan0
Thu May  5 13:31:37 2022 daemon.notice netifd: Interface 'mesh_dev' is now up


wpa_supplicant_associate()->wpa_supplicant_join_mesh()->wpa_supplicant_mesh_init()




/**
 * enum nl80211_iftype - (virtual) interface types
 *
 * @NL80211_IFTYPE_UNSPECIFIED: unspecified type, driver decides
 * @NL80211_IFTYPE_ADHOC: independent BSS member
 * @NL80211_IFTYPE_STATION: managed BSS member
 * @NL80211_IFTYPE_AP: access point
 * @NL80211_IFTYPE_AP_VLAN: VLAN interface for access points; VLAN interfaces
 *	are a bit special in that they must always be tied to a pre-existing
 *	AP type interface.
 * @NL80211_IFTYPE_WDS: wireless distribution interface
 * @NL80211_IFTYPE_MONITOR: monitor interface receiving all frames
 * @NL80211_IFTYPE_MESH_POINT: mesh point
 * @NL80211_IFTYPE_P2P_CLIENT: P2P client
 * @NL80211_IFTYPE_P2P_GO: P2P group owner
 * @NL80211_IFTYPE_P2P_DEVICE: P2P device interface type, this is not a netdev
 *	and therefore can't be created in the normal ways, use the
 *	%NL80211_CMD_START_P2P_DEVICE and %NL80211_CMD_STOP_P2P_DEVICE
 *	commands to create and destroy one
 * @NL80211_IF_TYPE_OCB: Outside Context of a BSS
 *	This mode corresponds to the MIB variable dot11OCBActivated=true
 * @NL80211_IFTYPE_MAX: highest interface type number currently defined
 * @NUM_NL80211_IFTYPES: number of defined interface types
 *
 * These values are used with the %NL80211_ATTR_IFTYPE
 * to set the type of an interface.
 *
 */
enum nl80211_iftype {
	NL80211_IFTYPE_UNSPECIFIED,
	NL80211_IFTYPE_ADHOC,
	NL80211_IFTYPE_STATION,
	NL80211_IFTYPE_AP,
	NL80211_IFTYPE_AP_VLAN,
	NL80211_IFTYPE_WDS,
	NL80211_IFTYPE_MONITOR,
	NL80211_IFTYPE_MESH_POINT,
	NL80211_IFTYPE_P2P_CLIENT,
	NL80211_IFTYPE_P2P_GO,
	NL80211_IFTYPE_P2P_DEVICE,
	NL80211_IFTYPE_OCB,

	/* keep last */
	NUM_NL80211_IFTYPES,
	NL80211_IFTYPE_MAX = NUM_NL80211_IFTYPES - 1

};


set tx_power
---------------------


ath9k_hw_apply_txpower

ah->eep_ops->set_txpower(ah, chan, ctl,
                ant_reduction, new_pwr, test);


ath9k_hw_ar9300_set_txpower


ar9003_hw_set_power_per_rate_table

iw command to support c_band channel changing
----------------------------------------------------

iw phy1 fes fes_set fes_freq_shift 400 fes_freq_bw 405 fes_freq_bw_in 405 fes_freq_bw_step 5  fes_chanbw_list "0 5000 10000"  fes_min_integrated_radio_shift 990 fes_gain 12 special_ch_assign 2 new_freq 4700



simple config cli commands
-------------------------------

/usr/share/simpleconfig/setup.sh mesh ap_no_fes    --> wlan1 is argument 1, wlan0 is argument 2, setup.sh is argument 0
$/usr/share/simpleconfig/setup.sh mesh none
$/usr/share/simpleconfig/setup.sh wds_ap ap_no_fes
$/usr/share/simpleconfig/setup.sh wds_ap none
$/usr/share/simpleconfig/setup.sh wds_client ap_no_fes
$/usr/share/simpleconfig/setup.sh wds_client none


-c is for channel
-b is for bandwidth
-d is for distance
-k is for key (fixed value: DoodleSmartRadio)


For only one interface,

$/usr/share/simpleconfig/setup.sh mesh

ADDITIONAL

For 1 radio models,

./usr/share/simpleconfig/setup.sh simpleconfig -k DoodleSmartRadio -c 5 -b 10 -d 4000 mesh none

For 2 radio models,

./usr/share/simpleconfig/setup.sh wireless-hotspot -k DoodleSmartRadio -c 5 -b 10 -d 4000 -a client_enabled -nnf DoodleLabsWiFi-0eff37 -knf DoodleSmartRadio -cnf 9 wds_ap ap_no_fes



arguments for radio0,

DoodleLabsWiFi-0eff37 -knf DoodleSmartRadio -cnf 9

arguments for radio1,

wireless-hotspot -k DoodleSmartRadio -c 5 -b 10 -d 4000



last argument for setup.sh is for setting mode of non-fes radio mode,

last but one argument for setup.sh is for setting mode of fes radio if exist.



For remaining parameters in simpleconfig page, we are not using setup.sh.

We need to use the uci menu for respective menu configuration.


 git config --global user.email "sivananda.bogireddy@doodlelabs.com"
 git config --global user.name "sivanandareddy bogireddy"



{"mac":"00:30:1A:4E:1F:B7","hostname":"smartradio-301a4e1fb6","firmware":"RM-915-2KM-XW","config":"RM-915-2KM-XW"}
