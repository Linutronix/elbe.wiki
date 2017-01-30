git commit cfd9083109ddc471912e5fb830e8a3eba6a4abbb adds systemd support for starting/stopping the elbe initvm.

To start elbe on every system boot run

----
sudo systemctl enable elbe
----

The initvm will be started with UID 0 / root.
The elbe initvm commands will only work for this user.
To change the user that starts the initvm create the following folder and file containing the username, in this example 'local' (as root).

----
su -
mkdir -p /etc/systemd/system/elbe.service.d
echo [Service] > /etc/systemd/system/elbe.service.d/user.conf
echo User=local >> /etc/systemd/system/elbe.service.d/user.conf
----