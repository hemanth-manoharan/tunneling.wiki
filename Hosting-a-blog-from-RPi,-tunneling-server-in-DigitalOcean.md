This article explains how to host a blog (built using some framework like Nextjs) on RPi via a tunnelling server in a public cloud (like DigitalOcean)

## Phase 0
- First test an end-2-end setup locally for a Next js blog (static prod build)
    - Caddy -> Tunneling server -> Tunnelling client -> Next js blog
- If all good, proceed to next phase.

## Phase 1
- Register a dns name in Namecheap 
- Keep Next js blog static-prod build ready

- Of the various cloud providers tried so far, Digital Ocean’s Droplets are the simplest to get started with in terms of running your own Linux server in the cloud.
    - Create a Digital Ocean account via the referral link here :) - https://m.do.co/c/fef7c3e26d69 
- Create a Caddy Droplet within the same
    - https://marketplace.digitalocean.com/apps/caddy

- Copy Next js blog files to /tmp/blog (via scp)
    - Change ownership to caddy user/group to the content directory - this step is critical
    - chown -R caddy:caddy /tmp/blog

- Point the DNS A records of your domain to the static Public IP of the Droplet. Instructions here
	
### 	Option#1
	Directly configure A record in Namecheap itself. 
	Continue to use “Namecheap BasicDNS”.
	Go to “Advanced DNS” tab. Add the following.

	A record
	Type - A Record
	Host - @
	Value - <IP address of Droplet> 
	[Remove any CNAME records]

### 	Option#2

	https://docs.digitalocean.com/tutorials/dns-registrars/ 
	After initial name server configuration, manage the DNS records from DigitalOcean networking panel itself.
	Have not tested it myself though.

- Update /etc/caddy/Caddyfile to
    - Replace :80 with domain name
    - Change site root to /tmp/blog

- Reloading caddy after Caddyfile update
    - systemctl reload caddy

- Test the blog via Caddy and with https / domain 

## Phase 2
- Setup Droplet to run tunnelling server
    - Install python3.8
        - apt install python3.8
    - Install pip
        - apt install python3-pip
    - Install Pipenv
		- python3.8 -m pip install pipenv
    - Copy tunnelling server to Droplet
        - scp -r tunnel-server root@<Droplet IP>:/root/tunneling
    - Run tunnelling server from Pipenv shell
        - TODO -> Change server.py from exposing WSS on localhost to Droplet IP
- Replace the Next js blog in the droplet with the tunnelling server
    - Configure the reverse proxy in the Caddyfile to point to the tunnelling server
- Follow steps in this article to open up required port to host Web Socket server
    - https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-with-ufw-on-ubuntu-18-04 
- Run tunnelling client on laptop and connect to the Droplet.
    - Change config.ini to point to Droplet IP.
- Install Caddy on laptop (if not already done)
- Run the Next js blog (via Caddy) on laptop behind tunnelling client.

## Phase 3
- Copy static blog content to /home/pi/blog on RPi
- Install Caddy on RPi (if not already done)
    - https://caddyserver.com/docs/install#debian-ubuntu-raspbian 
    - Default Caddyfile location on RPi -> /etc/caddy/Caddyfile
    - Configure Caddy to localhost port 9002
    - Configure root folder of Caddy to /home/pi/blog (provide relevant permissions to the folder)
    - Reload caddy after Caddyfile update
        - systemctl reload caddy
- Setup the RPi to run tunnelling client
    - Install pipenv
		- python3 -m pip install pipenv
    - Copy tunnelling server to RPi
        - scp -r tunnel-client pi@<RPi host>:/home/pi/tunneling
- Run tunnelling client on RPi and connect to the Droplet.
    - Run the Next js blog (via Caddy) on RPi behind tunnelling client.
- Test the blog via the domain and it should tunnel to the blog hosted (via Caddy) on the RPi.

## Reference
https://www.digitalocean.com/community/tutorials/how-to-host-a-website-with-caddy-on-ubuntu-18-04 

Setup automatic updates for Droplet
https://help.ubuntu.com/community/AutomaticSecurityUpdates