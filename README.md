
<div align="center">

<table width="100%" bgcolor="#0B0B14">
<tr><td>

<pre><font color="#C084FC">asya@github:~$ cat banner.txt</font></pre>

<img src="https://github-animatedbanner.vercel.app/api/banner?preset=rose&particles=embers&particleCount=30&speed=1.6942169179247117&text=Asya+Abdellatif&fontFamily=Open+Sans&fontSize=61&fontColor=%2334105c&animation=fadeIn&textAlign=center&textX=33&textY=42" width="100%" alt="Asya Abdellatif"/>

<br/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=14&duration=3500&pause=1000&color=D8B4FE&center=true&vCenter=true&width=750&lines=Curious+about+how+things+work...;Building+and+automating+infrastructure;Exploring+Linux%2C+Networking+and+Cybersecurity;Learning+one+command+at+a+time;Sometimes+debugging.+Sometimes+creating+ghosts" />

<br/>

<font color="#C084FC"><b>NETWORKING • LINUX • CYBERSECURITY</b></font>

**A 3rd year student in Computer Networks and Systems — ISET Bizerte**

<br/>

<a href="https://github.com/asya327?tab=repositories">
<img src="https://img.shields.io/badge/MY_PROJECTS-211A35?style=for-the-badge&logo=github&logoColor=C084FC"/>
</a>
&nbsp;
<a href="https://www.linkedin.com/in/asya-abdellatif/">
<img src="https://img.shields.io/badge/LINKEDIN-211A35?style=for-the-badge&logo=linkedin&logoColor=C084FC"/>
</a>

<br/>

<sub>☁️ Learning, experimenting and occasionally wondering why nothing works.</sub>

</td></tr>
</table>

</div>

<br/>

<table width="100%" bgcolor="#0B0B14">
<tr><td>

<pre><font color="#C084FC">asya@github:~$ whoami</font></pre>

I'm Asya, an IT student interested in the world behind the screen.

I enjoy understanding how networks communicate, how Linux systems operate, and how different services come together to form a reliable infrastructure.

My interests are mainly around **system and network administration, virtualization, automation, cybersecurity and threat hunting**.

I don't want to stop at knowing how a technology works. I want to dive in it, experiment with it, configure it, troubleshoot it and eventually build something useful with it.

</td></tr>
</table>

<br/>

<table width="100%" bgcolor="#0B0B14">
<tr><td>

<pre><font color="#C084FC">asya@github:~$ ls ~/toolbox</font></pre>

<table width="100%">
<tr>
<td width="50%" valign="top">

**01 · Networks & Security**

<img src="https://skillicons.dev/icons?i=cisco&theme=dark" height="38"/>

<br/>

<img src="https://img.shields.io/badge/TCP%2FIP-29213A?style=flat-square"/>
<img src="https://img.shields.io/badge/DNS-29213A?style=flat-square"/>
<img src="https://img.shields.io/badge/DHCP-29213A?style=flat-square"/>
<img src="https://img.shields.io/badge/OSPF-29213A?style=flat-square"/>
<img src="https://img.shields.io/badge/HTTP%2FHTTPS-29213A?style=flat-square"/>
<img src="https://img.shields.io/badge/SSH-29213A?style=flat-square"/>

</td>
<td width="50%" valign="top">

**02 · Systems & Virtualization**

<img src="https://skillicons.dev/icons?i=linux,windows,docker&theme=dark" height="38"/>

<br/>

<img src="https://img.shields.io/badge/VirtualBox-29213A?style=flat-square&logo=virtualbox"/>
<img src="https://img.shields.io/badge/Vagrant-29213A?style=flat-square&logo=vagrant"/>

</td>
</tr>
<tr>
<td width="50%" valign="top">

**03 · Automation & Monitoring**

<img src="https://skillicons.dev/icons?i=ansible,githubactions&theme=dark" height="38"/>

<br/>

<img src="https://img.shields.io/badge/Zabbix-29213A?style=flat-square&logo=zabbix"/>
<img src="https://img.shields.io/badge/AWS_Cloud-29213A?style=flat-square&logo=amazonaws&logoColor=FF9900"/>

</td>
<td width="50%" valign="top">

**04 · Development & Databases**

<img src="https://skillicons.dev/icons?i=python,java,php,js,mysql,sqlite&theme=dark" height="38"/>

</td>
</tr>
</table>

</td></tr>
</table>

<br/>

<table width="100%" bgcolor="#0B0B14">
<tr><td>

<pre><font color="#C084FC">asya@github:~$ cd ~/projects && ls -l</font></pre>

<font color="#D8B4FE">drwxr-xr-x</font> 01 · Industrial Monitoring Platform — Techniplast Industrie

<font color="#D8B4FE">drwxr-xr-x</font> 02 · IT Helpdesk Infrastructure

<br/>

<details>
<summary><b>01 · Industrial Monitoring Platform — Techniplast Industrie</b> &nbsp; <code>Internship</code></summary>

