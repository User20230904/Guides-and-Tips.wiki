On this one we expect you already have pihole installed.


### Install Knot Resolver

On Raspberry Pi OS (Raspbian), Knot Resolver is available in the official repositories.

    Update your package list:
    Bash

    sudo apt update

    Install the resolver and the root data package:
    Bash

    sudo apt install knot-resolver dns-root-data

### 2. Configure the Port (The "Conflict" Fix)

By default, Knot Resolver wants to use port 53. Your Pi-hole is already using port 53. We need to tell Knot to use 5335 instead.

    Open the config file:
    Bash

    sudo nano /etc/knot-resolver/kresd.conf

    Clear out anything in there and paste this exact configuration:
    Lua

    -- Listen only on localhost at port 5335
    net.listen('127.0.0.1', 5335, { kind = 'dns' })

    -- Load essential modules
    modules = {
        'hints > iterate', -- This enables root hints iteration
        'stats',           -- Provides internal stats
        'predict'          -- Learns your habits to pre-fetch DNS (faster!)
    }

    -- Set cache size (100MB is plenty for a home network)
    cache.size = 100 * MB

    Save and Exit: Press Ctrl+O, then Enter, then Ctrl+X.

### 3. Start the Service

Knot Resolver uses "instances." We need to enable instance number 1.

    Enable and Start the service:
    Bash

    sudo systemctl enable --now kresd@1.service

    Check the status:
    Bash

    sudo systemctl status kresd@1.service

    You should see a green "active (running)" message.

### 4. Test the Recursive Resolution

Before we tell Pi-hole to use it, let's make sure Knot can actually "talk" to the internet's root servers.

Run this command:
Bash

dig @127.0.0.1 -p 5335 google.com

    What to look for: In the output, you should see status: NOERROR and an ANSWER SECTION. If you see that, Knot is successfully browsing the root servers for you!

### 5. Connect Pi-hole to Knot Resolver

# # ### Now we point the "brain" (Pi-hole) to the "worker" (Knot).

    Open your Pi-hole web interface.

    Go to Settings -> DNS.

    On the right side, under Upstream DNS Servers:

        Uncheck everything (Google, Cloudflare, etc.).

        In the Custom 1 (IPv4) box, type: 127.0.0.1#5335

    Click Save at the bottom.

Why this is better

Instead of asking Google "Where is reddit.com?", your Pi now does this:

    Knot asks the Root Servers: "Who handles .com?"

    Knot asks the .com Servers: "Who handles reddit.com?"

    Knot asks the Reddit Servers: "What is your IP address?"

It’s private, and you are no longer dependent on a single big-tech DNS provider.


### Verification of DNSSEC

Since Knot handles DNSSEC out of the box, you just need to make sure it has the "Root Key" (the master key for the internet).

On Raspbian, this is usually handled by the dns-root-data package we installed earlier. Knot will look for it at /usr/share/dns/root.key. To be safe, you can explicitly point to it in your config:

    Open your config: sudo nano /etc/knot-resolver/kresd.conf

    Ensure this line is present (usually at the top or near your modules):
    Lua

    trust_anchors.add_file('/usr/share/dns/root.key')

    The "Auto-Update" trick: For Knot to update this key automatically (RFC 5011), it needs permission to write to that folder. Run these commands:  
    Bash

    sudo chgrp -R knot-resolver /usr/share/dns
    sudo chmod -R g+w /usr/share/dns



### So quick recap :

Fix the Working Directory

Open your configuration file:
sudo nano /etc/knot-resolver/kresd.conf

Add these two lines to the very top of the file. This forces Knot to use the correct system folder regardless of where you are standing when you start it:
Lua

-- Force the working directory and user
working_dir = '/var/lib/knot-resolver'
user('knot-resolver', 'knot-resolver')

-- The rest of your config follows...
net.listen('127.0.0.1', 5335)
modules = { 'hints > iterate', 'predict', 'stats' }
hints.root_file('/var/lib/knot-resolver/root.hints')
trust_anchors.add_file('/usr/share/dns/root.key', true)
cache.size = 100 * MB

### 2. Clean up the Permissions

Since it tried to start in /home/admin, it might have created some "junk" files with the wrong owners. Let's reset the correct folder:
Bash

# Ensure the directory exists
sudo mkdir -p /var/lib/knot-resolver

# Give Knot ownership
sudo chown -R knot-resolver:knot-resolver /var/lib/knot-resolver

# Clear any failed cache attempts
sudo rm -rf /var/lib/knot-resolver/cache

3. Start the Service Properly

Now, instead of running it manually from your home folder, let the system handle it. Systemd is configured to start Knot in the right place.
Bash

sudo systemctl daemon-reload
sudo systemctl restart kresd@1.service

4. Verify it's Running

Check the status. You want to see active (running):
Bash

systemctl status kresd@1.service

If it is running, test it from any folder with:
Bash

dig @127.0.0.1 -p 5335 google.com




### Updating automatically root hints :

1. Create the Update Script

We’ll create a small script that downloads the latest file and reloads Knot Resolver to apply it.

    Create the file:
    Bash

    sudo nano /usr/local/bin/update-knot-hints.sh

    Paste this inside:
    Bash

    #!/bin/bash
    # Download the latest root hints from Internic
    wget -O /var/lib/knot-resolver/root.hints https://www.internic.net/domain/named.root

    # Ensure the permissions are still correct
    chown knot-resolver:knot-resolver /var/lib/knot-resolver/root.hints

    # Reload Knot to use the new file
    systemctl restart kresd@1.service

    Make it executable:
    Bash

    sudo chmod +x /usr/local/bin/update-knot-hints.sh

2. Schedule the Update (Crontab)

Since root hints change so infrequently, updating once every 6 months is more than enough.

    Open the system crontab:
    Bash

    sudo crontab -e

    Add this line at the bottom (This runs it at 3:00 AM on the 1st of January and July):
    Bash

    0 3 1 1,7 * /usr/local/bin/update-knot-hints.sh >/dev/null 2>&1

3. A Note on DNSSEC (The "Other" Update)

While the hints are now automated, you should also ensure your DNSSEC Root Key is updated.

In your config, you pointed to /usr/share/dns/root.key. On Raspbian, this is updated by the system package dns-root-data. As long as you run your regular Pi updates (sudo apt update && sudo apt upgrade), your DNSSEC security keys will stay current automatically.
How to verify it's working

You can manually run your new script right now to make sure there are no errors:
Bash

sudo /usr/local/bin/update-knot-hints.sh


Test the resolution : dig @127.0.0.1 -p 5335 google.com