<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">



<html xmlns="http://www.w3.org/1999/xhtml">



<head profile="http://gmpg.org/xfn/11">



<meta http-equiv="Content-Type" content="text/html; charset=UTF-8" />











<meta name="viewport" content="width=device-width, initial-scale=1.0"/>



<link rel="pingback" href="http://linoxide.com/xmlrpc.php" />



<!--[if lt IE 9]>

<script src="http://css3-mediaqueries-js.googlecode.com/svn/trunk/css3-mediaqueries.js"></script>

<![endif]-->







<!-- This site is optimized with the Yoast SEO plugin v2.3.4 - https://yoast.com/wordpress/plugins/seo/ -->
<link type="text/css" media="screen" href="http://blog.linoxide.com/wp-content/cache/autoptimize/css/autoptimize_bf084835573a8bbf1ed021d39aff8d98.css" rel="stylesheet" /><link type="text/css" media="all" href="http://blog.linoxide.com/wp-content/cache/autoptimize/css/autoptimize_e7bb7585c147092399ad061b5e86aac1.css" rel="stylesheet" /><title>Install Plex Media Server On Ubuntu / CentOS 7.1 / Fedora 22</title>
<meta name="description" content="A step by step to guide to setup your Plex Home Media Server On cross platforms of major linux distributions Ubuntu, CentOS and Fedora"/>
<link rel="canonical" href="http://linoxide.com/tools/install-plex-media-server-ubuntu-centos-7-1-fedora-22/" />
<link rel="publisher" href="https://plus.google.com/Linoxide/posts"/>
<meta property="og:locale" content="en_US" />
<meta property="og:type" content="article" />
<meta property="og:title" content="Install Plex Media Server On Ubuntu / CentOS 7.1 / Fedora 22" />
<meta property="og:description" content="A step by step to guide to setup your Plex Home Media Server On cross platforms of major linux distributions Ubuntu, CentOS and Fedora" />
<meta property="og:url" content="http://linoxide.com/tools/install-plex-media-server-ubuntu-centos-7-1-fedora-22/" />
<meta property="og:site_name" content="LinOxide" />
<meta property="article:section" content="LINUX HOWTO" />
<meta property="article:published_time" content="2015-06-15T03:00:41+00:00" />
<meta property="article:modified_time" content="2015-06-14T23:18:50+00:00" />
<meta property="og:updated_time" content="2015-06-14T23:18:50+00:00" />
<meta property="og:image" content="http://blog.linoxide.com/wp-content/uploads/2015/06/plex-status.png" />
<meta property="og:image" content="http://blog.linoxide.com/wp-content/uploads/2015/06/PMS-Login.png" />
<meta property="og:image" content="http://blog.linoxide.com/wp-content/uploads/2015/06/333.png" />
<meta property="og:image" content="http://blog.linoxide.com/wp-content/uploads/2015/06/3333.png" />
<meta property="og:image" content="http://blog.linoxide.com/wp-content/uploads/2015/06/33.png" />
<meta property="og:image" content="http://blog.linoxide.com/wp-content/uploads/2015/06/ssh-tunnel.png" />
<meta property="og:image" content="http://blog.linoxide.com/wp-content/uploads/2015/06/5.png" />
<meta property="og:image" content="http://blog.linoxide.com/wp-content/uploads/2015/06/8.png" />
<meta property="og:image" content="http://blog.linoxide.com/wp-content/uploads/2015/06/plex-devices-centos.png" />
<meta property="og:image" content="http://blog.linoxide.com/wp-content/uploads/2015/06/plex-on-fedora.png" />
<meta property="og:image" content="http://blog.linoxide.com/wp-content/uploads/2015/06/Plex-Terms.png" />
<meta property="og:image" content="http://blog.linoxide.com/wp-content/uploads/2015/06/create-library.png" />
<!-- / Yoast SEO plugin. -->

