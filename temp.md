usage: glance image-create [--id <IMAGE_ID>] [--name <NAME>] [--store <STORE>]
                           [--disk-format <DISK_FORMAT>]
                           [--container-format <CONTAINER_FORMAT>]
                           [--owner <TENANT_ID>] [--size <SIZE>]
                           [--min-disk <DISK_GB>] [--min-ram <DISK_RAM>]
                           [--location <IMAGE_URL>] [--file <FILE>]
                           [--checksum <CHECKSUM>] [--copy-from <IMAGE_URL>]
                           [--is-public {True,False}]
                           [--is-protected {True,False}]
                           [--property <key=value>] [--human-readable]
                           [--progress]

Create a new image.

Optional arguments:
  --id <IMAGE_ID>       ID of image to reserve.
  --name <NAME>         Name of image.
  --store <STORE>       Store to upload image to.
  --disk-format <DISK_FORMAT>
                        Disk format of image. Acceptable formats: ami, ari,
                        aki, vhd, vmdk, raw, qcow2, vdi, and iso.
  --container-format <CONTAINER_FORMAT>
                        Container format of image. Acceptable formats: ami,
                        ari, aki, bare, and ovf.
  --owner <TENANT_ID>   Tenant who should own image.
  --size <SIZE>         Size of image data (in bytes). Only used with '--
                        location' and '--copy_from'.
  --min-disk <DISK_GB>  Minimum size of disk needed to boot image (in
                        gigabytes).
  --min-ram <DISK_RAM>  Minimum amount of ram needed to boot image (in
                        megabytes).
  --location <IMAGE_URL>
                        URL where the data for this image already resides. For
                        example, if the image data is stored in swift, you
                        could specify
                        'swift://account:key@example.com/container/obj'.
  --file <FILE>         Local file that contains disk image to be uploaded
                        during creation. Alternatively, images can be passed
                        to the client via stdin.
  --checksum <CHECKSUM>
                        Hash of image data used Glance can use for
                        verification. Provide a md5 checksum here.
  --copy-from <IMAGE_URL>
                        Similar to '--location' in usage, but this indicates
                        that the Glance server should immediately copy the
                        data and store it in its configured image store.
  --is-public {True,False}
                        Make image accessible to the public.
  --is-protected {True,False}
                        Prevent image from being deleted.
  --property <key=value>
                        Arbitrary property to associate with image. May be
                        used multiple times.
  --human-readable      Print image size in a human-friendly format.
  --progress            Show upload progress bar.
  
  
[root@localhost home]# glance --debug image-create --name winxp  --file /home/test.qcow2 --disk-format qcow2 --container-format bare
curl -i -X POST -H 'Content-Length: 197120' -H 'x-image-meta-container_format: bare' -H 'User-Agent: python-glanceclient' -H 'x-image-meta-size: 197120' -H 'x-image-meta-is_public: False' -H 'X-Auth-Token: ***' -H 'Content-Type: application/octet-stream' -H 'x-image-meta-disk_format: qcow2' -H 'x-image-meta-name: winxp' -d '<open file u'/home/test.qcow2', mode 'rb' at 0x33a14b0>' http://186.100.11.21:9292/v1/images

HTTP/1.1 201 Created
content-length: 454
etag: ed97c07da477a9d2d140289c3929a24f
location: http://186.100.11.21:9292/v1/images/7ef1c743-e985-4577-ab9d-3d43153790d6
date: Tue, 26 Aug 2014 05:23:44 GMT
content-type: application/json
x-openstack-request-id: req-8ebe8020-2cf5-4552-931b-9d0c6779caf2

{"image": {"status": "active", "deleted": false, "container_format": "bare", "min_ram": 0, "updated_at": "2014-08-26T05:23:44", "owner": "f6b6615ea7f5435aac6d6afa2612f254", "min_disk": 0, "is_public": false, "deleted_at": null, "id": "7ef1c743-e985-4577-ab9d-3d43153790d6", "size": 197120, "name": "winxp", "checksum": "ed97c07da477a9d2d140289c3929a24f", "created_at": "2014-08-26T05:23:44", "disk_format": "qcow2", "properties": {}, "protected": false}}

+------------------+--------------------------------------+
| Property         | Value                                |
+------------------+--------------------------------------+
| checksum         | ed97c07da477a9d2d140289c3929a24f     |
| container_format | bare                                 |
| created_at       | 2014-08-26T05:23:44                  |
| deleted          | False                                |
| deleted_at       | None                                 |
| disk_format      | qcow2                                |
| id               | 7ef1c743-e985-4577-ab9d-3d43153790d6 |
| is_public        | False                                |
| min_disk         | 0                                    |
| min_ram          | 0                                    |
| name             | winxp                                |
| owner            | f6b6615ea7f5435aac6d6afa2612f254     |
| protected        | False                                |
| size             | 197120                               |
| status           | active                               |
| updated_at       | 2014-08-26T05:23:44                  |
+------------------+--------------------------------------+