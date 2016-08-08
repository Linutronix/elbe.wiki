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