<link rel="alternate" type="application/rss+xml" title="LinOxide &raquo; Feed" href="http://linoxide.com/feed/" />
<link rel="alternate" type="application/rss+xml" title="LinOxide &raquo; Comments Feed" href="http://linoxide.com/comments/feed/" />
<link rel="alternate" type="application/rss+xml" title="LinOxide &raquo; Install Plex Media Server On Ubuntu / CentOS 7.1 / Fedora 22 Comments Feed" href="http://linoxide.com/tools/install-plex-media-server-ubuntu-centos-7-1-fedora-22/feed/" />
		
		


<link rel='stylesheet' id='cresta-social-googlefonts-css'  href='http://fonts.googleapis.com/css?family=Noto+Sans%3A400%2C700&#038;ver=4.2.2' type='text/css' media='all' />





<link rel='stylesheet' id='sccss_style-css'  href='http://linoxide.com?sccss=1&#038;ver=4.2.2' type='text/css' media='all' />





<link rel="EditURI" type="application/rsd+xml" title="RSD" href="http://linoxide.com/xmlrpc.php?rsd" />
<link rel="wlwmanifest" type="application/wlwmanifest+xml" href="http://linoxide.com/wp-includes/wlwmanifest.xml" /> 
<meta name="generator" content="WordPress 4.2.2" />
<link rel='shortlink' href='http://linoxide.com/?p=10927' />
<script type="text/javascript">
	window._wp_rp_static_base_url = 'https://wprp.zemanta.com/static/';
	window._wp_rp_wp_ajax_url = "http://linoxide.com/wp-admin/admin-ajax.php";
	window._wp_rp_plugin_version = '3.5.4';
	window._wp_rp_post_id = '10927';
	window._wp_rp_num_rel_posts = '10';
	window._wp_rp_thumbnails = false;
	window._wp_rp_post_title = 'Install+Plex+Media+Server+On+Ubuntu+%2F+CentOS+7.1+%2F+Fedora+22';
	window._wp_rp_post_tags = ['linux+howto', 'open+source+tools', 'fedora', 'media', 'articl', 'stream', 'cento', 'softwar', 'server', 'system', 'app', 'resourc', 'linux', 'central', 'home', 'ubuntu', 'devic'];
	window._wp_rp_promoted_content = true;
</script>


<!-- Alternate Stylesheet -->


<!-- Custom Styles from Theme Setting Page -->


<!-- Styles from custom.css -->


				<!-- WordPress Popular Posts v3.2.3 -->
				
				<!-- End WordPress Popular Posts v3.2.3 -->
				
<!-- Dynamic Widgets by QURL - http://www.qurl.nl //-->



</head>



<body class="single single-post postid-10927 single-format-standard c-sw">






<div id="outer-wrap">





























	<div id="wrap">



		<div id="header">

			<div id="head-content" class="clearfix">

				
					<div id="logo">

						<a href="http://linoxide.com" title="LinOxide"><img src="http://blog.linoxide.com/linoxide-banner.jpg" alt="LinOxide" /></a>

					</div>

				
				<div class="head-banner468">
	<script async src="//pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script>
<!-- Leaderboard (728 x 90) - Linux - Top Banner -->
<ins class="adsbygoogle"
     style="display:inline-block;width:728px;height:90px"
     data-ad-client="ca-pub-1379683195607621"
     data-ad-slot="5837233606"></ins>
<script>
(adsbygoogle = window.adsbygoogle || []).push({});
</script></div>

			</div>

		</div>



		<div id="topnav">

			<div class="limit clearfix">

				
					<ul class="clearfix">

						<li id="menu-item-3838" class="menu-item menu-item-type-custom menu-item-object-custom menu-item-3838"><a href="http://www.linoxide.com">HOME</a></li>
