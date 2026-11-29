# No Internet Connection Troubleshooting Guide

## Overview

This guide explains how to troubleshoot a Windows computer that is connected to a network but cannot access the internet.

## Common Symptoms

- Websites do not load.

- The browser displays "No Internet Connection".

- Applications cannot connect to online services.

- The computer shows a connected network but has no internet access.

## Troubleshooting Steps

### 1. Check the Network Connection

- Confirm that Wi-Fi is enabled or the Ethernet cable is connected.

- Check whether other devices can access the internet using the same network.

- If other devices also have no internet, the issue may be with the router or internet service provider.

### 2. Restart the Network Equipment

- Turn off the router and modem.

- Wait approximately 30 seconds.

- Turn the equipment back on.

- Wait for the connection to become available.

- Test the internet connection again.

### 3. Restart the Computer

- Save any open work.

- Restart the computer.

- Reconnect to the network and test the connection.

### 4. Run the Windows Network Troubleshooter

- Open Settings.

- Navigate to System > Troubleshoot > Other troubleshooters.

- Find Network and Internet.

- Select Run, if available.

- Follow the instructions provided by Windows.

### 5. Check the IP Configuration

- Open Command Prompt.

- Type the following command and press Enter:

```cmd

ipconfig

```

- Check the network adapter's IPv4 address.

- An address beginning with 169.254 may indicate that the computer did not receive an IP address from the DHCP server.

### 6. Test Network Connectivity

Open Command Prompt and run:

```cmd

ping 8.8.8.8

```

- If replies are received, the computer can reach the internet using an IP address.

- If the request times out, there may be a network connectivity issue.

Next, test DNS resolution:

```cmd

nslookup google.com

```

- If the IP address test succeeds but DNS resolution fails, investigate the DNS configuration.

### 7. Renew the IP Address

In Command Prompt, run:

```cmd

ipconfig /release

ipconfig /renew

```

Test the connection again.

## Escalation

If the issue persists:

- Record the troubleshooting steps already performed.

- Document any error messages.

- Check whether other users are experiencing the same issue.

- Escalate the issue to the network administrator or internet service provider when necessary.

## Conclusion

Following these steps can help identify whether the problem is related to the computer, network configuration, DNS, router, or internet service provider.



