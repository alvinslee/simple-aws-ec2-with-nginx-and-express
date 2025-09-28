This is a simple CloudFormation template for provisioning an Ubuntu 24.04 EC2 instance with a web application environment that uses NGINX as a reverse proxy for a Node.js Express API.

* Ubuntu 24.04 LTS operating system (latest LTS release)
* Nginx web server with reverse proxy configuration
* Node.js 20.x runtime environment
* Express API
* Dedicated /home/ubuntu/userdata folder for application data storage
* Systemd service for automatic API startup and recovery
* Security group with configurable SSH access restrictions
* Open HTTP (80), HTTPS (443), and API (3000) ports

## Create Stack

```
aws cloudformation create-stack \
  --stack-name MyUbuntuServer \
  --template-body file://path/to/your-template.yaml \
  --parameters \
      ParameterKey=KeyPairName,ParameterValue=your-keypair-name \
      ParameterKey=InstanceType,ParameterValue=t3.micro \
      ParameterKey=AllowedSSHCIDR,ParameterValue=your-ip-address/32 \
  --capabilities CAPABILITY_IAM
```

Replace the placeholders with your values:

* `MyUbuntuServer`: Your desired stack name
* `path/to/your-template.yaml`: The local path to your CloudFormation template file
* `your-keypair-name`: The name of an existing EC2 key pair you have access to
* `your-ip-address/32`: Your IP address followed by `/32` for security (e.g., `203.0.113.0/32`)

## Usage

Key checks to verify your EC2 setup is working correctly:

### NGINX Service

```
systemctl status nginx
```

```
curl localhost
```

### Express API

```
systemctl status express-api
curl localhost:3000
curl localhost:3000/health
curl localhost:3000/userdata
```

### Reverse Proxy

```
curl localhost/api
```

### Userdata Directory

```
ls -la /home/ubuntu/userdata
cat /home/ubuntu/userdata/welcome.txt
```

### Create Test File via API

```
curl -X POST localhost:3000/userdata/test
ls -la /home/ubuntu/userdata
```

### Check Logs for Issues

```
journalctl -u nginx
journalctl -u express-api
```

If everything works internally, verify external access by using your public IP in a browser.