<li id="menu-item-3855" class="menu-item menu-item-type-taxonomy menu-item-object-category current-post-ancestor current-menu-parent current-post-parent menu-item-3855"><a href="http://linoxide.com/category/linux-how-to/">LINUX HOWTO</a></li>
<li id="menu-item-10470" class="menu-item menu-item-type-taxonomy menu-item-object-category menu-item-10470"><a href="http://linoxide.com/category/linux-command/">LINUX COMMANDS</a></li>
<li id="menu-item-3856" class="menu-item menu-item-type-taxonomy menu-item-object-category menu-item-3856"><a href="http://linoxide.com/category/ubuntu-how-to/">UBUNTU HOWTO</a></li>
<li id="menu-item-5784" class="menu-item menu-item-type-taxonomy menu-item-object-category menu-item-5784"><a href="http://linoxide.com/category/linux-shell-script/">SHELL SCRIPTS</a></li>

						<li class="searchform"><form id="searchform" method="get" action="http://linoxide.com/" ><input type="text" value="Enter Search Terms" onfocus="if (this.value == 'Enter Search Terms') {this.value = '';}" onblur="if (this.value == '') {this.value = 'Enter Search Terms';}" size="18" maxlength="50" name="s" id="searchfield" /><input type="submit" value="search" id="submitbutton" /></form>
</li>

					</ul>

				
			</div>

		</div>



		


<p></p>



<div class="breadcrumbs">



    <!-- Breadcrumb NavXT 5.2.0 -->
<a title="Go to the LINUX HOWTO category archives." href="http://linoxide.com/category/linux-how-to/" class="taxonomy category">LINUX HOWTO</a> &gt; Install Plex Media Server On Ubuntu / CentOS 7.1 / Fedora 22<div class="txtads"> <script async src="//pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script>

<ins class="adsbygoogle"
     style="display:inline-block;width:468px;height:15px"
     data-ad-client="ca-pub-1379683195607621"
     data-ad-slot="2617828102"></ins>
<script>
(adsbygoogle = window.adsbygoogle || []).push({});
</script></div>


</div>


	


	


	<div id="page" class="clearfix">



		<div id="contentleft">



			


			


			


			<div id="content" class="maincontent">



				


				





				<div class="singlepost">



					<div class="post" id="post-main-10927">



						<div class="entry">



							<h1 class="post-title single"><a href="http://linoxide.com/tools/install-plex-media-server-ubuntu-centos-7-1-fedora-22/" rel="bookmark" title="Permanent Link to Install Plex Media Server On Ubuntu / CentOS 7.1 / Fedora 22">Install Plex Media Server On Ubuntu / CentOS 7.1 / Fedora 22</a></h1>



							<div class="meta single">

	<span class="meta-date">
		June 15, 2015 | 
	</span> 

	<span class="meta-author">
		By <a href="http://linoxide.com/author/kashifs/" title="Posts by Kashif Siddique" rel="author">Kashif Siddique</a> in <a href="http://linoxide.com/category/linux-how-to/" rel="category tag">LINUX HOWTO</a>, <a href="http://linoxide.com/category/tools/" rel="category tag">OPEN SOURCE TOOLS</a>	</span>

		<span class="meta-comments">
		 | <a href="http://linoxide.com/tools/install-plex-media-server-ubuntu-centos-7-1-fedora-22/#comments" rel="bookmark" title="Comments for Install Plex Media Server On Ubuntu / CentOS 7.1 / Fedora 22">Reply</a>
	</span>
	
	<span class="readmore">
		<a href="http://linoxide.com/tools/install-plex-media-server-ubuntu-centos-7-1-fedora-22/" rel="nofollow" title="Permanent Link to Install Plex Media Server On Ubuntu / CentOS 7.1 / Fedora 22">More</a>
	</span>

