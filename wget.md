# wget checker

**Status**: blocked, no easy signature

**PR**: 
* [#435](https://github.com/intel/cve-bin-tool/pull/435)
* [#489](https://github.com/intel/cve-bin-tool/pull/489)

**VPkg** : `gnu, wget`

**CVE reference**: https://www.cvedetails.com/vulnerability-list/vendor_id-72/product_id-332/GNU-Wget.html

**Regex**: 

**guess_contains strings**: 
* `GNU Wget %s, a non-interactive network retriever` 
* `DEBUG output created by Wget %s on %s`

***


**Test Files**

**Real binary test**: 
* version: `1.11.2`
* src: https://kojipkgs.fedoraproject.org//packages/wget/1.11.2/1.fc10/x86_64/
* file: `wget-1.11.2-1.fc10.x86_64.rpm`

***
**Additional Comments**: 
* Wget has no one specific way of representing version.
Version of Wget in ubuntu is represented by wget-. format inside gcc flag argument.
while in centos rpm package of wget 1.12 it looks like this...
> 1.12
> gcc -DHAVE_CONFIG_H -DSYSTEM_WGETRC="/etc/wgetrc" -DLOCALEDIR="/usr/share/locale" -I. -I../lib -O2 -g -pipe -Wall -Wp,-D_FORTIFY_SOURCE=2 -fexceptions -fstack-protector --param=ssp-buffer-size=4 -m64 -mtune=generic -fno-strict-aliasing
> gcc -O2 -g -pipe -Wall -Wp,-D_FORTIFY_SOURCE=2 -fexceptions -fstack-protector --param=ssp-buffer-size=4 -m64 -mtune=generic -fno-strict-aliasing -Wl,-z,relro -lssl -lcrypto /usr/lib64/libssl.so /usr/lib64/libcrypto.so -ldl -lrt ftp-opie.o openssl.o http-ntlm.o gen-md5.o ../lib/libgnu.a 