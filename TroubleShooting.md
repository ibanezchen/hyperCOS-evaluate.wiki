## Fail to send interrupt to the qemu simulator

KB (Knowledge base)
http://unix.stackexchange.com/questions/167165/how-to-pass-ctrl-c-in-qemu

In your shell, before you run qemu, run "stty intr ^]" to change the interrupt key from ^c to ctrl-]
That way, ctrl-c will be passed through to qemu, but you can still interrupt qemu itself by pressing ctrl-]

Thanks to: https://github.com/benwei