</div>


							


							<p>In this article we will show you how easily you can setup Plex Home Media Server on major Linux distributions with their latest releases.  After its successful installation of Plex you will be able to use your centralized home media playback system that streams its media to many Plex player Apps and the Plex Home will allows you to setup your environment by adding your devices and to setup a group of users that all can use Plex Together. So let’s start its installation first on Ubuntu 15.04.</p>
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
<h2>Conclusion</h2>
<p>We had successfully installed and configured Plex Media Server on Major Linux Distributions. So, Plex Home Media Server has always been a best choice for media management. Its so simple to setup on cross platform as we did for Ubuntu, CentOS and Fedora. It has simplifies the tasks of organizing your media content and streaming to other computers and devices then to share it with your friends.</p>

<div style="font-size:0px;height:0px;line-height:0px;margin:0;padding:0;clear:both"></div>
<div class="wp_rp_wrap  wp_rp_vertical_m" id="wp_rp_first"><div class="wp_rp_content"><h3 class="related_post_title">You might also like</h3><ul class="related_post wp_rp"><li data-position="0" data-poid="in-8658" data-post-type="none" ><a href="http://linoxide.com/linux-how-to/plex-media-server-linux/" class="wp_rp_title">How to Setup Plex Amazing Media Server on Linux</a></li><li data-position="1" data-poid="in-10087" data-post-type="none" ><a href="http://linoxide.com/linux-how-to/install-centos-7-1/" class="wp_rp_title">How to Install CentOS 7.1 Step by Step and See whats Inside</a></li><li data-position="2" data-poid="in-10887" data-post-type="none" ><a href="http://linoxide.com/tools/configure-elasticsearch-logstash-kibana-ubuntu-15-04/" class="wp_rp_title">Howto Configure Elasticsearch, Logstash &#038; Kibana on Ubuntu 15.04</a></li><li data-position="3" data-poid="in-11178" data-post-type="none" ><a href="http://linoxide.com/monitoring-2/setup-smokeping-latency-monitoring-ubuntu-15-04/" class="wp_rp_title">How to Setup smokePing for Latency Monitoring on Ubuntu 15.04</a></li><li data-position="4" data-poid="in-6111" data-post-type="none" ><a href="http://linoxide.com/ubuntu-how-to/genymotion-emulator-android-apps/" class="wp_rp_title">Genymotion Emulator &#8211; Running Android Apps in Ubuntu</a></li><li data-position="5" data-poid="in-531" data-post-type="none" ><a href="http://linoxide.com/tools/how-to-install-rpmforge-centos/" class="wp_rp_title">Rpmforge Repo : How To Install And Set Yum Priority</a></li><li data-position="6" data-poid="in-6349" data-post-type="none" ><a href="http://linoxide.com/tools/simple-chat-netcat-linux/" class="wp_rp_title">How To Create A Simple Chat With netcat In Linux</a></li><li data-position="7" data-poid="in-8231" data-post-type="none" ><a href="http://linoxide.com/tools/sysdig-performance-linux-tool/" class="wp_rp_title">Sysdig &#8211; A Tool to Capture Linux System State and Activities</a></li><li data-position="8" data-poid="in-6156" data-post-type="none" ><a href="http://linoxide.com/ubuntu-how-to/install-genymotion-android-emulator-ubuntu/" class="wp_rp_title">How to Install and Use Genymotion Android Emulator In Ubuntu</a></li><li data-position="9" data-poid="in-7637" data-post-type="none" ><a href="http://linoxide.com/tools/clusterssh-multiple-ssh/" class="wp_rp_title">ClusterSSH &#8211; Manage multiple ssh session at the same Time</a></li></ul></div></div>

















<p></p>



<div id="fb-root"></div>




<script>
var screenWidth = window.innerWidth;
//document.write('<div class="fb-iframelike" style="overflow: hidden;margin:10px 0px !important; "><div class="fb-like" data-href="http://www.facebook.com/pages/Linux-Technical-Website/261363770562299" data-send="true" data-width="' + screenWidth + '" data-show-faces="true"></div></div>');

