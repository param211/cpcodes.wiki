# nginx checker

**Status**: working

**PR**: [#516](https://github.com/intel/cve-bin-tool/pull/516)

**VPkg** : `nginx, nginx`

**CVE reference**: https://www.cvedetails.com/vulnerability-list/vendor_id-10048/product_id-17956/Nginx-Nginx.html

**Regex**: `nginx/([0-9]+\.[0-9]+\.[0-9]+)` 

**guess_contains strings**: 
* `NGINX environment variable` 
* `nginx was built with Session Tickets support`

***


**Test Files**

**Fake binary test**: 
* version `1.13.2`

**Real binary test**: 
* version: `1.8.0`
* src: https://kojipkgs.fedoraproject.org/packages/nginx/1.8.0/10.fc22/x86_64/
* file: `nginx-1.8.0-10.fc22.x86_64.rpm`

***
**Additional Comments**: add more real binary test files