<br/>

<pre><font color="#C084FC">asya@github:~/projects$ cat techniplast/README.md</font></pre>

During my internship, I worked on a web platform designed to monitor industrial injection molding machines.

The idea was to collect machine information and make it accessible through a centralized interface.

**What I worked with:**

- MQTT for communication between industrial equipment and the platform.
- Python for data processing.
- PHP, JavaScript, HTML and CSS for the web interface.
- SQLite for data storage.
- SMTP for email notifications.

**What I explored:**

- Simulating the connection between industrial equipment and a monitoring platform.
- Processing and storing machine data.
- Displaying machine information through a web interface.
- Implementing email alerts and basic protection against brute-force attempts.

<br/>

<pre><font color="#C084FC">asya@github:~/projects$ cat techniplast/repository.txt</font></pre>

<a href="https://github.com/asya327/Supervisor-techniplast">
<img src="https://img.shields.io/badge/VIEW_PROJECT_ON_GITHUB-29213A?style=for-the-badge&logo=github&logoColor=C084FC"/>
</a>

</details>

<br/>

<details>
<summary><b>02 · IT Helpdesk Infrastructure</b> &nbsp; <code>Academic project</code></summary>

<br/>

<pre><font color="#C084FC">asya@github:~/projects$ cat helpdesk/README.md</font></pre>

This project brought together several technologies I wanted to explore in practice: virtualization, automation, deployment and monitoring.

The objective was to build a local virtualized infrastructure capable of hosting a Helpdesk application and monitoring its services.

**Infrastructure overview**

<pre>
             LOCAL INFRASTRUCTURE
                     |
       +--------------+--------------+
       |              |              |
    vm-dns          vm-web          vm-db
     DNS          HelpDesk App       MySQL
       |              |              |
       +--------------+--------------+
                     |
                  vm-monitor
                    ZABBIX
</pre>

**Virtual machines**

| Machine | Responsibility |
|:---|:---|
| `vm-dns` | Domain names resolution |
| `vm-web` | Helpdesk application |
| `vm-db` | Database |
| `vm-monitor` | Centralized monitoring |

**Technologies used**

- VirtualBox & Vagrant — virtual machine provisioning.
- Ubuntu Server — operating systems.
- Ansible — configuration management.
- GitHub Actions — CI/CD automation.
- Zabbix — infrastructure monitoring.
- Spring Boot & MySQL — Helpdesk application.

**A few things I learned along the way:** provisioning machines, configuring services, managing SSH connections, automating deployments and troubleshooting infrastructure issues.

<br/>

<pre><font color="#C084FC">asya@github:~/projects$ cat helpdesk/repository.txt</font></pre>

<a href="https://github.com/asya327/It-help-desk-Pi">
<img src="https://img.shields.io/badge/VIEW_PROJECT_ON_GITHUB-29213A?style=for-the-badge&logo=github&logoColor=C084FC"/>
</a>

</details>

<br/>

<pre><font color="#C084FC">asya@github:~/projects$ cd .. && ls</font></pre>

<a href="https://github.com/asya327?tab=repositories">
<img src="https://img.shields.io/badge/VIEW_MORE_PROJECTS-211A35?style=for-the-badge&logo=github&logoColor=C084FC"/>
</a>

</td></tr>
</table>

<br/>

<table width="100%" bgcolor="#0B0B14">
<tr><td>

<pre><font color="#C084FC">asya@github:~$ cat certifications.txt</font></pre>

<div align="center">

<img src="https://img.shields.io/badge/CISCO-29213A?style=for-the-badge&logo=cisco&logoColor=00BCEB"/>
&nbsp;
<img src="https://img.shields.io/badge/AWS-29213A?style=for-the-badge&logo=amazonaws&logoColor=FF9900"/>

</div>

<table width="100%">
<tr>
<td><code>01</code></td>
<td><a href="https://www.credly.com/badges/8e0ad8cd-30e9-463e-b52f-d4214b89a0f3/public_url"><b>Cisco CCNA 1</b></a></td>
<td>Introduction to Networks</td>
</tr>
<tr>
<td><code>02</code></td>
<td><a href="https://www.credly.com/badges/6e9c6f35-f525-43e9-8396-80d0044baffd/public_url"><b>Cisco CCNA 2</b></a></td>
<td>Switching, Routing, and Wireless Essentials</td>
</tr>
<tr>
<td><code>03</code></td>
<td><a href="https://www.credly.com/badges/43ba70a0-a336-4e02-9ebd-2ceb8c6963c5/public_url"><b>Cisco CCNA 3</b></a></td>
<td>Enterprise Networking, Security, and Automation</td>
</tr>
<tr>
<td><code>04</code></td>
<td><a href="https://www.credly.com/badges/8b491f2b-395f-48ca-a4af-5419c342c332/public_url"><b>Cisco Cybersecurity Defense Analyst</b></a></td>
<td>Cybersecurity</td>
</tr>
<tr>
<td><code>05</code></td>
<td><a href="https://www.credly.com/badges/e4f499f6-cf71-436e-8230-c5edce62bcb7/public_url"><b>AWS Academy Cloud Foundations</b></a></td>
<td>Cloud Computing</td>
</tr>
<tr>
<td><code>06</code></td>
<td><a href="https://www.credly.com/badges/5c728084-380a-4c7d-8199-9915da4cf764/public_url"><b>Introduction to IoT</b></a></td>
<td>Internet of Things</td>
</tr>
</table>

