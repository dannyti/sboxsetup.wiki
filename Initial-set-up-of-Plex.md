
<h2>Basic System Resources</h2>
<p>System resources mainly depend on the type and number of devices that you are planning to connect with the server. So according to our requirements we will be using as following system resources and software for a standalone server.</p>
<table style="height: 181px;" width="666">
<tbody>
<tr>
<td colspan="2" width="670"><b>Plex Home Media Server</b></td>
</tr>
<tr>
<td width="236"><b>Base Operating System</b></td>
<td width="425">Ubuntu 15.04 / CentOS 7.1 / Fedora 22 Work Station</td>
</tr>
<tr>
<td width="236"><b>Plex Media Server</b></td>
<td width="425">Version 0.9.12.3.1173-937aac3</td>
</tr>
<tr>
<td width="236"><b>RAM and CPU</b></td>
<td width="425">1 GB  , 2.0 GHZ</td>
</tr>
<tr>
<td width="236"><b>Hard Disk</b></td>
<td width="425">30 GB</td>
</tr>
</tbody>
</table>
<h2>Plex Media Server 0.9.12.3 on Ubuntu 15.04</h2>
<p>We are now ready to start the installations process of Plex Media Server on Ubuntu so let’s start with the following steps to get it ready.<br />
<b>Step 1: System Update</b><br />
Login to your server with root privileges Make your that your system is upto date if not then do by using below command.</p>
<blockquote><p>root@ubuntu-15:~#apt-get update</p></blockquote>
<p><b>Step 2: Download the Latest Plex Media Server Package</b><br />
Create a new directory and download .deb plex Media Package in it from the official website of Plex for Ubuntu using wget command.</p>
<blockquote><p>root@ubuntu-15:~# cd /plex/<br />
root@ubuntu-15:/plex#<br />
root@ubuntu-15:/plex# wget https://downloads.plex.tv/plex-media-server/0.9.12.3.1173-937aac3/plexmediaserver_0.9.12.3.1173-937aac3_amd64.deb</p></blockquote>
<p><b>Step 3: Install the Debian Package of Plex Media Server</b><br />
Now within the same directory run following command to start installation of debian package and then check the status of plekmediaserver.</p>
<blockquote><p>root@ubuntu-15:/plex# dpkg -i plexmediaserver_0.9.12.3.1173-937aac3_amd64.deb</p></blockquote>
<blockquote><p>root@ubuntu-15:~# service plexmediaserver status</p></blockquote>
<p><a href="http://blog.linoxide.com/wp-content/uploads/2015/06/plex-status.png"><img class="aligncenter size-full wp-image-10928" src="http://blog.linoxide.com/wp-content/uploads/2015/06/plex-status.png" alt="Plexmediaserver Service" width="1260" height="211" /></a></p>
<h2>Plex Home Media Web App Setup on Ubuntu 15.04</h2>
<p>Let's open your web browser within your localhost network and open the Web Interface with your localhost IP and port 32400 and do following steps to configure it:</p>
<blockquote><p>http://172.25.10.179:32400/web<br />
http://localhost:32400/web</p></blockquote>
<p><b>Step 1:Sign UP before Login </b><br />
After you have access to the web interface of Plesk Media Server make sure to Sign Up and set your username email ID and Password to login as.</p>
<p><a href="http://blog.linoxide.com/wp-content/uploads/2015/06/PMS-Login.png"><img class="aligncenter size-full wp-image-10929" src="http://blog.linoxide.com/wp-content/uploads/2015/06/PMS-Login.png" alt="Plex Sign In" width="1073" height="603" /></a></p>
<p><b>Step 2: Enter Your Pin to Secure Your Plex Media Home User </b></p>
<p><a href="http://blog.linoxide.com/wp-content/uploads/2015/06/333.png"><img class="aligncenter size-full wp-image-10932" src="http://blog.linoxide.com/wp-content/uploads/2015/06/333.png" alt="Plex User Pin" width="608" height="354" /></a></p>
<p>Now you have successfully configured your user under Plex Home Media.</p>
<p><a href="http://blog.linoxide.com/wp-content/uploads/2015/06/3333.png"><img class="aligncenter size-full wp-image-10930" src="http://blog.linoxide.com/wp-content/uploads/2015/06/3333.png" alt="Welcome To Plex" width="1216" height="549" /></a></p>
<h2>Opening Plex Web App on Devices Other than Localhost Server</h2>
<p>As we have seen in our Plex media home page that it indicates that "You do not have permissions to access this server". Its because of we are on a different network than the Server computer.</p>
<p><a href="http://blog.linoxide.com/wp-content/uploads/2015/06/33.png"><img class="aligncenter size-full wp-image-10933" src="http://blog.linoxide.com/wp-content/uploads/2015/06/33.png" alt="Plex Server Permissions" width="1275" height="351" /></a></p>
<p>Now we need to resolve this permissions issue so that we can have access to server on the devices other than the hosted server by doing following setup.</p>
<h2>Setup SSH Tunnel for Windows System to access Linux Server</h2>
<p>First we need to set up a SSH tunnel so that we can access things as if they were local. This is only necessary for the initial setup.</p>
<p>If you are using Windows as your local system and server on Linux then we can setup SSH-Tunneling using Putty as shown.</p>
<p><a href="http://blog.linoxide.com/wp-content/uploads/2015/06/ssh-tunnel.png"><img class="aligncenter size-full wp-image-10934" src="http://blog.linoxide.com/wp-content/uploads/2015/06/ssh-tunnel.png" alt="Plex SSH Tunnel" width="458" height="437" /></a></p>
<p><b>Once you have the SSH tunnel set up:</b></p>
<p>Open your Web browser window and type following URL in the address bar.</p>
<blockquote><p>http://localhost:8888/web</p></blockquote>
<p>The browser will connect to the server and load the Plex Web App with same functionality as on local.<br />
Agree to the terms of Services and start<br />
<a href="http://blog.linoxide.com/wp-content/uploads/2015/06/5.png"><img class="aligncenter size-full wp-image-10935" src="http://blog.linoxide.com/wp-content/uploads/2015/06/5.png" alt="Agree to Plex term" width="1278" height="673" /></a></p>
<p>Now a fully functional Plex Home Media Server is ready to add new media libraries, channels, playlists etc.</p>
<p><a href="http://blog.linoxide.com/wp-content/uploads/2015/06/8.png"><img class="aligncenter size-full wp-image-10936" src="http://blog.linoxide.com/wp-content/uploads/2015/06/8.png" alt="PMS Settings" width="1214" height="683" /></a></p>
<h2>Plex Media Server 0.9.12.3 on CentOS 7.1</h2>
<p>We will follow the same steps on CentOS-7.1 that we did for the installation of Plex Home Media Server on Ubuntu 15.04.<br />
So lets start with Plex Media Servers Package Installation.</p>
<p><b>Step 1: Plex Media Server Installation</b></p>
<p>To install Plex Media Server on centOS 7.1 we need to download the .rpm package from the official website of Plex. So we will use wget command to download .rpm package for this purpose in a new directory.</p>
<blockquote><p>[root@linux-tutorials ~]# cd /plex<br />
[root@linux-tutorials plex]# wget https://downloads.plex.tv/plex-media-server/0.9.12.3.1173-937aac3/plexmediaserver-0.9.12.3.1173-937aac3.x86_64.rpm</p></blockquote>
<p><b>Step 2: Install .RPM Package</b></p>
<p>After completion of complete download package we will install this package using rpm command within the same direcory where we installed the .rpm package.</p>
<blockquote><p>[root@linux-tutorials plex]# ls<br />
plexmediaserver-0.9.12.3.1173-937aac3.x86_64.rpm<br />
[root@linux-tutorials plex]# rpm -i plexmediaserver-0.9.12.3.1173-937aac3.x86_64.rpm</p></blockquote>
<p><b>Step 3: Start Plexmediaservice</b><br />
We have successfully installed Plex Media Server Now we just need to restart its service and then enable it permanently.</p>
<blockquote><p>[root@linux-tutorials plex]# systemctl start plexmediaserver.service<br />
[root@linux-tutorials plex]# systemctl enable plexmediaserver.service<br />
[root@linux-tutorials plex]# systemctl status plexmediaserver.service</p></blockquote>
<h2>Plex Home Media Web App Setup on CentOS-7.1</h2>
<p>Now we just need to repeat all steps that we performed during the Web app setup of Ubuntu.<br />
So let's Open a new window in your web browser and access the Plex Media Server Web app using localhost or IP or your Plex server.</p>
<blockquote><p>http://172.20.3.174:32400/web<br />
http://localhost:32400/web</p></blockquote>
<p>Then to get full permissions on the server you need to repeat the steps to create the SSH-Tunnel.<br />
After signing up with new user account we will be able to access its all features and can add new users, add new libraries and setup it per our needs.</p>
<p><a href="http://blog.linoxide.com/wp-content/uploads/2015/06/plex-devices-centos.png"><img class="aligncenter size-full wp-image-10937" src="http://blog.linoxide.com/wp-content/uploads/2015/06/plex-devices-centos.png" alt="Plex Device Centos" width="1189" height="392" /></a></p>
<h2>Plex Media Server 0.9.12.3 on Fedora 22 Work Station</h2>
<p>The Basic steps to download and install Plex Media Server are the same as its we did for in CentOS 7.1.<br />
We just need to download its .rpm package and then install it with rpm command.</p>
<p><a href="http://blog.linoxide.com/wp-content/uploads/2015/06/plex-on-fedora.png"><img class="aligncenter size-full wp-image-10938" src="http://blog.linoxide.com/wp-content/uploads/2015/06/plex-on-fedora.png" alt="PMS Installation" width="655" height="390" /></a></p>
<h2>Plex Home Media Web App Setup on Fedora 22 Work Station</h2>
<p>We had setup Plex Media Server on the same host so we don't need to setup SSH-Tunnel in this time scenario. Just open the web browser in your Fedora 22 Workstation with default port 32400 of Plex Home Media Server and accept the Plex Terms of Services Agreement.</p>
<p><a href="http://blog.linoxide.com/wp-content/uploads/2015/06/Plex-Terms.png"><img class="aligncenter size-full wp-image-10939" src="http://blog.linoxide.com/wp-content/uploads/2015/06/Plex-Terms.png" alt="Plex Agreement" width="1251" height="634" /></a></p>
<p><b>Welcome to Plex Home Media Server on Fedora 22 Workstation</b></p>
<p>Lets login with your plex account and start with adding your libraries for your favorite movie channels , create your playlists, add your photos and enjoy with many other features of Plex Home Media Server.</p>
<p><a href="http://blog.linoxide.com/wp-content/uploads/2015/06/create-library.png"><img class="aligncenter size-full wp-image-10940" src="http://blog.linoxide.com/wp-content/uploads/2015/06/create-library.png" alt="Plex Add Libraries" width="1180" height="573" /></a></p>
