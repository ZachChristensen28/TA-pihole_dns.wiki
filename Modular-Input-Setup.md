The TA-pihole_dns modular input will interact with the Pi-hole FTL API using GET requests. **Note**: The current Pi-hole HTTP API requires a plaintext API key passed as a parameter. 

```
Tested on: Pi-hole v5.2.4 Web Interface v5.4 FTL v5.7
Add-on Version: 1.3.0
```

**NOTE**: If you have previously setup the modular input prior to version 1.3.0 of this add-on, Please see [Updating to New Modular Inputs](https://github.com/ZachChristensen28/TA-pihole_dns/wiki/Updating-to-new-modular-Inputs) before proceeding. 

# Prerequisites

- Obtain API Credentials.
- FQDN/IP of the Pi-hole Instance(s).
- Splunk must be able to reach the Pi-hole server on port 80/tcp.

## Obtain API Credentials

If you are not using a password to log in to the Pi-hole web interface the following steps are not needed.

1. Log in to the Pi-hole web interface.
1. Navigate to Settings > API/Web Interface.
1. Click "Show API token."
1. Save this token for later steps.

# Setup Modular Input

## Create Account

At least one account is needed for the modular input to work.

1. Verify Prerequisites have been completed before proceeding. 
1. Log in to the Splunk web interface.
1. Navigate to the Pi-hole Add-on for Splunk > Configuration (Tab).
1. Add a new Account.
1. Enter a name for the account.
1. Enter the API key. **Note**: if you are not using a password to authenticate to your Pi-hole instance, enter any string here.
1. Enter the IP/FQDN of the Pi-hole instance.
1. Click add.

(Optional)
- Configure proxy
- Set logging level

## Create Input

1. Navigate to the Input tab.
2. Click "Create New Input"
3. (optional) Create input for System Summary Events:
  - This input will pull summary information including domains in database, version, and when gravity was last updated.
4. (optional) Create input for Filter Events:
  - This input will pull the configured regex and domain filters create in Pi-hole to block or allow domains.
5. For the selected input, enter a unique name, index, and an interval to run in seconds. min 300 (5 minutes).
6. Click add.

Once completed the modular input will immediately run. To verify open up a search and run a similar query:

```
index=<chosen index> sourcetype=pihole:*
```

# Troubleshooting

If no logs appear in the index you specified after configuring the input, use the following to troubleshoot.

1. Set the logging mode to "Debug" on the Configuration Tab.
1. Search the internal logs for errors:

```
index=_internal sourcetype="tapiholedns:log"
```

