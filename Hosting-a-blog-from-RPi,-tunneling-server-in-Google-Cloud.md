This article explains how to host a blog (built using some framework like Next.js) on a Raspberry Pi (RPi) via a tunnelling server in a public cloud (like Google Cloud).

## Phase 0
- First test an end-2-end setup locally for a Next js blog (static prod build)
    - Caddy -> Tunneling server -> Tunnelling client -> Next js blog
- If all good, proceed to next phase.

## Phase 1
- Register a dns name in a domain name provider (like Namecheap).
- Keep the Next.js blog static-prod build ready

- Please refer to other pages in this wiki for suggestions with other clouds like DigitalOcean. The steps for doing it in Google Cloud Platform (GCP) are a bit more involved but in terms of cost - it could turn out cheaper due to the Free Tier in the Google Cloud (GCP).

- The next set of steps explain how to create a VM in GCP and connecting to the same via SSH. 
    - Create VM.
        - VM settings - e2-micro and other GCP free-tier settings to keep costs low.
    - Setup “OS Login” for the VM instance https://cloud.google.com/compute/docs/instances/managing-instance-access
    - Generate SSH-keys if not done https://cloud.google.com/compute/docs/connect/create-ssh-keys 
    - Add SSH-keys to the VM instance https://cloud.google.com/compute/docs/connect/add-ssh-keys  Note down user name.
    - Reserving static IP address for GCP VM https://cloud.google.com/compute/docs/ip-addresses/reserve-static-external-ip-address 
    - Finally SSH to the VM instance from Terminal https://cloud.google.com/compute/docs/instances/connecting-advanced#thirdpartytools 

- Install Caddy on GCP VM
	https://caddyserver.com/docs/install#debian-ubuntu-raspbian 

- Open up port (443) in GCP VM
	https://stackoverflow.com/questions/21065922/how-to-open-a-specific-port-such-as-9090-in-google-compute-engine

- Copy Next js blog files to /tmp/blog (via scp)
    - Change ownership to caddy user/group to the content directory - this step is critical
    - chown -R caddy:caddy /tmp/blog

- Point the DNS A records of your domain to the static Public IP of the Droplet. Instructions here
	
> - Continue to use “Namecheap BasicDNS”.
> - Go to “Advanced DNS” tab. Add the following.
> - Type -> A Record, Host -> @, Value -> Static IP address of GCP VM
> - Remove any CNAME records

- Update /etc/caddy/Caddyfile to
    - Replace :80 with domain name
    - Change site root to /tmp/blog

- Reloading caddy after Caddyfile update
    - systemctl reload caddy

- Test the blog via Caddy and with https / domain

## Phase 2
- Setup the GCP VM to run the tunnelling server
    - Python3.8 not available at this time on GCP VM for Debian.
        - Continuing with Python 3.7.3
    - Install pip
        - apt install python3-pip
    - Install Pipenv
		- python3 -m pip install pipenv
    - Copy tunnelling server to the VM
        - scp -r tunnel-server user@<VM static IP>:/tmp
    - Run tunnelling server from Pipenv shell
        - Modify Pipfile to make Python version 3.7
        - Modify config to exposing WSS on VM internal IP (not external static IP)
- Replace the Next js blog in the VM with the tunnelling server
    - Configure the reverse proxy in the Caddyfile to point to the tunnelling server
- Follow steps in this article to open up required port to host Web Socket server
    - https://stackoverflow.com/questions/21065922/how-to-open-a-specific-port-such-as-9090-in-google-compute-engine
- Run tunnelling client on laptop and connect to the VM.
    - Change config.ini to point to VM static IP (external).
- Install Caddy on laptop (if not already done)
- Run the Next js blog (via Caddy) on laptop behind tunnelling client.
- Test the blog via https / domain 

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
- Run tunnelling client on RPi and connect to the GCP VM.
    - Run the Next js blog (via Caddy) on RPi behind tunnelling client.
- Test the blog via the domain and it should tunnel to the blog hosted (via Caddy) on the RPi.
