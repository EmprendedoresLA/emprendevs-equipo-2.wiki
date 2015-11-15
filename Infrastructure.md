#Infrastructure

### How to install CoreOS on Xenserver

Download CoreOS stable iso
```
wget http://stable.release.core-os.net/amd64-usr/current/coreos_production_iso_image.iso
```
After CoreOS boot execute
```
sudo coreos-install -d /dev/xvda -o xen -C stable -c cloud-config.yml
```


### How to run docker nginx:naxsi container
```
docker run -d --name nginx-1 -p 80:80 -p 443:443 -v /src/www:/usr/share/nginx/www -t nginx:naxsi
```
