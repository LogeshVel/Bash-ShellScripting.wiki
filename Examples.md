# Data Filtering in Netstat command

Lets say we need to get the TCP and UDP ports that are listening in our local host, we can use ```netstat``` command.

## netstat

```netstat``` - Print network connections, routing tables, interface statistics, masquerade connections, and multicast memberships

cmd = ```netstat -nutl``` -n how numerical addresses, -u UDP, -t TCP, -l LISTENING ports

output

![image](https://user-images.githubusercontent.com/69865283/183118408-ff9ba9ee-edc9-48f8-8577-f46216ae59fd.png)

Here we have eleminate the first two line, then get the 4th column then get the ports.

```netstat -nutl | grep : | awk '{print $4}' | awk -F ":" '{print $NF}'```

**netstat -nutl** - cmd

**grep :** - eliminates the headers which don't have the : 

**awk '{print $4}'** - get the 4th Field

**awk -F ":" '{print $NF}** - separate the host and port using **:** as the FS and then get the last Field using **$NF**

![image](https://user-images.githubusercontent.com/69865283/183118927-46403ae8-dcd1-44ca-adab-e44881d36a2e.png)