if(screenWidth > 321){
document.write('<div class="fb-iframelike" style="overflow: hidden;margin:10px 0px !important; "><div class="fb-like" data-href="http://www.facebook.com/pages/Linux-Technical-Website/261363770562299" data-send="true" data-width="' + screenWidth + '" data-show-faces="true"></div></div>');

}else{
document.write('<div class="fb-iframelike" style="display: none !important; "><div class="fb-like" data-href="http://www.facebook.com/pages/Linux-Technical-Website/261363770562299" data-send="true" data-width="' + screenWidth + '" data-show-faces="true"></div></div>');

}
</script> 


<p></p>







							<div style="clear:both;"></div>



							


							
							<p class="cats"><strong>Category</strong>: <a href="http://linoxide.com/category/linux-how-to/" rel="category tag">LINUX HOWTO</a>, <a href="http://linoxide.com/category/tools/" rel="category tag">OPEN SOURCE TOOLS</a></p>



						</div>



						


						

<div class="navigation clearfix">
	<div class="alignleft single">
		<div>Previous Article</div>  <a href="http://linoxide.com/tools/phpmyadmin-install-configure-nginx-on-centos-7/" rel="prev">PhpMyAdmin Install and Configure with Nginx on CentOS 7.x</a>	</div>
	<div class="alignright single">
		<div>Next Article</div>  <a href="http://linoxide.com/file-system/install-configure-glusterfs-centos-7-aarch64/" rel="next">Install and Configure GlusterFS in CentOS 7 on AArch64</a> 	</div>
</div>
						
<!-- You can start editing here. -->

<div class="allcomments">


			<!-- If comments are open, but there are no comments. -->

	 

</div>


	<div id="respond">

								<div id="respond" class="comment-respond">
				<h3 id="reply-title" class="comment-reply-title">Leave a Reply <small><a rel="nofollow" id="cancel-comment-reply-link" href="/tools/install-plex-media-server-ubuntu-centos-7-1-fedora-22/#respond" style="display:none;">Cancel reply</a></small></h3>
									<form action="http://linoxide.com/wp-comments-post.php" method="post" id="commentform" class="comment-form">
																										<p class="comment-form-author"><input id="author" name="author" type="text" tabindex="1" value="" size="40" /><label for="author">Name( required )</label> </p>
<p class="comment-form-email"><input id="email" name="email" type="text" tabindex="2" value="" size="40" /><label for="email">Email ( required; will not be published )</label> </p>
<p class="comment-form-url"><input id="url" name="url" type="text" tabindex="3" value="" size="40" /><label for="url">Website</label></p>
<p id="commentquiz" style="clear:both">
<strong>Commenting Policy:</strong><br>
Promotion of your products ? Comment gets deleted. <br>
All comments are subject to moderation. <br>
<label for="quiz">Which OS use linux kernel, windows or redhat </label><input type="text" name="quiz" id="quiz" size="22" tabindex="4" value="" />
</p>												<p class="comment-form-comment"><textarea id="comment" name="comment" tabindex="4" cols="100%" rows="10" aria-required="true"></textarea></p>						
						<p class="form-submit"><input name="submit" type="submit" id="submit" class="submit" value="Submit Comment" /> <input type='hidden' name='comment_post_ID' value='10927' id='comment_post_ID' />
<input type='hidden' name='comment_parent' id='comment_parent' value='0' />
</p>					</form>
							</div><!-- #respond -->
				</div>




					</div>



					


				</div>






			</div>



			


		</div>




		<div id="contentright">

			<div id="sidebar" class="clearfix">
				<div id="banner300-widget-28" class="widget banner300"><div class="widget-wrap"><script async src="//pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script>
<!-- Rectangle 336x280 - Linux - Blog Sidebar Right Top -->
<ins class="adsbygoogle"
     style="display:inline-block;width:336px;height:280px"
     data-ad-client="ca-pub-1379683195607621"
     data-ad-slot="8461483700"></ins>
