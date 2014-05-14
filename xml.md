<domain type='kvm' id='1'>
  <name>winxp</name>
  <uuid>fa18135e-80ac-34a9-f7dd-4c0d06c90461</uuid>
  <memory unit='KiB'>1048576</memory>
  <currentMemory unit='KiB'>1048576</currentMemory>
  <vcpu>2</vcpu>
  <os>
    <type arch='x86_64' machine='pc-0.15'>hvm</type>
    <boot dev='hd'/>
  </os>

  <features>
    <acpi/>
    <apic/>
    <pae/>
    <hap/>
  </features>

  <clock offset='localtime'/>

  <on_poweroff>destroy</on_poweroff>
  <on_reboot>restart</on_reboot>
  <on_crash>restart</on_crash>

  <devices>
    <emulator>/usr/bin/qemu-kvm</emulator>
    <disk type='file' device='disk'>
        <driver name='qemu' type='qcow2' cache='none'/>
        <source file='/home/vm/winxp/snapshot.qcow2'/>
        <target dev='vda' bus='virtio'/>
    </disk>

    <disk type='file' device='cdrom'>
        <source file='/home/ftp/images/drivercd.iso'/>
        <target dev='hdc' bus='ide'/>
        <readonly/>
    </disk>

    <disk type='file' device='floppy'>
        <source file='/home/ftp/images/driverfp.vfd'/>
        <target dev='fda'/>
    </disk>

    <interface type='bridge'>
        <source bridge='virbr0'/>
        <model type='virtio' />
        <driver name='vhost'/>
    </interface>

    <channel type='spicevmc'>
      <target type='virtio' name='com.redhat.spice.0'/>
    </channel>

    <channel type='pty'>
      <target type='virtio' name='arbitrary.virtio.serial.port.name'/>
    </channel>

    <input type='tablet' bus='usb'/>
    <graphics type='spice' listen='182.168.84.229' port='3001' autoport='no'>
        <channel name='main' mode='insecure'/>
        <image compression='auto_glz'/>
        <clipboard copypaste='yes'/>
        <channel name='record' mode='insecure'/>
        <channel name='playback' mode='insecure'/>
    </graphics>

    <video>
      <model type='qxl' vram='65536' heads='1'/>
    </video>

    <sound model='ac97'/>

    <memballoon model='virtio'/>
  </devices>
</domain>

<graphics type='vnc' autoport='yes' listen='0.0.0.0' passwd='1'/>
    <disk type='file' device='cdrom'>
        <source file='/home/iso/win2003.iso'/>
        <target dev='hdc' bus='ide'/>
        <readonly/>
    </disk>