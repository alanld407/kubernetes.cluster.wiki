https://www.techotopia.com/index.php/Adding_a_New_Disk_Drive_to_a_CentOS_System

mkdir /disk1

mount /dev/sdb1 /disk1

vi /etc/fstab
LABEL=/disk1         /disk1               ext3    defaults        1 2