<script>
(adsbygoogle = window.adsbygoogle || []).push({});
</script>
</div></div><div id="mc4wp_widget-3" class="widget widget_mc4wp_widget"><div class="widget-wrap"><!-- MailChimp for WordPress v2.3.8 - https://wordpress.org/plugins/mailchimp-for-wp/ --><div id="mc4wp-form-1" class="form mc4wp-form"><form method="post"><div class="textwidget">
<div class="feedwidgetdiv">
<h4>GET ARTICLES BY EMAIL</h4>
<p>Join <b style="color:#EC9C3B;">10000+</b> Linux Fans</p>
<div>


<input type="email" name="EMAIL" placeholder="Enter Your Email *" required="required">
<input type="submit" class="feedsubmit" value="Subscribe">

</div>
</div></div><div style="position: absolute; left:-5000px;"><input type="text" name="_mc4wp_required_but_not_really" value="" tabindex="-1" /></div><input type="hidden" name="_mc4wp_timestamp" value="1441746418" /><input type="hidden" name="_mc4wp_form_id" value="0" /><input type="hidden" name="_mc4wp_form_element_id" value="mc4wp-form-1" /><input type="hidden" name="_mc4wp_form_submit" value="1" /><input type="hidden" name="_mc4wp_form_nonce" value="d7cf388705" /></form></div><!-- / MailChimp for WordPress Plugin --></div></div><div id="banner300-widget-25" class="widget banner300"><div class="widget-wrap"><script async src="//pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script>
<!-- Wide Skyscraper 300 x 600 Linux -->
<ins class="adsbygoogle"
     style="display:inline-block;width:300px;height:600px"
     data-ad-client="ca-pub-1379683195607621"
     data-ad-slot="5506076901"></ins>
