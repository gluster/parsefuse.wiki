# Installing the requirements on Fedora 22

```
/home/fedora [fedora@chenk-f22-devstack02] [6:00]
> sudo dnf install golang ruby-devel
Last metadata expiration check performed 0:27:43 ago on Fri Aug  5 05:34:16 2016.
Dependencies resolved.
=======================================================================================================================================
 Package                           Arch                        Version                              Repository                    Size
=======================================================================================================================================
Installing:
 golang                            x86_64                      1.5.4-1.fc22                         updates                      1.1 M
 golang-bin                        x86_64                      1.5.4-1.fc22                         updates                       40 M
 golang-src                        noarch                      1.5.4-1.fc22                         updates                      3.6 M
 ruby-devel                        x86_64                      2.2.5-48.fc22                        updates                      139 k
Upgrading:
 ruby                              x86_64                      2.2.5-48.fc22                        updates                       75 k
 ruby-irb                          noarch                      2.2.5-48.fc22                        updates                       93 k
 ruby-libs                         x86_64                      2.2.5-48.fc22                        updates                      2.9 M
 rubygem-rdoc                      noarch                      4.2.0-48.fc22                        updates                      481 k

Transaction Summary
=======================================================================================================================================
Install  4 Packages
Upgrade  4 Packages

Total download size: 49 M
Is this ok [y/N]: y
Downloading Packages:
(1/8): golang-1.5.4-1.fc22.x86_64.rpm                                                                  1.6 MB/s | 1.1 MB     00:00    
(2/8): ruby-devel-2.2.5-48.fc22.x86_64.rpm                                                             1.7 MB/s | 139 kB     00:00    
(3/8): ruby-2.2.5-48.fc22.x86_64.rpm                                                                   630 kB/s |  75 kB     00:00    
(4/8): golang-src-1.5.4-1.fc22.noarch.rpm                                                              3.4 MB/s | 3.6 MB     00:01    
(5/8): ruby-libs-2.2.2-40.fc22_2.2.5-48.fc22.x86_64.drpm                                               4.3 MB/s | 611 kB     00:00    
(6/8): ruby-irb-2.2.5-48.fc22.noarch.rpm                                                               1.0 MB/s |  93 kB     00:00    
(7/8): rubygem-rdoc-4.2.0-40.fc22_4.2.0-48.fc22.noarch.drpm                                            785 kB/s |  72 kB     00:00    
(8/8): golang-bin-1.5.4-1.fc22.x86_64.rpm                                                              6.6 MB/s |  40 MB     00:06    
[DRPM] rubygem-rdoc-4.2.0-40.fc22_4.2.0-48.fc22.noarch.drpm: done                                                                     
[DRPM] ruby-libs-2.2.2-40.fc22_2.2.5-48.fc22.x86_64.drpm: done                                                                        
---------------------------------------------------------------------------------------------------------------------------------------
Total                                                                                                  4.3 MB/s |  46 MB     00:10     
Delta RPMs reduced 48.8 MB of updates to 46.1 MB (5.1% saved)
Running transaction check
Transaction check succeeded.
Running transaction test
Transaction test succeeded.
Running transaction
  Upgrading   : ruby-libs-2.2.5-48.fc22.x86_64                                                                                    1/12 
  Upgrading   : ruby-2.2.5-48.fc22.x86_64                                                                                         2/12 
  Upgrading   : ruby-irb-2.2.5-48.fc22.noarch                                                                                     3/12 
  Installing  : golang-src-1.5.4-1.fc22.noarch                                                                                    4/12 
  Installing  : golang-bin-1.5.4-1.fc22.x86_64                                                                                    5/12 
  Installing  : golang-1.5.4-1.fc22.x86_64                                                                                        6/12 
  Upgrading   : rubygem-rdoc-4.2.0-48.fc22.noarch                                                                                 7/12 
  Installing  : ruby-devel-2.2.5-48.fc22.x86_64                                                                                   8/12 
  Cleanup     : rubygem-rdoc-4.2.0-40.fc22.noarch                                                                                 9/12 
  Cleanup     : ruby-irb-2.2.2-40.fc22.noarch                                                                                    10/12 
  Cleanup     : ruby-2.2.2-40.fc22.x86_64                                                                                        11/12 
  Cleanup     : ruby-libs-2.2.2-40.fc22.x86_64                                                                                   12/12 
  Verifying   : golang-1.5.4-1.fc22.x86_64                                                                                        1/12 
  Verifying   : golang-src-1.5.4-1.fc22.noarch                                                                                    2/12 
  Verifying   : golang-bin-1.5.4-1.fc22.x86_64                                                                                    3/12 
  Verifying   : ruby-devel-2.2.5-48.fc22.x86_64                                                                                   4/12 
  Verifying   : ruby-2.2.5-48.fc22.x86_64                                                                                         5/12 
  Verifying   : ruby-libs-2.2.5-48.fc22.x86_64                                                                                    6/12 
  Verifying   : ruby-irb-2.2.5-48.fc22.noarch                                                                                     7/12 
  Verifying   : rubygem-rdoc-4.2.0-48.fc22.noarch                                                                                 8/12 
  Verifying   : rubygem-rdoc-4.2.0-40.fc22.noarch                                                                                 9/12 
  Verifying   : ruby-2.2.2-40.fc22.x86_64                                                                                        10/12 
  Verifying   : ruby-irb-2.2.2-40.fc22.noarch                                                                                    11/12 
  Verifying   : ruby-libs-2.2.2-40.fc22.x86_64                                                                                   12/12 

Installed:
  golang.x86_64 1.5.4-1.fc22    golang-bin.x86_64 1.5.4-1.fc22    golang-src.noarch 1.5.4-1.fc22    ruby-devel.x86_64 2.2.5-48.fc22   

Upgraded:
  ruby.x86_64 2.2.5-48.fc22    ruby-irb.noarch 2.2.5-48.fc22    ruby-libs.x86_64 2.2.5-48.fc22    rubygem-rdoc.noarch 4.2.0-48.fc22   

Complete!

/home/fedora [fedora@chenk-f22-devstack02] [6:03]
> gem install cast
Fetching: cast-0.3.0.gem (100%)
Building native extensions.  This could take a while...
Successfully installed cast-0.3.0
Parsing documentation for cast-0.3.0
Installing ri documentation for cast-0.3.0
Done installing documentation for cast after 4 seconds
1 gem installed

/home/fedora [fedora@chenk-f22-devstack02] [9:44]
> 
```

# The fuseparse session

```
[Oh My Zsh] Would you like to check for updates? [Y/n]: 
Updating Oh My Zsh
remote: Counting objects: 18, done.
remote: Total 18 (delta 12), reused 12 (delta 12), pack-reused 6
Unpacking objects: 100% (18/18), done.
From https://github.com/robbyrussell/oh-my-zsh
 * branch            master     -> FETCH_HEAD
   cc8285b..f553724  master     -> origin/master
 lib/git.zsh                              | 5 ++---
 plugins/git/git.plugin.zsh               | 2 +-
 plugins/web-search/web-search.plugin.zsh | 2 ++
 themes/agnoster.zsh-theme                | 1 +
 4 files changed, 6 insertions(+), 4 deletions(-)
First, rewinding head to replay your work on top of it...
Fast-forwarded HEAD to f5537241a4fe7f48a5f7f49fff52db9f0247a5cd.
         __                                     __   
  ____  / /_     ____ ___  __  __   ____  _____/ /_  
 / __ \/ __ \   / __ `__ \/ / / /  /_  / / ___/ __ \ 
/ /_/ / / / /  / / / / / / /_/ /    / /_(__  ) / / / 
\____/_/ /_/  /_/ /_/ /_/\__, /    /___/____/_/ /_/  
                        /____/                       
Hooray! Oh My Zsh has been updated and/or is at the current version.
To keep up on the latest news and updates, follow us on twitter: https://twitter.com/ohmyzsh
Get your Oh My Zsh swag at:  http://shop.planetargon.com/

/ [fedora@chenk-f22-devstack02] [5:42]
> sudo \gluster --version 
glusterfs 3.7.11 built on Apr 18 2016 13:18:20
Repository revision: git://git.gluster.com/glusterfs.git
Copyright (c) 2006-2011 Gluster Inc. <http://www.gluster.com>
GlusterFS comes with ABSOLUTELY NO WARRANTY.
You may redistribute copies of GlusterFS under the terms of the GNU General Public License.

/ [fedora@chenk-f22-devstack02] [5:42]
> sudo gluster vol inf gibby
 
Volume Name: gibby
Type: Distribute
Volume ID: 3d2fc0a7-a5b4-407c-b056-73668b386f9d
Status: Started
Number of Bricks: 2
Transport-type: tcp
Bricks:
Brick1: chenk-f22-devstack02:/var/lib/heketi/mounts/vg_954d6e6ea0ad67960381512160e2aa4e/brick_7d81c1e388d62a40986f266c84e0d985/brick
Brick2: chenk-f22-devstack02:/var/lib/heketi/mounts/vg_954d6e6ea0ad67960381512160e2aa4e/brick_150e7f6914490eddaa9b5e8131ab1d05/brick
Options Reconfigured:
dht.force-readdirp: on
performance.readdir-ahead: on

/ [fedora@chenk-f22-devstack02] [5:56]
> sudo mount -t glusterfs localhost:gibby /mnt/gibby                                                                                   

/ [fedora@chenk-f22-devstack02] [5:57]
> pgrep -f gibby | xargs ps
  PID TTY      STAT   TIME COMMAND
14363 ?        Ssl    0:00 /usr/sbin/glusterfs --volfile-server=localhost --volfile-id=gibby /mnt/gibby
22932 ?        Ssl    3:53 /usr/sbin/glusterfsd -s chenk-f22-devstack02 --volfile-id gibby.chenk-f22-devstack02.var-lib-heketi-mounts-v
22952 ?        Ssl    3:53 /usr/sbin/glusterfsd -s chenk-f22-devstack02 --volfile-id gibby.chenk-f22-devstack02.var-lib-heketi-mounts-v

/ [fedora@chenk-f22-devstack02] [5:57]
> sudo umount /mnt/gibby   

/ [fedora@chenk-f22-devstack02] [5:58]
> sudo /usr/sbin/glusterfs --volfile-server=localhost --volfile-id=gibby --fuse-dump=/tmp/gibby.fuse /mnt/gibby                        
/usr/sbin/glusterfs: unrecognized option '--fuse-dump=/tmp/gibby.fuse'
Try `glusterfs --help' or `glusterfs --usage' for more information.

