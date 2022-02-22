This article explains how to host a blog (built using some framework like Next.js) on a Raspberry Pi (RPi) via a tunnelling server in a public cloud (like DigitalOcean).

## Phase 0
- First test an end-2-end setup locally for a Next.js blog (static production build/export)
    - Caddy -> Tunneling server -> Tunnelling client -> Next.js blog
- If all good, proceed to next phase.

## Phase 1
- Register a dns name in a domain name provider (like Namecheap).
- Keep the Next.js blog static-prod build ready

- Of the various cloud providers tried so far, Digital Ocean’s Droplets are the simplest to get started with in terms of running your own Linux server in the cloud.
    - Create a Digital Ocean account via the referral link here :) - https://m.do.co/c/fef7c3e26d69
- Please refer to other pages in this wiki for suggestions with other clouds like Google Cloud.
 
- Create a Caddy Droplet within the same
    - https://marketplace.digitalocean.com/apps/caddy

- Copy the Next.js blog files over to `/tmp/blog` (via scp) on the Droplet
    - Change ownership to 'caddy' user/group to the content directory - this step is critical
    - `chown -R caddy:caddy /tmp/blog`

- Point the DNS A records of your domain to the static Public IP of the Droplet. Instructions below.
	
### Option#1 - Directly configure A record in Namecheap itself 

> - Continue to use “Namecheap BasicDNS”.
> - Go to “Advanced DNS” tab. Add the following.
> - Type -> A Record, Host -> @, Value -> IP address of Droplet
> - Remove any CNAME records

### Option#2 - Manage DNS records via DigitalOcean itself

> - Follow the steps outlined here https://docs.digitalocean.com/tutorials/dns-registrars/ 
> - After initial name server configuration, one can manage the DNS records from DigitalOcean networking panel itself. Have not tested it myself though.

- Update `/etc/caddy/Caddyfile` as follows.
    - Replace :80 with domain name
    - Change site root to `/tmp/blog`

- Reload caddy after the Caddyfile update
    - `systemctl reload caddy`

- Test the blog via Caddy and with https/domain 

## Phase 2
- Setup the Droplet to run the tunnelling server
    - Install python3.8
        - `apt install python3.8`
    - Install pip
        - `apt install python3-pip`
    - Install Pipenv
	- `python3.8 -m pip install pipenv`
    - Copy tunnelling server to Droplet
        - `scp -r tunnel-server root@Droplet-IP:/root/tunneling`
    - Run tunnelling server from Pipenv shell
        - **TODO** -> Change server.py from exposing WSS on `localhost` to `Droplet-IP`
- Replace the Next.js blog in the Droplet with the tunnelling server
    - Configure the reverse proxy in the Caddyfile to point to the tunnelling server
- Follow steps in this article to open up required port to host the Web Socket server
    - https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-with-ufw-on-ubuntu-18-04 
- Run the tunnelling client on a laptop and connect to the Droplet.
    - Change config.ini to point to the `Droplet-IP`.
- Install Caddy on laptop (if not already done)
- Run the Next.js blog (via Caddy) on the laptop behind the tunnelling client.

## Phase 3
- Copy the static blog content to `/home/pi/blog` on the RPi
- Install Caddy on the RPi (if not already done)
    - https://caddyserver.com/docs/install#debian-ubuntu-raspbian 
    - Default Caddyfile location on RPi -> `/etc/caddy/Caddyfile`
    - Configure Caddy to localhost port 9002
    - Configure root folder of Caddy to `/home/pi/blog` (provide relevant permissions to the folder)
    - Reload caddy after Caddyfile update
        - `systemctl reload caddy`
- Setup the RPi to run tunnelling client
    - Install pipenv
	- `python3 -m pip install pipenv`
    - Copy tunnelling server to RPi
        - `scp -r tunnel-client pi@RPi-host:/home/pi/tunneling`
- Run the tunnelling client on the RPi and connect to the Droplet.
    - Run the Next.js blog (via Caddy) on the RPi behind the tunnelling client.
- Test the blog via the domain/https and it should tunnel to the blog hosted (via Caddy) on the RPi.

## Reference
https://www.digitalocean.com/community/tutorials/how-to-host-a-website-with-caddy-on-ubuntu-18-04 

Setup automatic updates for Droplet
https://help.ubuntu.com/community/AutomaticSecurityUpdates