<script>
(adsbygoogle = window.adsbygoogle || []).push({});
</script></div></div>
<!-- WordPress Popular Posts Plugin v3.2.3 [W] [all] [comments] [regular] -->
<div id="wpp-2" class="widget popular-posts"><div class="widget-wrap">
<h3 class="widgettitle"><span>Popular Posts</span></h3>
<ul class="wpp-list">
<li><a href="http://linoxide.com/linux-command/linux-commands-cheat-sheet/" title="Linux Commands Cheat Sheet in Black &amp; White" class="wpp-post-title" target="_self">Linux Commands Cheat Sheet in Black &#038; White</a> </li>
<li><a href="http://linoxide.com/linux-command/systemd-vs-sysvinit-cheatsheet/" title="Colourful ! systemd vs sysVinit Linux Cheatsheet" class="wpp-post-title" target="_self">Colourful ! systemd vs sysVinit Linux Cheatsheet</a> </li>
<li><a href="http://linoxide.com/monitoring-2/ntopng-network-monitoring-tool/" title="Linux ntopng - Network Monitoring Tool Installation (Screenshots)" class="wpp-post-title" target="_self">Linux ntopng - Network Monitoring Tool Installation (Screenshots)</a> </li>
<li><a href="http://linoxide.com/how-tos/ipsec-vpn-gateway-gateway-using-strongswan/" title="Intro to Configure IPsec VPN (Gateway-to-Gateway ) using Strongswan" class="wpp-post-title" target="_self">Intro to Configure IPsec VPN (Gateway-to-Gateway ) using Strongswan</a> </li>
<li><a href="http://linoxide.com/linux-shell-script/shell-script-check-linux-system-health/" title="Shell Script to Check Linux System Health" class="wpp-post-title" target="_self">Shell Script to Check Linux System Health</a> </li>
<li><a href="http://linoxide.com/linux-how-to/install-gnome-3-16-ubuntu-mint-arch-linux/" title="How to Install GNOME 3.16 On Ubuntu, Mint and Arch Linux" class="wpp-post-title" target="_self">How to Install GNOME 3.16 On Ubuntu, Mint and Arch Linux</a> </li>
<li><a href="http://linoxide.com/how-tos/centos-7-step-by-step-screenshots/" title="How to Install CentOS 7 Step by Step with Screenshots" class="wpp-post-title" target="_self">How to Install CentOS 7 Step by Step with Screenshots</a> </li>
<li><a href="http://linoxide.com/ubuntu-how-to/setup-rtorrent-rutorrent/" title="How to Install / Setup rtorrent and rutorrent in CentOS / Ubuntu" class="wpp-post-title" target="_self">How to Install / Setup rtorrent and rutorrent in CentOS / Ubuntu</a> </li>
<li><a href="http://linoxide.com/linux-how-to/vivaldi-multi-platform-browser-linux/" title="Install Vivaldi in Linux - Awesome Multi Platform Browser" class="wpp-post-title" target="_self">Install Vivaldi in Linux - Awesome Multi Platform Browser</a> </li>
<li><a href="http://linoxide.com/linux-command/use-ip-command-linux/" title="How To Use Ip Command In Linux with Examples" class="wpp-post-title" target="_self">How To Use Ip Command In Linux with Examples</a> </li>
<li><a href="http://linoxide.com/storage/scandetect-luns-redhat-linux-outputs-remember/" title="How To Scan / Detect New Luns In Redhat Linux &amp; Outputs To Remember" class="wpp-post-title" target="_self">How To Scan / Detect New Luns In Redhat Linux &#038; Outputs To Remember</a> </li>
<li><a href="http://linoxide.com/how-tos/install-configure-nagios-centos-7/" title="How to Install and Configure Nagios 4.0.7 on CentOS 7.0" class="wpp-post-title" target="_self">How to Install and Configure Nagios 4.0.7 on CentOS 7.0</a> </li>
<li><a href="http://linoxide.com/linux-command/change-hostname-in-rhel-centos-7/" title="How to Change Hostname in RHEL / CentOS 7.0" class="wpp-post-title" target="_self">How to Change Hostname in RHEL / CentOS 7.0</a> </li>
<li><a href="http://linoxide.com/linux-how-to/install-apache-svn-subversion-centos-7/" title="How to Install Apache SVN (Subversion) on CentOS 7.x / RHEL 7.x" class="wpp-post-title" target="_self">How to Install Apache SVN (Subversion) on CentOS 7.x / RHEL 7.x</a> </li>
<li><a href="http://linoxide.com/linux-command/linux-top-command-examples-screenshots/" title="Unbelievable ! 30 Linux TOP Command Examples With Screenshots" class="wpp-post-title" target="_self">Unbelievable ! 30 Linux TOP Command Examples With Screenshots</a> </li>

</ul>
</div></div>
<!-- End WordPress Popular Posts Plugin v3.2.3 -->
<div id="banner300-widget-21" class="widget banner300"><div class="widget-wrap">

<div class="g-page" data-width="301" data-href="//plus.google.com/u/0/116824676284814557701" data-theme="dark" data-layout="landscape" data-rel="publisher"></div></div></div>			</div>

			<div id="sidebar-bottom" class="clearfix">

				<div id="sidebar-bottom-left">
														</div>

				<div id="sidebar-bottom-right">
														</div>

			</div>

		</div>




	</div>



	


</div>






<div id="footer">

<div class="footerwidgets">

<div class="footerwidgetdiv">
<h4>About</h4>
<div>
<ul class="footer-links"><li ><a href="/about/">About us</a></li>
<li><a href="/contact-us/">Contact Us</a></li>
<li><a href="/privacy-policy/">Privacy</a></li>
<li><a href="/tos/">Terms</a></li>
</ul>
					</div>

</div>
<div class="footerwidgetdiv">

<h4>Categories</h4>

<ul class="footer-links"><li ><a href="http://linoxide.com/category/monitoring-2/">Monitoring</a></li>
<li><a href="http://linoxide.com/category/firewall/">Firewall</a></li>
<li><a href="http://linoxide.com/category/tools/">Opensource Tools</a></li>
<li><a href="http://linoxide.com/category/webserver/">Web Servers</a></li>
</ul>



