## Follow the following steps to setup Web-Access of Plex Media server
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
<p>If you are using Windows as your local system and server on Linux then we can setup SSH-Tunneling using Putty as shown and then connect the ssh to your server</p>
<p><a href="http://blog.linoxide.com/wp-content/uploads/2015/06/ssh-tunnel.png"><img class="aligncenter size-full wp-image-10934" src="http://blog.linoxide.com/wp-content/uploads/2015/06/ssh-tunnel.png" alt="Plex SSH Tunnel" width="458" height="437" /></a></p>
<p><b>Once you have the SSH tunnel set up:</b></p>
<p>Open your Web browser window and type following URL in the address bar.</p>
<blockquote><p>http://localhost:8888/web</p></blockquote>
<p>The browser will connect to the server and load the Plex Web App with same functionality as on local.<br />
Agree to the terms of Services and start<br />
<a href="http://blog.linoxide.com/wp-content/uploads/2015/06/5.png"><img class="aligncenter size-full wp-image-10935" src="http://blog.linoxide.com/wp-content/uploads/2015/06/5.png" alt="Agree to Plex term" width="1278" height="673" /></a></p>
<p>Now a Web-Accessible fully functional Plex Home Media Server is ready to add new media libraries, channels, playlists etc.</p>
<p><a href="http://blog.linoxide.com/wp-content/uploads/2015/06/8.png"><img class="aligncenter size-full wp-image-10936" src="http://blog.linoxide.com/wp-content/uploads/2015/06/8.png" alt="PMS Settings" width="1214" height="683" /></a></p>
