## Registry Server
A root certificate needs to be installed to verify authenticity of the registry server -
```
mkdir -p /etc/docker/certs.d/$REGISTRY_NAME
cp $DOMAIN_CERT /etc/docker/certs.d/$REGISTRY_NAME/ca.crt
systemctl restart docker
```
Replace $DOMAIN_CERT with path of the root certificate. Now, append following line to the /etc/hosts file -
```
$REGISTRY_IP $REGISTRY_NAME
```
Here, replace $REGISTRY_IP with ip address of registry server.