</div>

<div class="footerwidgetdiv">
<!-- MailChimp for WordPress v2.3.8 - https://wordpress.org/plugins/mailchimp-for-wp/ --><div id="mc4wp-form-2" class="form mc4wp-form"><form method="post"><div class="textwidget">
<div class="feedwidgetdiv">
<h4>GET ARTICLES BY EMAIL</h4>
<p>Join <b style="color:#EC9C3B;">10000+</b> Linux Fans</p>
<div>


<input type="email" name="EMAIL" placeholder="Enter Your Email *" required="required">
<input type="submit" class="feedsubmit" value="Subscribe">

</div>
</div></div><div style="position: absolute; left:-5000px;"><input type="text" name="_mc4wp_required_but_not_really" value="" tabindex="-1" /></div><input type="hidden" name="_mc4wp_timestamp" value="1441746418" /><input type="hidden" name="_mc4wp_form_id" value="0" /><input type="hidden" name="_mc4wp_form_element_id" value="mc4wp-form-2" /><input type="hidden" name="_mc4wp_form_submit" value="1" /><input type="hidden" name="_mc4wp_form_nonce" value="d7cf388705" /></form></div><!-- / MailChimp for WordPress Plugin --></div>
</div>



<div class="footersocial">

<div class="followustxt">Follow Linoxide</div>
<div class="linoxidesocial clearfix"><span><a title="RSS Feed" href="http://linoxide.com/feed/" target="_blank" id="iconRSS"><img src="https://cdnjs.cloudflare.com/ajax/libs/webicons/2.0.0/webicons/webicon-rss-m.png" /></a></span><span><a title="Follow on Twitter" href="https://twitter.com/LinOxide" target="_blank" id="iconTwitter"><img src="https://cdnjs.cloudflare.com/ajax/libs/webicons/2.0.0/webicons/webicon-twitter-m.png" /></a></span><span><a title="Facebook Page" href="https://www.facebook.com/Linoxide" target="_blank" id="iconFacebook"><img src="https://cdnjs.cloudflare.com/ajax/libs/webicons/2.0.0/webicons/webicon-facebook-m.png"></a></span><span><a title="Google Plus" href="https://plus.google.com/+Linoxide/posts" target="_blank" id="icongoogle"><img src="https://cdnjs.cloudflare.com/ajax/libs/webicons/2.0.0/webicons/webicon-googleplus-m.png" /></a></span></div>


</div>

	<div class="limit clearfix">



		<div class="sub-icons clearfix">

	









</div>


		


		&copy;  2015 LinOxide. All rights reserved.
<a href="http://linoxide.com/privacy-policy/">Privacy</a> - <a href="http://linoxide.com/tos/">Terms of Service</a>




	</div>

</div>



</div>














<script>

  (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){

  (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),

  m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)

  })(window,document,'script','//www.google-analytics.com/analytics.js','ga');



  ga('create', 'UA-47319559-1', 'linoxide.com');

  ga('send', 'pageview');



</script>




<script type="text/javascript" src="https://wprp.zemanta.com/static/js/loader.js?version=3.5.4" async></script><script src="https://apis.google.com/js/platform.js" async defer></script><script type="text/javascript" defer src="http://blog.linoxide.com/wp-content/cache/autoptimize/js/autoptimize_135ad62acb0c949f2c3d85744c7e708f.js"></script></body>



</html>
<!-- Performance optimized by W3 Total Cache. Learn more: http://www.w3-edge.com/wordpress-plugins/

Page Caching using disk: enhanced
Database Caching using disk
Object Caching 1693/1924 objects using disk
Content Delivery Network via blog.linoxide.com

 Served from: linoxide.com @ 2015-09-08 22:06:58 by W3 Total Cache -->