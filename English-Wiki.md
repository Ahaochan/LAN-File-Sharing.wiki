# LANFileSharing
Simple LAN file sharing system based on Tomcat.

# Introduction

This project is mainly used for mobile phone access to computer files, will need to share the file placed under the project can be.

**(Note that you can not put the WEB-INF folder)**

Mainly used for mobile phone online play computer video and other large storage files.

# required software
1. [Tomcat (Server)](http://tomcat.apache.org/)
2. [Java Environment (JDK)](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
3. [MX Player (Video Player)](https://play.google.com/store/apps/details?id=com.mxtech.videoplayer.ad)

# How to use
1. clone this project to your `Tomcat/webapps`
2. Configure Tomcat and Java environment variables
3. Turn off the firewall
4. Will need to share the file into the project, run `Tomcat/bin/startup.bat`
5. In the browser's address bar enter the Tomcat LAN ip, just like `http://ip:8080/LAN-File-Sharing`, copy the video link to the MX Player, select the network streaming media to play.

# License
GNU General Public License v3.0

Permissions of this strong copyleft license are conditioned on making available complete source code of licensed works and modifications, which include larger works using a licensed work, under the same license. Copyright and license notices must be preserved. Contributors provide an express grant of patent rights.