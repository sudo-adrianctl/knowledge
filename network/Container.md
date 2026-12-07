How to debugging Network Distoless container? 
	1. Use a temporary debugging container (recommend)
		`docker run --rm -it --network container:<container_name> nicolaka/netshoot`
		or 
		`docker run --rm -it --network <network_name> nicolaka/netshoot`
	2. Use **nsenter** 
		You can use host-installed networking tools inside the container's network namespace.
		First find PID of container
		 `PID=$(docker inspect -f '{{.State.Pid}}' <container_name>)`
		 Then run network command
		 `sudo nsenter -t "$PID" -n nslookup google.com`
	3. dd
