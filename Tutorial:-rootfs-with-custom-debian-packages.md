## File: tutorial.xml
    <ns0:RootFileSystem xmlns:ns0="https://www.linutronix.de/projects/Elbe" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" created="2009-05-20T08:50:56" revision="6" xsi:schemaLocation="https://www.linutronix.de/projects/Elbe dbsfed.xsd">
        <project>
            <name>tutorial</name>
            <version>1.0</version>
            <description>armhf tutorial image</description>
            <buildtype>armhf</buildtype>
            <mirror>
                <primary_host>httpredir.debian.org</primary_host>
                <primary_path>/debian</primary_path>
                <primary_proto>http</primary_proto>
            </mirror>
            <suite>jessie</suite>
        </project>
        <target>
            <hostname>tutorial</hostname>
            <domain>local</domain>
            <passwd>root</passwd>
            <console>ttyS0,115200</console>
            <images>
                <msdoshd>
                    <name>tutorial.img</name>
                    <size>256MiB</size>
                    <partition>
                        <size>remain</size>
                        <label>rfs</label>
                    </partition>
                </msdoshd>
            </images>
            <fstab>
                <bylabel>
                    <label>rfs</label>
                    <mountpoint>/</mountpoint>
                    <fs>
                        <type>ext4</type>
                        <tune2fs>-i 0</tune2fs>
                    </fs>
                </bylabel>
            </fstab>
            <norecommend />
            <pkg-list>
                <pkg>linux-image-tutorial-4.4.15</pkg>
                <pkg>initramfs-tools</pkg>
                <pkg>libmodbus2</pkg>
                <pkg>libmodbus2-dev</pkg>
            </pkg-list>
        </target>
    </ns0:RootFileSystem>

## Commands
    $ elbe pbuilder create  --xmlfile /tmp/tutorial.xml --writeproject /tmp/tutorial.prj
    $ PROJECT=`cat /tmp/tutorial.prj`
    $ elbe control list_projects
    $ cd /tmp/libmodbus-2.9.4
    $ elbe pbuilder build --project $PROJECT
    $ cd /tmp/linux-4.4.15
    $ elbe debianize
    $ patch -p1 < /tmp/elbe/contrib/linux/0001-debian-workaround-broken-installkernel-in-jessie.patch
    $ chmod u+x ./installkernel
    $ elbe pbuilder build --project $PROJECT
    $ elbe control --build-bin --build-sources build $PROJECT
    $ elbe control wait_busy $PROJECT
    $ elbe control build_sysroot $PROJECT
    $ elbe control get_files $PROJECT
    $ mkdir /tmp/output
    $ cd /tmp/output
    $ elbe control get_file $PROJECT tutorial.img.gz
    $ elbe control get_file $PROJECT licence.txt
    $ elbe control get_file $PROJECT licence.xml
    $ elbe control get_file $PROJECT validation.txt
    $ elbe control get_file $PROJECT elbe-report.txt
    $ elbe control get_file $PROJECT bin-cdrom.iso
    $ elbe control get_file $PROJECT src-cdrom.iso
    $ elbe control get_file $PROJECT sysroot.tar.xz