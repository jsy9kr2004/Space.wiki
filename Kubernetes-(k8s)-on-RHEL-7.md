Prerequisites
---
- One or more machines running one of:
    - Ubuntu 16.04+
    - Debian 9+
    - CentOS 7
    - Red Hat Enterprise Linux (RHEL) 7
    - Fedora 25+
    - HypriotOS v1.0.1+
    - Container Linux (tested with 1800.6.0)
- 2 GB or more of RAM per machine (any less will leave little room for your apps)
- 2 CPUs or more
- Full network connectivity between all machines in the cluster (public or private network is fine)
- Unique hostname, MAC address, and product_uuid for every node.
- Certain ports are open on your machines.
- Swap disabled. You MUST disable swap in order for the kubelet to work properly


- Minikube ( It is a single node kubernetes cluster) 
- Kops ( Multi node kubernetes setup into AWS ) 
- Kubeadm ( Multi Node Cluster in our own premises) 





[How to Install Kubernetes (k8s) 1.7 on CentOS 7 / RHEL 7](https://www.linuxtechi.com/install-kubernetes-1-7-centos7-rhel7/)


Trouble Shooting
---
- yum search cache 수행 시 결과가 나오지 않으며, yum repolist 수행시 아래와 같은 에러
> One of the configured repositories failed (Unknown),
> and yum doesn't have enough cached data to continue. At this point the only
> safe thing yum can do is fail. There are a few ways to work "fix" this:
>
>     1. Contact the upstream for the repository and get them to fix the problem.
>
>     2. Reconfigure the baseurl/etc. for the repository, to point to a working
>        upstream. This is most often useful if you are using a newer
>        distribution release than is supported by the repository (and the
>        packages for the previous distribution release still work).
>
>     3. Disable the repository, so yum won't use it by default. Yum will then
>        just ignore the repository until you permanently enable it again or use
>        --enablerepo for temporary usage:
>
>            yum-config-manager --disable <repoid>
>
>     4. Configure the failing repository to be skipped, if it is unavailable.
>        Note that yum will try to contact the repo. when it runs most commands,
>        so will have to try and fail each time (and thus. yum will be be much
>        slower). If it is a very temporary problem though, this is often a nice
>        compromise:
>
>            yum-config-manager --save --setopt=<repoid>.skip_if_unavailable=true
>
> Cannot retrieve metalink for repository: epel/x86_64. Please verify its path and try again

/etc/yum.repos.d/epel.repo 파일을 아래와 같이 편집  
metalink를 참조하는 mirrorlist를 주석처리하고, 그 위의 baseurl을 그대로 사용하도록 주석해제한다  
(내용에서는 mirrorlist로 되어 있으나, 실제 파일에서는 metalist 라는 이름으로 되어 있었음)

    [epel]
    name=Extra Packages for Enterprise Linux 6 - $basearch
    baseurl=http://download.fedoraproject.org/pub/epel/6/$basearch
    #mirrorlist=https://mirrors.fedoraproject.org/metalink?repo=epel-6&arch=$basearch
    failovermethod=priority
    enabled=1
    gpgcheck=1
    gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-6

[[출처] : Linux EPEL 설치 (metalink 에러 조치)](https://everydayminder.wordpress.com/2013/11/15/linux-epel-%EC%84%A4%EC%B9%98-metalink-%EC%97%90%EB%9F%AC-%EC%A1%B0%EC%B9%98/)


- yum 수행 시 http://www.cert.org/forensics/repository/centos/cert/7Server/x86_64/repodata/repomd.xml: [Errno 14] HTTPS Error 301 - Moved Permanently 에러 출력

/etc/yum.repos.d 에서 찾지 못한 링크 제거 이후 새로 repolist update
>    $ yum clean all  
>    $ yum repolist