</td></tr>
</table>

<br/>

<table width="100%" bgcolor="#0B0B14">
<tr><td>

<pre><font color="#C084FC">asya@github:~$ tail -f learning.log</font></pre>

<pre>
[learning]    Linux system administration
[exploring]   Network infrastructure
[building]    Ansible automation
[securing]    OPNsense & Snort
[monitoring]  Zabbix & Wazuh
[discovering] Cloud & DevOps
[practicing]  Threat hunting and investigations
</pre>

</td></tr>
</table>

<br/>

<table width="100%" bgcolor="#0B0B14">
<tr><td>

<pre><font color="#C084FC">asya@github:~$ neofetch</font></pre>

<div align="center">

<img width="35%" src="https://skillicons.dev/icons?i=linux&theme=dark"/>

**ASYA ABDELLATIF**

```text
OS:          Computer Networks & Systems
Host:        ISET Bizerte
Interests:   Linux, Networking, Cybersecurity
Focus:       Systems & Network Administration
```

<pre><font color="#C084FC">asya@github:~$ github --stats</font></pre>

<img width="49%" src="https://github-readme-stats.vercel.app/api?username=asya327&show_icons=true&hide_border=true&bg_color=050711&title_color=C084FC&icon_color=D8B4FE&text_color=C9D1D9"/>

<img width="49%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=asya327&layout=compact&hide_border=true&bg_color=050711&title_color=C084FC&text_color=C9D1D9"/>

<br/>

<img width="75%" src="https://streak-stats.demolab.com?user=asya327&hide_border=true&background=050711&ring=C084FC&fire=FF3864&currStreakLabel=D8B4FE&sideLabels=C9D1D9&dates=7A8999"/>

</div>

</td></tr>
</table>

<br/>

<table width="100%" bgcolor="#0B0B14">
<tr><td>

<pre><font color="#C084FC">asya@github:~$ languages --list</font></pre>

<table width="100%">
<tr>
<td align="center"><img src="https://flagcdn.com/w40/tn.png" width="25" alt="Tunisia"/></td>
<td>Tunisian Arabic</td>
<td>Native</td>
</tr>
<tr>
<td align="center"><img src="https://flagcdn.com/w40/fr.png" width="25" alt="France"/></td>
<td>French</td>
<td>B2</td>
</tr>
<tr>
<td align="center"><img src="https://flagcdn.com/w40/gb.png" width="25" alt="United Kingdom"/></td>
<td>English</td>
<td>C1</td>
</tr>
<tr>
<td align="center"><img src="https://flagcdn.com/w40/es.png" width="25" alt="Spain"/></td>
<td>Spanish</td>
<td>A2</td>
</tr>
</table>

</td></tr>
</table>

<br/>

<table width="100%" bgcolor="#0B0B14">
<tr><td>

<pre><font color="#C084FC">asya@github:~$ contact --open</font></pre>

<div align="center">

### Have a project in mind or just want to connect?

<br/>

<a href="https://www.linkedin.com/in/asya-abdellatif/">
<img src="https://img.shields.io/badge/LET'S_CONNECT-C084FC?style=for-the-badge&logo=linkedin&logoColor=black"/>
</a>
&nbsp;
<a href="mailto:asyaabdellatif2020@gmail.com">
<img src="https://img.shields.io/badge/LET'S_TALK-29213A?style=for-the-badge&logo=gmail&logoColor=D8B4FE"/>
</a>

</div>

</td></tr>
</table>

<br/>

<table width="100%" bgcolor="#0B0B14">
<tr><td>

<pre><font color="#C084FC">asya@github:~$ ./one_last_thing.sh</font></pre>

<div align="center">

<sub>You made it all the way down here. There's something waiting for you.</sub>

<br/><br/>

<a href="https://asya327.github.io/minigame/" title="A little surprise">
<img src="https://img.shields.io/badge/%3F%3F%3F-CLICK_TO_DISCOVER-FFFFFF?style=for-the-badge&labelColor=9B5DE5"/>
</a>

<br/><br/>

<sub>૮ ˶ᵔ ᵕ ᵔ˶ ა</sub>

<br/>

<sub>Some secrets are better discovered than explained. ♡</sub>

<br/><br/>

</div>

</td></tr>
</table>

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=rect&color=0:050711,50:29213A,100:050711&height=12&section=footer" width="100%"/>
</div>