/ [fedora@chenk-f22-devstack02] [5:58]
> glusterfs --help | grep fuse
                             fuse kernel module [default: 1]
      --background-qlen=N    Set fuse module's background queue length to N
      --congestion-threshold=N   Set fuse module's congestion threshold to N
      --direct-io-mode[=BOOL]   Use direct I/O mode in fuse kernel module
      --dump-fuse=PATH       Dump fuse traffic to PATH
      --entry-timeout=SECONDS   Set entry timeout to SECONDS in fuse kernel
                             fuse translator [default: 300]
      --negative-timeout=SECONDS   Set negative timeout to SECONDS in fuse
      --resolve-gids         Resolve all auxilary groups in fuse translator
      --use-readdirp[=BOOL]  Use readdirp mode in fuse kernel module [default:

/ [fedora@chenk-f22-devstack02] [5:59]
> sudo /usr/sbin/glusterfs --volfile-server=localhost --volfile-id=gibby --dump-fuse=/tmp/gibby.fuse /mnt/gibby                        

/ [fedora@chenk-f22-devstack02] [5:59]
> df -h /mnt/gibby 
Filesystem       Size  Used Avail Use% Mounted on
localhost:gibby  2.0G   66M  2.0G   4% /mnt/gibby

/ [fedora@chenk-f22-devstack02] [5:59]
> ls /mnt/gibby 
a

/ [fedora@chenk-f22-devstack02] [5:59]
> mkdir /mnt/gibby/dir
mkdir: cannot create directory ‘/mnt/gibby/dir’: Permission denied

/ [fedora@chenk-f22-devstack02] [5:59]
> sudo mkdir /mnt/gibby/dir                                                                                                            

/ [fedora@chenk-f22-devstack02] [5:59]
> ls -la /mnt/gibby 
total 16
drwxr-xr-x. 5 root root 4096 Aug  5 05:59 .
drwxr-xr-x. 3 root root 4096 Aug  4 07:15 ..
-rw-r--r--. 1 root root    0 Aug  4 07:17 a
drwxr-xr-x. 2 root root 4096 Aug  5 05:59 dir
drwxr-xr-x. 3 root root 4096 Jul 20 13:29 .trashcan

/ [fedora@chenk-f22-devstack02] [5:59]
> sudo sh -c 'echo hello > /mnt/gibby/a'

/ [fedora@chenk-f22-devstack02] [6:00]
> cat /mnt/gibby/a
hello

/ [fedora@chenk-f22-devstack02] [6:00]
> sudo umount /mnt/gibby                                                                                                               

/ [fedora@chenk-f22-devstack02] [6:00]
> ls -lh /tmp/gibby.fuse 
-rw-------. 1 root root 7.7K Aug  5 06:00 /tmp/gibby.fuse

/ [fedora@chenk-f22-devstack02] [6:00]
> git clone https://github.com/csabahenk/parsefuse
fatal: could not create work tree dir 'parsefuse': Permission denied

/ [fedora@chenk-f22-devstack02] [6:02]
> cd

/home/fedora [fedora@chenk-f22-devstack02] [6:03]
> git clone https://github.com/csabahenk/parsefuse
fatal: destination path 'parsefuse' already exists and is not an empty directory.

/home/fedora [fedora@chenk-f22-devstack02] [6:03]
> cd parsefuse
cd: not a directory: parsefuse

/home/fedora [fedora@chenk-f22-devstack02] [6:03]
> ls -lh
total 8.7M
drwxrwxr-x. 16 fedora fedora 4.0K Jul  2 09:50 devstack
drwxrwxr-x.  2 fedora fedora 4.0K Dec  3  2015 heketi
-rw-rw-r--.  1 fedora fedora 5.1M Dec  3  2015 heketi-1.0.2-release-1.0.0.linux.amd64.tar.gz
-rw-------.  1 fedora fedora 128K Jul 26 08:45 heketi.db
drwxrwxr-x.  2 fedora fedora 4.0K Jul  4 00:12 heketimisc
drwxrwxr-x. 11 fedora fedora 4.0K Jul  2 01:12 oh-my-zsh
-rwxr-xr-x.  1 fedora fedora 3.5M Aug  4 07:29 parsefuse

/home/fedora [fedora@chenk-f22-devstack02] [6:03]
> rm parsefuse 

/home/fedora [fedora@chenk-f22-devstack02] [6:03]
> git clone https://github.com/csabahenk/parsefuse
Cloning into 'parsefuse'...
remote: Counting objects: 165, done.
remote: Total 165 (delta 0), reused 0 (delta 0), pack-reused 165
Receiving objects: 100% (165/165), 32.98 KiB | 0 bytes/s, done.
Resolving deltas: 100% (60/60), done.
Checking connectivity... done.

/home/fedora [fedora@chenk-f22-devstack02] [6:03]
> cd parsefuse 

/home/fedora/parsefuse [git::master] [fedora@chenk-f22-devstack02] [6:03]
> curl -O https://github.com/gluster/glusterfs/raw/v3.7.11/contrib/fuse-include/fuse_kernel.h
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   160  100   160    0     0    370      0 --:--:-- --:--:-- --:--:--   371

/home/fedora/parsefuse [git::master] [fedora@chenk-f22-devstack02] [6:04]
> ./make.sh -p fuse_kernel.h 
c.y:593:in `parse': 1:0: parse error on LT (LT) (C::ParseError)
        from /home/fedora/parsefuse/parsefuse.rb:35:in `import_proto_data'
        from /home/fedora/parsefuse/parsefuse.rb:70:in `import_proto'
        from gauguin.rb:51:in `<main>'
go/src/parsefuse/parsefuse.go:18:2: 
go/src/parsefuse/protogen/protogen.go:1:1: expected 'package', found 'EOF'

/home/fedora/parsefuse [git::master] [fedora@chenk-f22-devstack02] [6:04]
> vim fuse_kernel.h 

/home/fedora/parsefuse [git::master] [fedora@chenk-f22-devstack02] [6:05]
> curl -LO https://github.com/gluster/glusterfs/raw/v3.7.11/contrib/fuse-include/fuse_kernel.h
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   160  100   160    0     0    408      0 --:--:-- --:--:-- --:--:--   408
100 15899  100 15899    0     0  24733      0 --:--:-- --:--:-- --:--:-- 24733

/home/fedora/parsefuse [git::master] [fedora@chenk-f22-devstack02] [6:05]
> head fuse_kernel.h 
/*
    This file defines the kernel interface of FUSE
    Copyright (C) 2001-2008  Miklos Szeredi <miklos@szeredi.hu>

    This program can be distributed under the terms of the GNU GPL.
    See the file COPYING.

    This -- and only this -- header file may also be distributed under
    the terms of the BSD Licence as follows:


/home/fedora/parsefuse [git::master] [fedora@chenk-f22-devstack02] [6:05]
> ./make.sh -p fuse_kernel.h                                                                                                           

/home/fedora/parsefuse [git::master] [fedora@chenk-f22-devstack02] [6:05]
> ls go/bin/parsefuse 
go/bin/parsefuse

/home/fedora/parsefuse [git::master] [fedora@chenk-f22-devstack02] [6:06]
> ls -lh /tmp/gibby.fuse 
-rw-------. 1 root root 7.7K Aug  5 06:00 /tmp/gibby.fuse

/home/fedora/parsefuse [git::master] [fedora@chenk-f22-devstack02] [6:06]
> sudo chown fedora /tmp/gibby.fuse 

/home/fedora/parsefuse [git::master] [fedora@chenk-f22-devstack02] [6:06]
> ./go/bin/parsefuse -h            
fusedump disector
FUSE version: 7.22

parsefuse [options] [<fusedump>]
options:
  -bytesex string
        endianness of data (default "native")
  -dumpformat float
        version of dump format (default 1)
  -format string
        output format (fmt, json or null) (default "fmt")
  -lim int
        truncate output data to this size (default 512)
  -o string
        output file (default "-")

/home/fedora/parsefuse [git::master] [fedora@chenk-f22-devstack02] [6:07]
> ./go/bin/parsefuse /tmp/gibby.fuse 
INIT {Len:56 Opcode:26 Unique:1 Nodeid:0 Uid:0 Gid:0 Pid:0 Padding:0} {Major:7 Minor:23 MaxReadahead:131072 Flags:260091} 
{Len:40 Error:0 Unique:1} {Major:7 Minor:22 MaxReadahead:131072 Flags:46179 MaxBackground:64 CongestionThreshold:48 MaxWrite:131072} 
GETATTR {Len:56 Opcode:3 Unique:2 Nodeid:1 Uid:1000 Gid:1000 Pid:12213 Padding:0} {GetattrFlags:0 Dummy:0 Fh:0} 
{Len:120 Error:0 Unique:2} {AttrValid:1 AttrValidNsec:0 Dummy:0 Attr:{Ino:1 Size:4096 Blocks:8 Atime:1469021374 Mtime:1470295079 Ctime:1470295079 Atimensec:716000000 Mtimensec:706000000 Ctimensec:706000000 Mode:16877 Nlink:4 Uid:0 Gid:0 Rdev:0 Blksize:131072 Padding:0}} 
OPENDIR {Len:48 Opcode:27 Unique:3 Nodeid:1 Uid:1000 Gid:1000 Pid:14736 Padding:0} {Flags:32768 Unused:0} 
{Len:32 Error:0 Unique:3} {Fh:140314971485260 OpenFlags:0 Padding:0} 
RELEASEDIR {Len:64 Opcode:29 Unique:4 Nodeid:1 Uid:0 Gid:0 Pid:0 Padding:0} {Fh:140314971485260 Flags:32768 ReleaseFlags:0 LockOwner:0} 
{Len:16 Error:0 Unique:4} 
STATFS {Len:40 Opcode:17 Unique:5 Nodeid:1 Uid:1000 Gid:1000 Pid:14736 Padding:0} 
{Len:96 Error:0 Unique:5} {St:{Blocks:16322 Bfree:15800 Bavail:15800 Files:1048064 Ffree:1048011 Bsize:131072 Namelen:255 Frsize:131072 Padding:0 Spare:0}} 
GETATTR {Len:56 Opcode:3 Unique:6 Nodeid:1 Uid:1000 Gid:1000 Pid:12213 Padding:0} {GetattrFlags:0 Dummy:0 Fh:0} 
{Len:120 Error:0 Unique:6} {AttrValid:1 AttrValidNsec:0 Dummy:0 Attr:{Ino:1 Size:4096 Blocks:8 Atime:1469021374 Mtime:1470295079 Ctime:1470295079 Atimensec:716000000 Mtimensec:706000000 Ctimensec:706000000 Mode:16877 Nlink:4 Uid:0 Gid:0 Rdev:0 Blksize:131072 Padding:0}} 
OPENDIR {Len:48 Opcode:27 Unique:7 Nodeid:1 Uid:1000 Gid:1000 Pid:14756 Padding:0} {Flags:100352 Unused:0} 
{Len:32 Error:0 Unique:7} {Fh:140314971485260 OpenFlags:0 Padding:0} 
READDIRPLUS {Len:80 Opcode:44 Unique:8 Nodeid:1 Uid:1000 Gid:1000 Pid:14756 Padding:0} {Fh:140314971485260 Offset:0 Size:4096 ReadFlags:0 LockOwner:0 Flags:100352 Padding:0} 
panic: runtime error: slice bounds out of range

goroutine 1 [running]:
main.parsedir(0xc82009c600, 0x30, 0xfa00, 0xc80000002c, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0)
        /home/fedora/parsefuse/go/src/parsefuse/parsefuse.go:285 +0x698
main.main()
        /home/fedora/parsefuse/go/src/parsefuse/parsefuse.go:471 +0x1602

/home/fedora/parsefuse [git::master] [fedora@chenk-f22-devstack02] [6:08]
> vim go/src/parsefuse/parsefuse.go 

[1]  + 17066 suspended  vim go/src/parsefuse/parsefuse.go

/home/fedora/parsefuse [git::master] [fedora@chenk-f22-devstack02] [6:12]
> ./make.sh -p fuse_kernel.h                                                                                           

/home/fedora/parsefuse [git::master] [fedora@chenk-f22-devstack02] [6:12]
> ./go/bin/parsefuse /tmp/gibby.fuse                                                                                   
INIT {Len:56 Opcode:26 Unique:1 Nodeid:0 Uid:0 Gid:0 Pid:0 Padding:0} {Major:7 Minor:23 MaxReadahead:131072 Flags:260091} 
{Len:40 Error:0 Unique:1} {Major:7 Minor:22 MaxReadahead:131072 Flags:46179 MaxBackground:64 CongestionThreshold:48 MaxWrite:131072} 
GETATTR {Len:56 Opcode:3 Unique:2 Nodeid:1 Uid:1000 Gid:1000 Pid:12213 Padding:0} {GetattrFlags:0 Dummy:0 Fh:0} 
{Len:120 Error:0 Unique:2} {AttrValid:1 AttrValidNsec:0 Dummy:0 Attr:{Ino:1 Size:4096 Blocks:8 Atime:1469021374 Mtime:1470295079 Ctime:1470295079 Atimensec:716000000 Mtimensec:706000000 Ctimensec:706000000 Mode:16877 Nlink:4 Uid:0 Gid:0 Rdev:0 Blksize:131072 Padding:0}} 
OPENDIR {Len:48 Opcode:27 Unique:3 Nodeid:1 Uid:1000 Gid:1000 Pid:14736 Padding:0} {Flags:32768 Unused:0} 
{Len:32 Error:0 Unique:3} {Fh:140314971485260 OpenFlags:0 Padding:0} 
RELEASEDIR {Len:64 Opcode:29 Unique:4 Nodeid:1 Uid:0 Gid:0 Pid:0 Padding:0} {Fh:140314971485260 Flags:32768 ReleaseFlags:0 LockOwner:0} 
{Len:16 Error:0 Unique:4} 
STATFS {Len:40 Opcode:17 Unique:5 Nodeid:1 Uid:1000 Gid:1000 Pid:14736 Padding:0} 
{Len:96 Error:0 Unique:5} {St:{Blocks:16322 Bfree:15800 Bavail:15800 Files:1048064 Ffree:1048011 Bsize:131072 Namelen:255 Frsize:131072 Padding:0 Spare:0}} 
GETATTR {Len:56 Opcode:3 Unique:6 Nodeid:1 Uid:1000 Gid:1000 Pid:12213 Padding:0} {GetattrFlags:0 Dummy:0 Fh:0} 
{Len:120 Error:0 Unique:6} {AttrValid:1 AttrValidNsec:0 Dummy:0 Attr:{Ino:1 Size:4096 Blocks:8 Atime:1469021374 Mtime:1470295079 Ctime:1470295079 Atimensec:716000000 Mtimensec:706000000 Ctimensec:706000000 Mode:16877 Nlink:4 Uid:0 Gid:0 Rdev:0 Blksize:131072 Padding:0}} 
OPENDIR {Len:48 Opcode:27 Unique:7 Nodeid:1 Uid:1000 Gid:1000 Pid:14756 Padding:0} {Flags:100352 Unused:0} 
{Len:32 Error:0 Unique:7} {Fh:140314971485260 OpenFlags:0 Padding:0} 
READDIRPLUS {Len:80 Opcode:44 Unique:8 Nodeid:1 Uid:1000 Gid:1000 Pid:14756 Padding:0} {Fh:140314971485260 Offset:0 Size:4096 ReadFlags:0 LockOwner:0 Flags:100352 Padding:0} 
{Len:664 Error:0 Unique:8} [[{Nodeid:0 Generation:0 EntryValid:0 AttrValid:0 EntryValidNsec:0 AttrValidNsec:0 Attr:{Ino:0 Size:0 Blocks:0 Atime:0 Mtime:0 Ctime:0 Atimensec:0 Mtimensec:0 Ctimensec:0 Mode:0 Nlink:0 Uid:0 Gid:0 Rdev:0 Blksize:0 Padding:0}} {Ino:5 Off:36 Namelen:9 Type:4 Name:[]} .trashcan] [{Nodeid:140314942894500 Generation:0 EntryValid:1 AttrValid:1 EntryValidNsec:0 AttrValidNsec:0 Attr:{Ino:10145535637583741375 Size:0 Blocks:0 Atime:1470295079 Mtime:1470295079 Ctime:1470295079 Atimensec:740000000 Mtimensec:740000000 Ctimensec:752000000 Mode:33188 Nlink:1 Uid:0 Gid:0 Rdev:0 Blksize:131072 Padding:0}} {Ino:10145535637583741375 Off:2048 Namelen:1 Type:8 Name:[]} a] [{Nodeid:0 Generation:0 EntryValid:0 AttrValid:0 EntryValidNsec:0 AttrValidNsec:0 Attr:{Ino:0 Size:0 Blocks:0 Atime:0 Mtime:0 Ctime:0 Atimensec:0 Mtimensec:0 Ctimensec:0 Mode:0 Nlink:0 Uid:0 Gid:0 Rdev:0 Blksize:0 Padding:0}} {Ino:1 Off:21 Namelen:1 Type:4 Name:[]} .] [{Nodeid:0 Generation:0 EntryValid:0 AttrValid:0 EntryValidNsec:0 AttrValidNsec:0 Attr:{Ino:0 Size:0 Blocks:0 Atime:0 Mtime:0 Ctime:0 Atimensec:0 Mtimensec:0 Ctimensec:0 Mode:0 Nlink:0 Uid:0 Gid:0 Rdev:0 Blksize:0 Padding:0}} {Ino:18446744073709551615 Off:25 Namelen:2 Type:4 Name:[]} ..]] 
GETATTR {Len:56 Opcode:3 Unique:9 Nodeid:1 Uid:1000 Gid:1000 Pid:14756 Padding:0} {GetattrFlags:0 Dummy:0 Fh:0} 
deid:0 Generation:0 EntryValid:0 AttrValid:0 EntryValidNsec:0 AttrValidNsec:0 Attr:{Ino:0 Size:0 Blocks:0 Atime:0
{Len:120 Error:0 Unique:9} {AttrValid:1 AttrValidNsec:0 Dummy:0 Attr:{Ino:1 Size:4096 Blocks:8 Atime:1469021374 Mtime:1470295079 Ctime:1470295079 Atimensec:716000000 Mtimensec:706000000 Ctimensec:706000000 Mode:16877 Nlink:4 Uid:0 Gid:0 Rdev:0 Blksize:131072 Padding:0}} 
GETXATTR {Len:68 Opcode:22 Unique:10 Nodeid:140314942894500 Uid:1000 Gid:1000 Pid:14756 Padding:0} {Size:20 Padding:0} security.capability 
{Len:16 Error:-61 Unique:10} "" 
READDIRPLUS {Len:80 Opcode:44 Unique:11 Nodeid:1 Uid:1000 Gid:1000 Pid:14756 Padding:0} {Fh:140314971485260 Offset:25 Size:4096 ReadFlags:0 LockOwner:0 Flags:100352 Padding:0} 
{Len:16 Error:0 Unique:11} 
RELEASEDIR {Len:64 Opcode:29 Unique:12 Nodeid:1 Uid:0 Gid:0 Pid:0 Padding:0} {Fh:140314971485260 Flags:100352 ReleaseFlags:0 LockOwner:0} 
{Len:16 Error:0 Unique:12} 
GETATTR {Len:56 Opcode:3 Unique:13 Nodeid:1 Uid:1000 Gid:1000 Pid:12213 Padding:0} {GetattrFlags:0 Dummy:0 Fh:0} 
{Len:120 Error:0 Unique:13} {AttrValid:1 AttrValidNsec:0 Dummy:0 Attr:{Ino:1 Size:4096 Blocks:8 Atime:1469021374 Mtime:1470295079 Ctime:1470295079 Atimensec:716000000 Mtimensec:706000000 Ctimensec:706000000 Mode:16877 Nlink:4 Uid:0 Gid:0 Rdev:0 Blksize:131072 Padding:0}} 
GETATTR {Len:56 Opcode:3 Unique:14 Nodeid:1 Uid:1000 Gid:1000 Pid:14786 Padding:0} {GetattrFlags:0 Dummy:0 Fh:0} 
{Len:120 Error:0 Unique:14} {AttrValid:1 AttrValidNsec:0 Dummy:0 Attr:{Ino:1 Size:4096 Blocks:8 Atime:1469021374 Mtime:1470295079 Ctime:1470295079 Atimensec:716000000 Mtimensec:706000000 Ctimensec:706000000 Mode:16877 Nlink:4 Uid:0 Gid:0 Rdev:0 Blksize:131072 Padding:0}} 
LOOKUP {Len:44 Opcode:1 Unique:15 Nodeid:1 Uid:1000 Gid:1000 Pid:14786 Padding:0} dir 
{Len:16 Error:-2 Unique:15} "" 
GETATTR {Len:56 Opcode:3 Unique:16 Nodeid:1 Uid:1000 Gid:1000 Pid:14786 Padding:0} {GetattrFlags:0 Dummy:0 Fh:0} 
{Len:120 Error:0 Unique:16} {AttrValid:1 AttrValidNsec:0 Dummy:0 Attr:{Ino:1 Size:4096 Blocks:8 Atime:1469021374 Mtime:1470295079 Ctime:1470295079 Atimensec:716000000 Mtimensec:706000000 Ctimensec:706000000 Mode:16877 Nlink:4 Uid:0 Gid:0 Rdev:0 Blksize:131072 Padding:0}} 
GETATTR {Len:56 Opcode:3 Unique:17 Nodeid:1 Uid:0 Gid:0 Pid:14804 Padding:0} {GetattrFlags:0 Dummy:0 Fh:0} 
{Len:120 Error:0 Unique:17} {AttrValid:1 AttrValidNsec:0 Dummy:0 Attr:{Ino:1 Size:4096 Blocks:8 Atime:1469021374 Mtime:1470295079 Ctime:1470295079 Atimensec:716000000 Mtimensec:706000000 Ctimensec:706000000 Mode:16877 Nlink:4 Uid:0 Gid:0 Rdev:0 Blksize:131072 Padding:0}} 
LOOKUP {Len:44 Opcode:1 Unique:18 Nodeid:1 Uid:0 Gid:0 Pid:14804 Padding:0} dir 
{Len:16 Error:-2 Unique:18} "" 
OKUP {Len:44 Opcode:1 Unique:18 Nodeid:1 Uid:0 Gid:0 Pid:14804 Padding:0} dir
305 {Len:16 Error:-2 Unique:18} ""
MKDIR {Len:52 Opcode:9 Unique:19 Nodeid:1 Uid:0 Gid:0 Pid:14804 Padding:0} {Mode:511 Umask:18} dir 
{Len:144 Error:0 Unique:19} {Nodeid:140314942894344 Generation:0 EntryValid:1 AttrValid:1 EntryValidNsec:0 AttrValidNsec:0 Attr:{Ino:10290636941736868330 Size:4096 Blocks:8 Atime:1470376777 Mtime:1470376777 Ctime:1470376777 Atimensec:351000000 Mtimensec:351000000 Ctimensec:415000000 Mode:16877 Nlink:2 Uid:0 Gid:0 Rdev:0 Blksize:131072 Padding:0}} 
GETATTR {Len:56 Opcode:3 Unique:20 Nodeid:1 Uid:1000 Gid:1000 Pid:12213 Padding:0} {GetattrFlags:0 Dummy:0 Fh:0} 
{Len:120 Error:0 Unique:20} {AttrValid:1 AttrValidNsec:0 Dummy:0 Attr:{Ino:1 Size:4096 Blocks:8 Atime:1469021374 Mtime:1470376777 Ctime:1470376777 Atimensec:716000000 Mtimensec:351000000 Ctimensec:351000000 Mode:16877 Nlink:5 Uid:0 Gid:0 Rdev:0 Blksize:131072 Padding:0}} 
GETXATTR {Len:72 Opcode:22 Unique:21 Nodeid:1 Uid:1000 Gid:1000 Pid:14827 Padding:0} {Size:0 Padding:0} system.posix_acl_access 
{Len:16 Error:-95 Unique:21} "" 
OPENDIR {Len:48 Opcode:27 Unique:22 Nodeid:1 Uid:1000 Gid:1000 Pid:14827 Padding:0} {Flags:100352 Unused:0} 
{Len:32 Error:0 Unique:22} {Fh:140314971485260 OpenFlags:0 Padding:0} 
READDIRPLUS {Len:80 Opcode:44 Unique:23 Nodeid:1 Uid:1000 Gid:1000 Pid:14827 Padding:0} {Fh:140314971485260 Offset:0 Size:4096 ReadFlags:0 LockOwner:0 Flags:100352 Padding:0} 
{Len:824 Error:0 Unique:23} [[{Nodeid:0 Generation:0 EntryValid:0 AttrValid:0 EntryValidNsec:0 AttrValidNsec:0 Attr:{Ino:0 Size:0 Blocks:0 Atime:0 Mtime:0 Ctime:0 Atimensec:0 Mtimensec:0 Ctimensec:0 Mode:0 Nlink:0 Uid:0 Gid:0 Rdev:0 Blksize:0 Padding:0}} {Ino:5 Off:36 Namelen:9 Type:4 Name:[]} .trashcan] [{Nodeid:140314942894500 Generation:0 EntryValid:1 AttrValid:1 EntryValidNsec:0 AttrValidNsec:0 Attr:{Ino:10145535637583741375 Size:0 Blocks:0 Atime:1470295079 Mtime:1470295079 Ctime:1470295079 Atimensec:740000000 Mtimensec:740000000 Ctimensec:752000000 Mode:33188 Nlink:1 Uid:0 Gid:0 Rdev:0 Blksize:131072 Padding:0}} {Ino:10145535637583741375 Off:40 Namelen:1 Type:8 Name:[]} a] [{Nodeid:0 Generation:0 EntryValid:0 AttrValid:0 EntryValidNsec:0 AttrValidNsec:0 Attr:{Ino:0 Size:0 Blocks:0 Atime:0 Mtime:0 Ctime:0 Atimensec:0 Mtimensec:0 Ctimensec:0 Mode:0 Nlink:0 Uid:0 Gid:0 Rdev:0 Blksize:0 Padding:0}} {Ino:10290636941736868330 Off:2048 Namelen:3 Type:4 Name:[]} dir] [{Nodeid:0 Generation:0 EntryValid:0 AttrValid:0 EntryValidNsec:0 AttrValidNsec:0 Attr:{Ino:0 Size:0 Blocks:0 Atime:0 Mtime:0 Ctime:0 Atimensec:0 Mtimensec:0 Ctimensec:0 Mode:0 Nlink:0 Uid:0 Gid:0 Rdev:0 Blksize:0 Padding:0}} {Ino:1 Off:21 Namelen:1 Type:4 Name:[]} .] [{Nodeid:0 Generation:0 EntryValid:0 AttrValid:0 EntryValidNsec:0 AttrValidNsec:0 Attr:{Ino:0 Size:0 Blocks:0 Atime:0 Mtime:0 Ctime:0 Atimensec:0 Mtimensec:0 Ctimensec:0 Mode:0 Nlink:0 Uid:0 Gid:0 Rdev:0 Blksize:0 Padding:0}} {Ino:18446744073709551615 Off:25 Namelen:2 Type:4 Name:[]} ..]] 
GETATTR {Len:56 Opcode:3 Unique:24 Nodeid:1 Uid:1000 Gid:1000 Pid:14827 Padding:0} {GetattrFlags:0 Dummy:0 Fh:0} 
{Len:120 Error:0 Unique:24} {AttrValid:1 AttrValidNsec:0 Dummy:0 Attr:{Ino:1 Size:4096 Blocks:8 Atime:1469021374 Mtime:1470376777 Ctime:1470376777 Atimensec:716000000 Mtimensec:351000000 Ctimensec:351000000 Mode:16877 Nlink:5 Uid:0 Gid:0 Rdev:0 Blksize:131072 Padding:0}} 
LOOKUP {Len:50 Opcode:1 Unique:25 Nodeid:1 Uid:1000 Gid:1000 Pid:14827 Padding:0} .trashcan 
{Len:144 Error:0 Unique:25} {Nodeid:140314942894656 Generation:0 EntryValid:1 AttrValid:1 EntryValidNsec:0 AttrValidNsec:0 Attr:{Ino:5 Size:4096 Blocks:8 Atime:1469021378 Mtime:1469021378 Ctime:1470376784 Atimensec:834000000 Mtimensec:834000000 Ctimensec:458000000 Mode:16877 Nlink:3 Uid:0 Gid:0 Rdev:0 Blksize:131072 Padding:0}} 
GETXATTR {Len:68 Opcode:22 Unique:26 Nodeid:140314942894500 Uid:1000 Gid:1000 Pid:14827 Padding:0} {Size:20 Padding:0} security.capability 
{Len:16 Error:-61 Unique:26} "" 
LOOKUP {Len:44 Opcode:1 Unique:27 Nodeid:1 Uid:1000 Gid:1000 Pid:14827 Padding:0} dir 
{Len:144 Error:0 Unique:27} {Nodeid:140314942894344 Generation:0 EntryValid:1 AttrValid:1 EntryValidNsec:0 AttrValidNsec:0 Attr:{Ino:10290636941736868330 Size:4096 Blocks:8 Atime:1470376777 Mtime:1470376777 Ctime:1470376777 Atimensec:351000000 Mtimensec:351000000 Ctimensec:415000000 Mode:16877 Nlink:2 Uid:0 Gid:0 Rdev:0 Blksize:131072 Padding:0}} 
READDIRPLUS {Len:80 Opcode:44 Unique:28 Nodeid:1 Uid:1000 Gid:1000 Pid:14827 Padding:0} {Fh:140314971485260 Offset:25 Size:4096 ReadFlags:0 LockOwner:0 Flags:100352 Padding:0} 
{Len:16 Error:0 Unique:28} 
RELEASEDIR {Len:64 Opcode:29 Unique:29 Nodeid:1 Uid:0 Gid:0 Pid:0 Padding:0} {Fh:140314971485260 Flags:100352 ReleaseFlags:0 LockOwner:0} 
{Len:16 Error:0 Unique:29} 
GETATTR {Len:56 Opcode:3 Unique:30 Nodeid:1 Uid:0 Gid:0 Pid:14870 Padding:0} {GetattrFlags:0 Dummy:0 Fh:0} 
{Len:120 Error:0 Unique:30} {AttrValid:1 AttrValidNsec:0 Dummy:0 Attr:{Ino:1 Size:4096 Blocks:8 Atime:1469021374 Mtime:1470376777 Ctime:1470376777 Atimensec:716000000 Mtimensec:351000000 Ctimensec:351000000 Mode:16877 Nlink:5 Uid:0 Gid:0 Rdev:0 Blksize:131072 Padding:0}} 
LOOKUP {Len:42 Opcode:1 Unique:31 Nodeid:1 Uid:0 Gid:0 Pid:14870 Padding:0} a 
{Len:144 Error:0 Unique:31} {Nodeid:140314942894500 Generation:0 EntryValid:1 AttrValid:1 EntryValidNsec:0 AttrValidNsec:0 Attr:{Ino:10145535637583741375 Size:0 Blocks:0 Atime:1470295079 Mtime:1470295079 Ctime:1470295079 Atimensec:740000000 Mtimensec:740000000 Ctimensec:752000000 Mode:33188 Nlink:1 Uid:0 Gid:0 Rdev:0 Blksize:131072 Padding:0}} 
OPEN {Len:48 Opcode:14 Unique:32 Nodeid:140314942894500 Uid:0 Gid:0 Pid:14870 Padding:0} {Flags:32769 Unused:0} 
{Len:32 Error:0 Unique:32} {Fh:140314971485260 OpenFlags:2 Padding:0} 
SETATTR {Len:128 Opcode:4 Unique:33 Nodeid:140314942894500 Uid:0 Gid:0 Pid:14870 Padding:0} {Valid:520 Padding:0 Fh:0 Size:0 LockOwner:17441769737669699723 Atime:0 Mtime:0 Unused2:0 Atimensec:0 Mtimensec:0 Unused3:0 Mode:0 Unused4:0 Uid:0 Gid:0 Unused5:0} 
{Len:120 Error:0 Unique:33} {AttrValid:1 AttrValidNsec:0 Dummy:32669 Attr:{Ino:10145535637583741375 Size:0 Blocks:0 Atime:1470295079 Mtime:1470295079 Ctime:1470376802 Atimensec:740000000 Mtimensec:740000000 Ctimensec:566000000 Mode:33188 Nlink:1 Uid:0 Gid:0 Rdev:0 Blksize:131072 Padding:0}} 
FLUSH {Len:64 Opcode:25 Unique:34 Nodeid:140314942894500 Uid:0 Gid:0 Pid:14870 Padding:0} {Fh:140314971485260 Unused:0 Padding:0 LockOwner:17441769737669699723} 
{Len:16 Error:0 Unique:34} 
GETXATTR {Len:68 Opcode:22 Unique:35 Nodeid:140314942894500 Uid:0 Gid:0 Pid:14870 Padding:0} {Size:0 Padding:0} security.capability 
{Len:16 Error:-61 Unique:35} "" 
WRITE {Len:86 Opcode:16 Unique:36 Nodeid:140314942894500 Uid:0 Gid:0 Pid:14870 Padding:0} {Fh:11473676690792 Offset:0 Size:0 WriteFlags:0 LockOwner:0 Flags:0 Padding:0} "\x00\x00\x00\x00\x00\x00" 
{Len:24 Error:0 Unique:36} {Size:6 Padding:0} 
FLUSH {Len:64 Opcode:25 Unique:37 Nodeid:140314942894500 Uid:0 Gid:0 Pid:14870 Padding:0} {Fh:140314971485260 Unused:0 Padding:0 LockOwner:17441769737669699723} 
{Len:16 Error:0 Unique:37} 
RELEASE {Len:64 Opcode:18 Unique:38 Nodeid:140314942894500 Uid:0 Gid:0 Pid:0 Padding:0} {Fh:140314971485260 Flags:32769 ReleaseFlags:0 LockOwner:0} 
{Len:16 Error:0 Unique:38} 
GETATTR {Len:56 Opcode:3 Unique:39 Nodeid:1 Uid:1000 Gid:1000 Pid:12213 Padding:0} {GetattrFlags:0 Dummy:0 Fh:0} 
{Len:120 Error:0 Unique:39} {AttrValid:1 AttrValidNsec:0 Dummy:0 Attr:{Ino:1 Size:4096 Blocks:8 Atime:1469021374 Mtime:1470376777 Ctime:1470376777 Atimensec:716000000 Mtimensec:351000000 Ctimensec:351000000 Mode:16877 Nlink:5 Uid:0 Gid:0 Rdev:0 Blksize:131072 Padding:0}} 
GETATTR {Len:56 Opcode:3 Unique:40 Nodeid:1 Uid:1000 Gid:1000 Pid:14888 Padding:0} {GetattrFlags:0 Dummy:0 Fh:0} 
{Len:120 Error:0 Unique:40} {AttrValid:1 AttrValidNsec:0 Dummy:0 Attr:{Ino:1 Size:4096 Blocks:8 Atime:1469021374 Mtime:1470376777 Ctime:1470376777 Atimensec:716000000 Mtimensec:351000000 Ctimensec:351000000 Mode:16877 Nlink:5 Uid:0 Gid:0 Rdev:0 Blksize:131072 Padding:0}} 
LOOKUP {Len:42 Opcode:1 Unique:41 Nodeid:1 Uid:1000 Gid:1000 Pid:14888 Padding:0} a 
{Len:144 Error:0 Unique:41} {Nodeid:140314942894500 Generation:0 EntryValid:1 AttrValid:1 EntryValidNsec:0 AttrValidNsec:0 Attr:{Ino:10145535637583741375 Size:6 Blocks:1 Atime:1470295079 Mtime:1470376802 Ctime:1470376802 Atimensec:740000000 Mtimensec:568000000 Ctimensec:568000000 Mode:33188 Nlink:1 Uid:0 Gid:0 Rdev:0 Blksize:131072 Padding:0}} 
OPEN {Len:48 Opcode:14 Unique:42 Nodeid:140314942894500 Uid:1000 Gid:1000 Pid:14888 Padding:0} {Flags:32768 Unused:0} 
{Len:32 Error:0 Unique:42} {Fh:140314971485260 OpenFlags:2 Padding:0} 
READ {Len:80 Opcode:15 Unique:43 Nodeid:140314942894500 Uid:1000 Gid:1000 Pid:14888 Padding:0} {Fh:140314971485260 Offset:0 Size:4096 ReadFlags:0 LockOwner:0 Flags:32768 Padding:0} 
{Len:22 Error:0 Unique:43} "hello\n" 
GETATTR {Len:56 Opcode:3 Unique:44 Nodeid:140314942894500 Uid:1000 Gid:1000 Pid:14888 Padding:0} {GetattrFlags:1 Dummy:0 Fh:140314971485260} 
{Len:120 Error:0 Unique:44} {AttrValid:1 AttrValidNsec:0 Dummy:0 Attr:{Ino:10145535637583741375 Size:6 Blocks:1 Atime:1470295079 Mtime:1470376802 Ctime:1470376802 Atimensec:740000000 Mtimensec:568000000 Ctimensec:568000000 Mode:33188 Nlink:1 Uid:0 Gid:0 Rdev:0 Blksize:131072 Padding:32669}} 
FLUSH {Len:64 Opcode:25 Unique:45 Nodeid:140314942894500 Uid:1000 Gid:1000 Pid:14888 Padding:0} {Fh:140314971485260 Unused:0 Padding:0 LockOwner:5302260215680198055} 
{Len:16 Error:0 Unique:45} 
RELEASE {Len:64 Opcode:18 Unique:46 Nodeid:140314942894500 Uid:0 Gid:0 Pid:0 Padding:0} {Fh:140314971485260 Flags:32768 ReleaseFlags:2 LockOwner:3586983262877498628} 
{Len:16 Error:0 Unique:46} 
GETATTR {Len:56 Opcode:3 Unique:47 Nodeid:1 Uid:0 Gid:0 Pid:14909 Padding:0} {GetattrFlags:0 Dummy:0 Fh:0} 
{Len:120 Error:0 Unique:47} {AttrValid:1 AttrValidNsec:0 Dummy:0 Attr:{Ino:1 Size:4096 Blocks:8 Atime:1469021374 Mtime:1470376777 Ctime:1470376777 Atimensec:716000000 Mtimensec:351000000 Ctimensec:351000000 Mode:16877 Nlink:5 Uid:0 Gid:0 Rdev:0 Blksize:131072 Padding:0}} 
STATFS {Len:40 Opcode:17 Unique:48 Nodeid:1 Uid:0 Gid:0 Pid:14909 Padding:0} 
{Len:96 Error:0 Unique:48} {St:{Blocks:16322 Bfree:15800 Bavail:15800 Files:1048064 Ffree:1048003 Bsize:131072 Namelen:255 Frsize:131072 Padding:0 Spare:0}} 
2016/08/05 06:12:45 warning: format spec missing for BATCH_FORGET
BATCH_FORGET {Len:112 Opcode:42 Unique:49 Nodeid:0 Uid:0 Gid:0 Pid:0 Padding:0} "\x04\x00\x00\x00\x00\x00\x00\x00@\xf2S\x9e\x9d\u007f\x00\x00\x01\x00\x00\x00\x00\x00\x00\x00\b\xf1S\x9e\x9d\u007f\x00\x00\x02\x00\x00\x00\x00\x00\x00\x00\xa4\xf1S\x9e\x9d\u007f\x00\x00\x04\x00\x00\x00\x00\x00\x00\x00\x01\x00\x00\x00\x00\x00\x00\x00\x01\x00\x00\x00\x00\x00\x00\x00" 

/home/fedora/parsefuse [git::master] [fedora@chenk-f22-devstack02] [6:12]
> ./go/bin/parsefuse -format json /tmp/gibby.fuse                                                                      
{"Truncated":false,"Msg":[null,"INIT",{"Len":56,"Opcode":26,"Unique":1,"Nodeid":0,"Uid":0,"Gid":0,"Pid":0,"Padding":0},[{"Major":7,"Minor":23,"MaxReadahead":131072,"Flags":260091}]]}
{"Truncated":false,"Msg":[null,{"Len":40,"Error":0,"Unique":1},[{"Major":7,"Minor":22,"MaxReadahead":131072,"Flags":46179,"MaxBackground":64,"CongestionThreshold":48,"MaxWrite":131072}]]}
{"Truncated":false,"Msg":[null,"GETATTR",{"Len":56,"Opcode":3,"Unique":2,"Nodeid":1,"Uid":1000,"Gid":1000,"Pid":12213,"Padding":0},[{"GetattrFlags":0,"Dummy":0,"Fh":0}]]}
{"Truncated":false,"Msg":[null,{"Len":120,"Error":0,"Unique":2},[{"AttrValid":1,"AttrValidNsec":0,"Dummy":0,"Attr":{"Ino":1,"Size":4096,"Blocks":8,"Atime":1469021374,"Mtime":1470295079,"Ctime":1470295079,"Atimensec":716000000,"Mtimensec":706000000,"Ctimensec":706000000,"Mode":16877,"Nlink":4,"Uid":0,"Gid":0,"Rdev":0,"Blksize":131072,"Padding":0}}]]}
{"Truncated":false,"Msg":[null,"OPENDIR",{"Len":48,"Opcode":27,"Unique":3,"Nodeid":1,"Uid":1000,"Gid":1000,"Pid":14736,"Padding":0},[{"Flags":32768,"Unused":0}]]}
{"Truncated":false,"Msg":[null,{"Len":32,"Error":0,"Unique":3},[{"Fh":140314971485260,"OpenFlags":0,"Padding":0}]]}
{"Truncated":false,"Msg":[null,"RELEASEDIR",{"Len":64,"Opcode":29,"Unique":4,"Nodeid":1,"Uid":0,"Gid":0,"Pid":0,"Padding":0},[{"Fh":140314971485260,"Flags":32768,"ReleaseFlags":0,"LockOwner":0}]]}
{"Truncated":false,"Msg":[null,{"Len":16,"Error":0,"Unique":4},[]]}
{"Truncated":false,"Msg":[null,"STATFS",{"Len":40,"Opcode":17,"Unique":5,"Nodeid":1,"Uid":1000,"Gid":1000,"Pid":14736,"Padding":0},[]]}
{"Truncated":false,"Msg":[null,{"Len":96,"Error":0,"Unique":5},[{"St":{"Blocks":16322,"Bfree":15800,"Bavail":15800,"Files":1048064,"Ffree":1048011,"Bsize":131072,"Namelen":255,"Frsize":131072,"Padding":0,"Spare":0}}]]}
{"Truncated":false,"Msg":[null,"GETATTR",{"Len":56,"Opcode":3,"Unique":6,"Nodeid":1,"Uid":1000,"Gid":1000,"Pid":12213,"Padding":0},[{"GetattrFlags":0,"Dummy":0,"Fh":0}]]}
{"Truncated":false,"Msg":[null,{"Len":120,"Error":0,"Unique":6},[{"AttrValid":1,"AttrValidNsec":0,"Dummy":0,"Attr":{"Ino":1,"Size":4096,"Blocks":8,"Atime":1469021374,"Mtime":1470295079,"Ctime":1470295079,"Atimensec":716000000,"Mtimensec":706000000,"Ctimensec":706000000,"Mode":16877,"Nlink":4,"Uid":0,"Gid":0,"Rdev":0,"Blksize":131072,"Padding":0}}]]}
{"Truncated":false,"Msg":[null,"OPENDIR",{"Len":48,"Opcode":27,"Unique":7,"Nodeid":1,"Uid":1000,"Gid":1000,"Pid":14756,"Padding":0},[{"Flags":100352,"Unused":0}]]}
{"Truncated":false,"Msg":[null,{"Len":32,"Error":0,"Unique":7},[{"Fh":140314971485260,"OpenFlags":0,"Padding":0}]]}
{"Truncated":false,"Msg":[null,"READDIRPLUS",{"Len":80,"Opcode":44,"Unique":8,"Nodeid":1,"Uid":1000,"Gid":1000,"Pid":14756,"Padding":0},[{"Fh":140314971485260,"Offset":0,"Size":4096,"ReadFlags":0,"LockOwner":0,"Flags":100352,"Padding":0}]]}
{"Truncated":false,"Msg":[null,{"Len":664,"Error":0,"Unique":8},[[[{"Nodeid":0,"Generation":0,"EntryValid":0,"AttrValid":0,"EntryValidNsec":0,"AttrValidNsec":0,"Attr":{"Ino":0,"Size":0,"Blocks":0,"Atime":0,"Mtime":0,"Ctime":0,"Atimensec":0,"Mtimensec":0,"Ctimensec":0,"Mode":0,"Nlink":0,"Uid":0,"Gid":0,"Rdev":0,"Blksize":0,"Padding":0}},{"Ino":5,"Off":36,"Namelen":9,"Type":4,"Name":[]},".trashcan"],[{"Nodeid":140314942894500,"Generation":0,"EntryValid":1,"AttrValid":1,"EntryValidNsec":0,"AttrValidNsec":0,"Attr":{"Ino":10145535637583741375,"Size":0,"Blocks":0,"Atime":1470295079,"Mtime":1470295079,"Ctime":1470295079,"Atimensec":740000000,"Mtimensec":740000000,"Ctimensec":752000000,"Mode":33188,"Nlink":1,"Uid":0,"Gid":0,"Rdev":0,"Blksize":131072,"Padding":0}},{"Ino":10145535637583741375,"Off":2048,"Namelen":1,"Type":8,"Name":[]},"a"],[{"Nodeid":0,"Generation":0,"EntryValid":0,"AttrValid":0,"EntryValidNsec":0,"AttrValidNsec":0,"Attr":{"Ino":0,"Size":0,"Blocks":0,"Atime":0,"Mtime":0,"Ctime":0,"Atimensec":0,"Mtimensec":0,"Ctimensec":0,"Mode":0,"Nlink":0,"Uid":0,"Gid":0,"Rdev":0,"Blksize":0,"Padding":0}},{"Ino":1,"Off":21,"Namelen":1,"Type":4,"Name":[]},"."],[{"Nodeid":0,"Generation":0,"EntryValid":0,"AttrValid":0,"EntryValidNsec":0,"AttrValidNsec":0,"Attr":{"Ino":0,"Size":0,"Blocks":0,"Atime":0,"Mtime":0,"Ctime":0,"Atimensec":0,"Mtimensec":0,"Ctimensec":0,"Mode":0,"Nlink":0,"Uid":0,"Gid":0,"Rdev":0,"Blksize":0,"Padding":0}},{"Ino":18446744073709551615,"Off":25,"Namelen":2,"Type":4,"Name":[]},".."]]]]}
{"Truncated":false,"Msg":[null,"GETATTR",{"Len":56,"Opcode":3,"Unique":9,"Nodeid":1,"Uid":1000,"Gid":1000,"Pid":14756,"Padding":0},[{"GetattrFlags":0,"Dummy":0,"Fh":0}]]}
{"Truncated":false,"Msg":[null,{"Len":120,"Error":0,"Unique":9},[{"AttrValid":1,"AttrValidNsec":0,"Dummy":0,"Attr":{"Ino":1,"Size":4096,"Blocks":8,"Atime":1469021374,"Mtime":1470295079,"Ctime":1470295079,"Atimensec":716000000,"Mtimensec":706000000,"Ctimensec":706000000,"Mode":16877,"Nlink":4,"Uid":0,"Gid":0,"Rdev":0,"Blksize":131072,"Padding":0}}]]}
{"Truncated":false,"Msg":[null,"GETXATTR",{"Len":68,"Opcode":22,"Unique":10,"Nodeid":140314942894500,"Uid":1000,"Gid":1000,"Pid":14756,"Padding":0},[{"Size":20,"Padding":0},"security.capability"]]}
{"Truncated":false,"Msg":[null,{"Len":16,"Error":-61,"Unique":10},[""]]}
{"Truncated":false,"Msg":[null,"READDIRPLUS",{"Len":80,"Opcode":44,"Unique":11,"Nodeid":1,"Uid":1000,"Gid":1000,"Pid":14756,"Padding":0},[{"Fh":140314971485260,"Offset":25,"Size":4096,"ReadFlags":0,"LockOwner":0,"Flags":100352,"Padding":0}]]}
{"Truncated":false,"Msg":[null,{"Len":16,"Error":0,"Unique":11},[]]}
{"Truncated":false,"Msg":[null,"RELEASEDIR",{"Len":64,"Opcode":29,"Unique":12,"Nodeid":1,"Uid":0,"Gid":0,"Pid":0,"Padding":0},[{"Fh":140314971485260,"Flags":100352,"ReleaseFlags":0,"LockOwner":0}]]}
{"Truncated":false,"Msg":[null,{"Len":16,"Error":0,"Unique":12},[]]}
{"Truncated":false,"Msg":[null,"GETATTR",{"Len":56,"Opcode":3,"Unique":13,"Nodeid":1,"Uid":1000,"Gid":1000,"Pid":12213,"Padding":0},[{"GetattrFlags":0,"Dummy":0,"Fh":0}]]}
{"Truncated":false,"Msg":[null,{"Len":120,"Error":0,"Unique":13},[{"AttrValid":1,"AttrValidNsec":0,"Dummy":0,"Attr":{"Ino":1,"Size":4096,"Blocks":8,"Atime":1469021374,"Mtime":1470295079,"Ctime":1470295079,"Atimensec":716000000,"Mtimensec":706000000,"Ctimensec":706000000,"Mode":16877,"Nlink":4,"Uid":0,"Gid":0,"Rdev":0,"Blksize":131072,"Padding":0}}]]}
{"Truncated":false,"Msg":[null,"GETATTR",{"Len":56,"Opcode":3,"Unique":14,"Nodeid":1,"Uid":1000,"Gid":1000,"Pid":14786,"Padding":0},[{"GetattrFlags":0,"Dummy":0,"Fh":0}]]}
{"Truncated":false,"Msg":[null,{"Len":120,"Error":0,"Unique":14},[{"AttrValid":1,"AttrValidNsec":0,"Dummy":0,"Attr":{"Ino":1,"Size":4096,"Blocks":8,"Atime":1469021374,"Mtime":1470295079,"Ctime":1470295079,"Atimensec":716000000,"Mtimensec":706000000,"Ctimensec":706000000,"Mode":16877,"Nlink":4,"Uid":0,"Gid":0,"Rdev":0,"Blksize":131072,"Padding":0}}]]}
{"Truncated":false,"Msg":[null,"LOOKUP",{"Len":44,"Opcode":1,"Unique":15,"Nodeid":1,"Uid":1000,"Gid":1000,"Pid":14786,"Padding":0},["dir"]]}
{"Truncated":false,"Msg":[null,{"Len":16,"Error":-2,"Unique":15},[""]]}
{"Truncated":false,"Msg":[null,"GETATTR",{"Len":56,"Opcode":3,"Unique":16,"Nodeid":1,"Uid":1000,"Gid":1000,"Pid":14786,"Padding":0},[{"GetattrFlags":0,"Dummy":0,"Fh":0}]]}
{"Truncated":false,"Msg":[null,{"Len":120,"Error":0,"Unique":16},[{"AttrValid":1,"AttrValidNsec":0,"Dummy":0,"Attr":{"Ino":1,"Size":4096,"Blocks":8,"Atime":1469021374,"Mtime":1470295079,"Ctime":1470295079,"Atimensec":716000000,"Mtimensec":706000000,"Ctimensec":706000000,"Mode":16877,"Nlink":4,"Uid":0,"Gid":0,"Rdev":0,"Blksize":131072,"Padding":0}}]]}
{"Truncated":false,"Msg":[null,"GETATTR",{"Len":56,"Opcode":3,"Unique":17,"Nodeid":1,"Uid":0,"Gid":0,"Pid":14804,"Padding":0},[{"GetattrFlags":0,"Dummy":0,"Fh":0}]]}
{"Truncated":false,"Msg":[null,{"Len":120,"Error":0,"Unique":17},[{"AttrValid":1,"AttrValidNsec":0,"Dummy":0,"Attr":{"Ino":1,"Size":4096,"Blocks":8,"Atime":1469021374,"Mtime":1470295079,"Ctime":1470295079,"Atimensec":716000000,"Mtimensec":706000000,"Ctimensec":706000000,"Mode":16877,"Nlink":4,"Uid":0,"Gid":0,"Rdev":0,"Blksize":131072,"Padding":0}}]]}
{"Truncated":false,"Msg":[null,"LOOKUP",{"Len":44,"Opcode":1,"Unique":18,"Nodeid":1,"Uid":0,"Gid":0,"Pid":14804,"Padding":0},["dir"]]}
{"Truncated":false,"Msg":[null,{"Len":16,"Error":-2,"Unique":18},[""]]}
{"Truncated":false,"Msg":[null,"MKDIR",{"Len":52,"Opcode":9,"Unique":19,"Nodeid":1,"Uid":0,"Gid":0,"Pid":14804,"Padding":0},[{"Mode":511,"Umask":18},"dir"]]}
{"Truncated":false,"Msg":[null,{"Len":144,"Error":0,"Unique":19},[{"Nodeid":140314942894344,"Generation":0,"EntryValid":1,"AttrValid":1,"EntryValidNsec":0,"AttrValidNsec":0,"Attr":{"Ino":10290636941736868330,"Size":4096,"Blocks":8,"Atime":1470376777,"Mtime":1470376777,"Ctime":1470376777,"Atimensec":351000000,"Mtimensec":351000000,"Ctimensec":415000000,"Mode":16877,"Nlink":2,"Uid":0,"Gid":0,"Rdev":0,"Blksize":131072,"Padding":0}}]]}
{"Truncated":false,"Msg":[null,"GETATTR",{"Len":56,"Opcode":3,"Unique":20,"Nodeid":1,"Uid":1000,"Gid":1000,"Pid":12213,"Padding":0},[{"GetattrFlags":0,"Dummy":0,"Fh":0}]]}
{"Truncated":false,"Msg":[null,{"Len":120,"Error":0,"Unique":20},[{"AttrValid":1,"AttrValidNsec":0,"Dummy":0,"Attr":{"Ino":1,"Size":4096,"Blocks":8,"Atime":1469021374,"Mtime":1470376777,"Ctime":1470376777,"Atimensec":716000000,"Mtimensec":351000000,"Ctimensec":351000000,"Mode":16877,"Nlink":5,"Uid":0,"Gid":0,"Rdev":0,"Blksize":131072,"Padding":0}}]]}
{"Truncated":false,"Msg":[null,"GETXATTR",{"Len":72,"Opcode":22,"Unique":21,"Nodeid":1,"Uid":1000,"Gid":1000,"Pid":14827,"Padding":0},[{"Size":0,"Padding":0},"system.posix_acl_access"]]}
{"Truncated":false,"Msg":[null,{"Len":16,"Error":-95,"Unique":21},[""]]}
{"Truncated":false,"Msg":[null,"OPENDIR",{"Len":48,"Opcode":27,"Unique":22,"Nodeid":1,"Uid":1000,"Gid":1000,"Pid":14827,"Padding":0},[{"Flags":100352,"Unused":0}]]}
{"Truncated":false,"Msg":[null,{"Len":32,"Error":0,"Unique":22},[{"Fh":140314971485260,"OpenFlags":0,"Padding":0}]]}
{"Truncated":false,"Msg":[null,"READDIRPLUS",{"Len":80,"Opcode":44,"Unique":23,"Nodeid":1,"Uid":1000,"Gid":1000,"Pid":14827,"Padding":0},[{"Fh":140314971485260,"Offset":0,"Size":4096,"ReadFlags":0,"LockOwner":0,"Flags":100352,"Padding":0}]]}
{"Truncated":false,"Msg":[null,{"Len":824,"Error":0,"Unique":23},[[[{"Nodeid":0,"Generation":0,"EntryValid":0,"AttrValid":0,"EntryValidNsec":0,"AttrValidNsec":0,"Attr":{"Ino":0,"Size":0,"Blocks":0,"Atime":0,"Mtime":0,"Ctime":0,"Atimensec":0,"Mtimensec":0,"Ctimensec":0,"Mode":0,"Nlink":0,"Uid":0,"Gid":0,"Rdev":0,"Blksize":0,"Padding":0}},{"Ino":5,"Off":36,"Namelen":9,"Type":4,"Name":[]},".trashcan"],[{"Nodeid":140314942894500,"Generation":0,"EntryValid":1,"AttrValid":1,"EntryValidNsec":0,"AttrValidNsec":0,"Attr":{"Ino":10145535637583741375,"Size":0,"Blocks":0,"Atime":1470295079,"Mtime":1470295079,"Ctime":1470295079,"Atimensec":740000000,"Mtimensec":740000000,"Ctimensec":752000000,"Mode":33188,"Nlink":1,"Uid":0,"Gid":0,"Rdev":0,"Blksize":131072,"Padding":0}},{"Ino":10145535637583741375,"Off":40,"Namelen":1,"Type":8,"Name":[]},"a"],[{"Nodeid":0,"Generation":0,"EntryValid":0,"AttrValid":0,"EntryValidNsec":0,"AttrValidNsec":0,"Attr":{"Ino":0,"Size":0,"Blocks":0,"Atime":0,"Mtime":0,"Ctime":0,"Atimensec":0,"Mtimensec":0,"Ctimensec":0,"Mode":0,"Nlink":0,"Uid":0,"Gid":0,"Rdev":0,"Blksize":0,"Padding":0}},{"Ino":10290636941736868330,"Off":2048,"Namelen":3,"Type":4,"Name":[]},"dir"],[{"Nodeid":0,"Generation":0,"EntryValid":0,"AttrValid":0,"EntryValidNsec":0,"AttrValidNsec":0,"Attr":{"Ino":0,"Size":0,"Blocks":0,"Atime":0,"Mtime":0,"Ctime":0,"Atimensec":0,"Mtimensec":0,"Ctimensec":0,"Mode":0,"Nlink":0,"Uid":0,"Gid":0,"Rdev":0,"Blksize":0,"Padding":0}},{"Ino":1,"Off":21,"Namelen":1,"Type":4,"Name":[]},"."],[{"Nodeid":0,"Generation":0,"EntryValid":0,"AttrValid":0,"EntryValidNsec":0,"AttrValidNsec":0,"Attr":{"Ino":0,"Size":0,"Blocks":0,"Atime":0,"Mtime":0,"Ctime":0,"Atimensec":0,"Mtimensec":0,"Ctimensec":0,"Mode":0,"Nlink":0,"Uid":0,"Gid":0,"Rdev":0,"Blksize":0,"Padding":0}},{"Ino":18446744073709551615,"Off":25,"Namelen":2,"Type":4,"Name":[]},".."]]]]}
{"Truncated":false,"Msg":[null,"GETATTR",{"Len":56,"Opcode":3,"Unique":24,"Nodeid":1,"Uid":1000,"Gid":1000,"Pid":14827,"Padding":0},[{"GetattrFlags":0,"Dummy":0,"Fh":0}]]}
{"Truncated":false,"Msg":[null,{"Len":120,"Error":0,"Unique":24},[{"AttrValid":1,"AttrValidNsec":0,"Dummy":0,"Attr":{"Ino":1,"Size":4096,"Blocks":8,"Atime":1469021374,"Mtime":1470376777,"Ctime":1470376777,"Atimensec":716000000,"Mtimensec":351000000,"Ctimensec":351000000,"Mode":16877,"Nlink":5,"Uid":0,"Gid":0,"Rdev":0,"Blksize":131072,"Padding":0}}]]}
{"Truncated":false,"Msg":[null,"LOOKUP",{"Len":50,"Opcode":1,"Unique":25,"Nodeid":1,"Uid":1000,"Gid":1000,"Pid":14827,"Padding":0},[".trashcan"]]}
{"Truncated":false,"Msg":[null,{"Len":144,"Error":0,"Unique":25},[{"Nodeid":140314942894656,"Generation":0,"EntryValid":1,"AttrValid":1,"EntryValidNsec":0,"AttrValidNsec":0,"Attr":{"Ino":5,"Size":4096,"Blocks":8,"Atime":1469021378,"Mtime":1469021378,"Ctime":1470376784,"Atimensec":834000000,"Mtimensec":834000000,"Ctimensec":458000000,"Mode":16877,"Nlink":3,"Uid":0,"Gid":0,"Rdev":0,"Blksize":131072,"Padding":0}}]]}
{"Truncated":false,"Msg":[null,"GETXATTR",{"Len":68,"Opcode":22,"Unique":26,"Nodeid":140314942894500,"Uid":1000,"Gid":1000,"Pid":14827,"Padding":0},[{"Size":20,"Padding":0},"security.capability"]]}
{"Truncated":false,"Msg":[null,{"Len":16,"Error":-61,"Unique":26},[""]]}
{"Truncated":false,"Msg":[null,"LOOKUP",{"Len":44,"Opcode":1,"Unique":27,"Nodeid":1,"Uid":1000,"Gid":1000,"Pid":14827,"Padding":0},["dir"]]}
{"Truncated":false,"Msg":[null,{"Len":144,"Error":0,"Unique":27},[{"Nodeid":140314942894344,"Generation":0,"EntryValid":1,"AttrValid":1,"EntryValidNsec":0,"AttrValidNsec":0,"Attr":{"Ino":10290636941736868330,"Size":4096,"Blocks":8,"Atime":1470376777,"Mtime":1470376777,"Ctime":1470376777,"Atimensec":351000000,"Mtimensec":351000000,"Ctimensec":415000000,"Mode":16877,"Nlink":2,"Uid":0,"Gid":0,"Rdev":0,"Blksize":131072,"Padding":0}}]]}
{"Truncated":false,"Msg":[null,"READDIRPLUS",{"Len":80,"Opcode":44,"Unique":28,"Nodeid":1,"Uid":1000,"Gid":1000,"Pid":14827,"Padding":0},[{"Fh":140314971485260,"Offset":25,"Size":4096,"ReadFlags":0,"LockOwner":0,"Flags":100352,"Padding":0}]]}
{"Truncated":false,"Msg":[null,{"Len":16,"Error":0,"Unique":28},[]]}
{"Truncated":false,"Msg":[null,"RELEASEDIR",{"Len":64,"Opcode":29,"Unique":29,"Nodeid":1,"Uid":0,"Gid":0,"Pid":0,"Padding":0},[{"Fh":140314971485260,"Flags":100352,"ReleaseFlags":0,"LockOwner":0}]]}
{"Truncated":false,"Msg":[null,{"Len":16,"Error":0,"Unique":29},[]]}
{"Truncated":false,"Msg":[null,"GETATTR",{"Len":56,"Opcode":3,"Unique":30,"Nodeid":1,"Uid":0,"Gid":0,"Pid":14870,"Padding":0},[{"GetattrFlags":0,"Dummy":0,"Fh":0}]]}
{"Truncated":false,"Msg":[null,{"Len":120,"Error":0,"Unique":30},[{"AttrValid":1,"AttrValidNsec":0,"Dummy":0,"Attr":{"Ino":1,"Size":4096,"Blocks":8,"Atime":1469021374,"Mtime":1470376777,"Ctime":1470376777,"Atimensec":716000000,"Mtimensec":351000000,"Ctimensec":351000000,"Mode":16877,"Nlink":5,"Uid":0,"Gid":0,"Rdev":0,"Blksize":131072,"Padding":0}}]]}
{"Truncated":false,"Msg":[null,"LOOKUP",{"Len":42,"Opcode":1,"Unique":31,"Nodeid":1,"Uid":0,"Gid":0,"Pid":14870,"Padding":0},["a"]]}
{"Truncated":false,"Msg":[null,{"Len":144,"Error":0,"Unique":31},[{"Nodeid":140314942894500,"Generation":0,"EntryValid":1,"AttrValid":1,"EntryValidNsec":0,"AttrValidNsec":0,"Attr":{"Ino":10145535637583741375,"Size":0,"Blocks":0,"Atime":1470295079,"Mtime":1470295079,"Ctime":1470295079,"Atimensec":740000000,"Mtimensec":740000000,"Ctimensec":752000000,"Mode":33188,"Nlink":1,"Uid":0,"Gid":0,"Rdev":0,"Blksize":131072,"Padding":0}}]]}
{"Truncated":false,"Msg":[null,"OPEN",{"Len":48,"Opcode":14,"Unique":32,"Nodeid":140314942894500,"Uid":0,"Gid":0,"Pid":14870,"Padding":0},[{"Flags":32769,"Unused":0}]]}
{"Truncated":false,"Msg":[null,{"Len":32,"Error":0,"Unique":32},[{"Fh":140314971485260,"OpenFlags":2,"Padding":0}]]}
{"Truncated":false,"Msg":[null,"SETATTR",{"Len":128,"Opcode":4,"Unique":33,"Nodeid":140314942894500,"Uid":0,"Gid":0,"Pid":14870,"Padding":0},[{"Valid":520,"Padding":0,"Fh":0,"Size":0,"LockOwner":17441769737669699723,"Atime":0,"Mtime":0,"Unused2":0,"Atimensec":0,"Mtimensec":0,"Unused3":0,"Mode":0,"Unused4":0,"Uid":0,"Gid":0,"Unused5":0}]]}
{"Truncated":false,"Msg":[null,{"Len":120,"Error":0,"Unique":33},[{"AttrValid":1,"AttrValidNsec":0,"Dummy":32669,"Attr":{"Ino":10145535637583741375,"Size":0,"Blocks":0,"Atime":1470295079,"Mtime":1470295079,"Ctime":1470376802,"Atimensec":740000000,"Mtimensec":740000000,"Ctimensec":566000000,"Mode":33188,"Nlink":1,"Uid":0,"Gid":0,"Rdev":0,"Blksize":131072,"Padding":0}}]]}
{"Truncated":false,"Msg":[null,"FLUSH",{"Len":64,"Opcode":25,"Unique":34,"Nodeid":140314942894500,"Uid":0,"Gid":0,"Pid":14870,"Padding":0},[{"Fh":140314971485260,"Unused":0,"Padding":0,"LockOwner":17441769737669699723}]]}
{"Truncated":false,"Msg":[null,{"Len":16,"Error":0,"Unique":34},[]]}
{"Truncated":false,"Msg":[null,"GETXATTR",{"Len":68,"Opcode":22,"Unique":35,"Nodeid":140314942894500,"Uid":0,"Gid":0,"Pid":14870,"Padding":0},[{"Size":0,"Padding":0},"security.capability"]]}
{"Truncated":false,"Msg":[null,{"Len":16,"Error":-61,"Unique":35},[""]]}
{"Truncated":false,"Msg":[null,"WRITE",{"Len":86,"Opcode":16,"Unique":36,"Nodeid":140314942894500,"Uid":0,"Gid":0,"Pid":14870,"Padding":0},[{"Fh":11473676690792,"Offset":0,"Size":0,"WriteFlags":0,"LockOwner":0,"Flags":0,"Padding":0},"AAAAAAAA"]]}
{"Truncated":false,"Msg":[null,{"Len":24,"Error":0,"Unique":36},[{"Size":6,"Padding":0}]]}
{"Truncated":false,"Msg":[null,"FLUSH",{"Len":64,"Opcode":25,"Unique":37,"Nodeid":140314942894500,"Uid":0,"Gid":0,"Pid":14870,"Padding":0},[{"Fh":140314971485260,"Unused":0,"Padding":0,"LockOwner":17441769737669699723}]]}
{"Truncated":false,"Msg":[null,{"Len":16,"Error":0,"Unique":37},[]]}
{"Truncated":false,"Msg":[null,"RELEASE",{"Len":64,"Opcode":18,"Unique":38,"Nodeid":140314942894500,"Uid":0,"Gid":0,"Pid":0,"Padding":0},[{"Fh":140314971485260,"Flags":32769,"ReleaseFlags":0,"LockOwner":0}]]}
{"Truncated":false,"Msg":[null,{"Len":16,"Error":0,"Unique":38},[]]}
{"Truncated":false,"Msg":[null,"GETATTR",{"Len":56,"Opcode":3,"Unique":39,"Nodeid":1,"Uid":1000,"Gid":1000,"Pid":12213,"Padding":0},[{"GetattrFlags":0,"Dummy":0,"Fh":0}]]}
{"Truncated":false,"Msg":[null,{"Len":120,"Error":0,"Unique":39},[{"AttrValid":1,"AttrValidNsec":0,"Dummy":0,"Attr":{"Ino":1,"Size":4096,"Blocks":8,"Atime":1469021374,"Mtime":1470376777,"Ctime":1470376777,"Atimensec":716000000,"Mtimensec":351000000,"Ctimensec":351000000,"Mode":16877,"Nlink":5,"Uid":0,"Gid":0,"Rdev":0,"Blksize":131072,"Padding":0}}]]}
{"Truncated":false,"Msg":[null,"GETATTR",{"Len":56,"Opcode":3,"Unique":40,"Nodeid":1,"Uid":1000,"Gid":1000,"Pid":14888,"Padding":0},[{"GetattrFlags":0,"Dummy":0,"Fh":0}]]}
{"Truncated":false,"Msg":[null,{"Len":120,"Error":0,"Unique":40},[{"AttrValid":1,"AttrValidNsec":0,"Dummy":0,"Attr":{"Ino":1,"Size":4096,"Blocks":8,"Atime":1469021374,"Mtime":1470376777,"Ctime":1470376777,"Atimensec":716000000,"Mtimensec":351000000,"Ctimensec":351000000,"Mode":16877,"Nlink":5,"Uid":0,"Gid":0,"Rdev":0,"Blksize":131072,"Padding":0}}]]}
{"Truncated":false,"Msg":[null,"LOOKUP",{"Len":42,"Opcode":1,"Unique":41,"Nodeid":1,"Uid":1000,"Gid":1000,"Pid":14888,"Padding":0},["a"]]}
{"Truncated":false,"Msg":[null,{"Len":144,"Error":0,"Unique":41},[{"Nodeid":140314942894500,"Generation":0,"EntryValid":1,"AttrValid":1,"EntryValidNsec":0,"AttrValidNsec":0,"Attr":{"Ino":10145535637583741375,"Size":6,"Blocks":1,"Atime":1470295079,"Mtime":1470376802,"Ctime":1470376802,"Atimensec":740000000,"Mtimensec":568000000,"Ctimensec":568000000,"Mode":33188,"Nlink":1,"Uid":0,"Gid":0,"Rdev":0,"Blksize":131072,"Padding":0}}]]}
{"Truncated":false,"Msg":[null,"OPEN",{"Len":48,"Opcode":14,"Unique":42,"Nodeid":140314942894500,"Uid":1000,"Gid":1000,"Pid":14888,"Padding":0},[{"Flags":32768,"Unused":0}]]}
{"Truncated":false,"Msg":[null,{"Len":32,"Error":0,"Unique":42},[{"Fh":140314971485260,"OpenFlags":2,"Padding":0}]]}
{"Truncated":false,"Msg":[null,"READ",{"Len":80,"Opcode":15,"Unique":43,"Nodeid":140314942894500,"Uid":1000,"Gid":1000,"Pid":14888,"Padding":0},[{"Fh":140314971485260,"Offset":0,"Size":4096,"ReadFlags":0,"LockOwner":0,"Flags":32768,"Padding":0}]]}
{"Truncated":false,"Msg":[null,{"Len":22,"Error":0,"Unique":43},["aGVsbG8K"]]}
{"Truncated":false,"Msg":[null,"GETATTR",{"Len":56,"Opcode":3,"Unique":44,"Nodeid":140314942894500,"Uid":1000,"Gid":1000,"Pid":14888,"Padding":0},[{"GetattrFlags":1,"Dummy":0,"Fh":140314971485260}]]}
{"Truncated":false,"Msg":[null,{"Len":120,"Error":0,"Unique":44},[{"AttrValid":1,"AttrValidNsec":0,"Dummy":0,"Attr":{"Ino":10145535637583741375,"Size":6,"Blocks":1,"Atime":1470295079,"Mtime":1470376802,"Ctime":1470376802,"Atimensec":740000000,"Mtimensec":568000000,"Ctimensec":568000000,"Mode":33188,"Nlink":1,"Uid":0,"Gid":0,"Rdev":0,"Blksize":131072,"Padding":32669}}]]}
{"Truncated":false,"Msg":[null,"FLUSH",{"Len":64,"Opcode":25,"Unique":45,"Nodeid":140314942894500,"Uid":1000,"Gid":1000,"Pid":14888,"Padding":0},[{"Fh":140314971485260,"Unused":0,"Padding":0,"LockOwner":5302260215680198055}]]}
{"Truncated":false,"Msg":[null,{"Len":16,"Error":0,"Unique":45},[]]}
{"Truncated":false,"Msg":[null,"RELEASE",{"Len":64,"Opcode":18,"Unique":46,"Nodeid":140314942894500,"Uid":0,"Gid":0,"Pid":0,"Padding":0},[{"Fh":140314971485260,"Flags":32768,"ReleaseFlags":2,"LockOwner":3586983262877498628}]]}
{"Truncated":false,"Msg":[null,{"Len":16,"Error":0,"Unique":46},[]]}
{"Truncated":false,"Msg":[null,"GETATTR",{"Len":56,"Opcode":3,"Unique":47,"Nodeid":1,"Uid":0,"Gid":0,"Pid":14909,"Padding":0},[{"GetattrFlags":0,"Dummy":0,"Fh":0}]]}
{"Truncated":false,"Msg":[null,{"Len":120,"Error":0,"Unique":47},[{"AttrValid":1,"AttrValidNsec":0,"Dummy":0,"Attr":{"Ino":1,"Size":4096,"Blocks":8,"Atime":1469021374,"Mtime":1470376777,"Ctime":1470376777,"Atimensec":716000000,"Mtimensec":351000000,"Ctimensec":351000000,"Mode":16877,"Nlink":5,"Uid":0,"Gid":0,"Rdev":0,"Blksize":131072,"Padding":0}}]]}
{"Truncated":false,"Msg":[null,"STATFS",{"Len":40,"Opcode":17,"Unique":48,"Nodeid":1,"Uid":0,"Gid":0,"Pid":14909,"Padding":0},[]]}
{"Truncated":false,"Msg":[null,{"Len":96,"Error":0,"Unique":48},[{"St":{"Blocks":16322,"Bfree":15800,"Bavail":15800,"Files":1048064,"Ffree":1048003,"Bsize":131072,"Namelen":255,"Frsize":131072,"Padding":0,"Spare":0}}]]}
2016/08/05 06:18:36 warning: format spec missing for BATCH_FORGET
{"Truncated":false,"Msg":[null,"BATCH_FORGET",{"Len":112,"Opcode":42,"Unique":49,"Nodeid":0,"Uid":0,"Gid":0,"Pid":0,"Padding":0},["BAAAAAAAAABA8lOenX8AAAEAAAAAAAAACPFTnp1/AAACAAAAAAAAAKTxU56dfwAABAAAAAAAAAABAAAAAAAAAAEAAAAAAAAA"]]}

/home/fedora/parsefuse [git::master] [fedora@chenk-f22-devstack02] [6:18]
> 
```

# The diff for the hotfix we applied to the code

```diff
diff --git a/go/src/parsefuse/parsefuse.go b/go/src/parsefuse/parsefuse.go
index aab805b..6b1a13e 100644
--- a/go/src/parsefuse/parsefuse.go
+++ b/go/src/parsefuse/parsefuse.go
@@ -261,7 +261,7 @@ func (fmr *FUSEMsgReader20) readmsg() (dir byte, meta []interface{}, buf []byte)
 //
 
 const (
-	direntSize = int(unsafe.Sizeof(protogen.Dirent{}))
+	direntSize = 24 // int(unsafe.Sizeof(protogen.Dirent{}))
 	entryoutSize = int(unsafe.Sizeof(protogen.EntryOut{}))
 )
 
```

