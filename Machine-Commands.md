Useful commands for operating and maintaining a linux system:

Creates a new user.
`sudo useradd -G seti_member -m  -s /bin/bash USERNAME `

Checks file size usage in current directory. This is most useful in `/home` to determine who downloaded hundreds of gigs of fits to their desktop without realizing.
`sudo du -d 1 -h | sort -rn`

mounts our annex hard drive to store large quantities of data.
`sudo mount /dev/sdb1 /mnt/annex`