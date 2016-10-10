
[root@devops-srv hello-world]# make
gcc -static -Os -nostartfiles -fno-asynchronous-unwind-tables -o 'hola-mundo/hello' -D DOCKER_IMAGE='"hola-mundo"' -D DOCKER_GREETING="\"$(cat 'hola-mundo/greeting.txt')\"" 'hello.c'
/usr/bin/ld: cannot find -lc
collect2: error: ld returned 1 exit status
make: *** [hola-mundo/hello] Error 1

原因是本地没有安装静态库
[root@devops-srv hello-world]# yum install glibc-static.x86_64
Loaded plugins: fastestmirror, langpacks
base                                                                                                                                  | 3.6 kB  00:00:00     
dockerrepo                                                                                                                            | 2.9 kB  00:00:00     
extras              
