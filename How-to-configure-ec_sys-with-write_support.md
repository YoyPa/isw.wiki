It need ec_sys module with option write_support=1, there are two scenario to set that:

    ec_sys is a builtin kernel module:
        add ec_sys.write_support=1 in /etc/default/grub (Arch AUR package can't do it for you).
        then update your grub with update-grub and reboot.
    ec_sys is not a builtin kernel module:
        copy both isw-ec_sys.conf files provided (/etc/mod[...]) with same path (Arch AUR package will do it for you).
        then reboot OR modprobe ec_sys write_support=1.
