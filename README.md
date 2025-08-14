## Task 7: Use Netdata to Monitor System Resources

 ### Goal
 Use Docker to install Netdata and view container and system performance metrics.


 ### Tools Used: Docker Desktop (Windows) and Netdata (an open-source monitoring tool)

 ### Actions Taken
 1. Verified that the WSL2 backend was installed and operating on Docker Desktop.
 2. Pulled and ran Netdata container:
   ```bash
   docker run -d --name=netdata -p 19999:19999 netdata/netdata
 3. Accessed Netdata dashboard at http://localhost:19999 and took screenshot.

 4. Monitored CPU, memory, disk I/O, network traffic, and Docker container metrics.

 5. Explored alerts and chart panels for system health insights.

 6. Viewed logs inside container at /var/log/netdata using:
   ```bash
   docker exec -it netdata bash
   cd /var/log/netdata
   ls


 7. Stopped and removed container:
   ```bash
   docker stop netdata
    docker rm netdata