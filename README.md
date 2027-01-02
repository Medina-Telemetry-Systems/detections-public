<img alt="Public Detections: detection rules and advisories from Medina Telemetry Systems" src="assets/banner.png" width="100%">


# Public Detections

Detection rules and vulnerability advisories for newly disclosed and actively exploited vulnerabilities, from
**[Medina Telemetry Systems](https://github.com/Medina-Telemetry-Systems)**.

Every rule here comes with its rationale, the source evidence it is based on, false-positive notes, and test evidence
showing it fires on the attack and stays silent on normal activity. When the public information isn't concrete enough
for a reliable rule, we publish an advisory instead of guessing.

## Index

<!-- feed:start -->
**178 rules** and **102 advisories**, newest first.

| Date | CVE or actor | Issue | Type | Severity | Status | Details |
|:--|:--|:--|:--|:--|:--|:--|
| 2027-01-02 | CVE-2027-26756 | Jellyfin MonWUI plugin lets anyone read server files and steal admin access | Sigma, Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2027-26756.md) |
| 2027-01-02 | CVE-2027-26730 | Cozy-Nest lets anyone read or delete files on the server | Sigma, Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2027-26730.md) |
| 2027-01-02 | CVE-2026-163973 | Data-Analysis-Agent lets anyone add a tool server that runs commands | Sigma, Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-163973.md) |
| 2027-01-02 | CVE-2026-163802 | D-Link DCS-932L camera runs commands hidden in a time setting | Sigma, Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-163802.md) |
| 2027-01-02 | CVE-2026-163799 | D-Link DAP-1360 has a hidden command shell in its web page | Suricata | CVSS 3.1: 9.9 Critical | experimental | [card](cards/cve-2026-163799.md) |
| 2027-01-01 | CVE-2026-163473 | Stormkit lets anyone replace its GitHub connection | Sigma, Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-163473.md) |
| 2027-01-01 | CVE-2026-163465 | Guaardvark lets anyone redirect its AI plugins | Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-163465.md) |
| 2027-01-01 | CVE-2026-163464 | Guaardvark lets anyone start its AI coding agents | Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-163464.md) |
| 2027-01-01 | CVE-2026-162960 | Linksys RE6700 runs commands hidden in its ping test | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-162960.md) |
| 2027-01-01 | CVE-2026-162950 | Tenda AC15 buffer overflow through an oversized Wi-Fi cipher name | Suricata | CVSS 3.1: 9.9 Critical | experimental | [card](cards/cve-2026-162950.md) |
| 2026-12-31 | CVE-2026-160619 | PaperCut MF runs code hidden in a planted file | Sigma | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-160619.md) |
| 2026-12-31 | CVE-2026-160616 | PaperCut lets ordinary users change restricted settings | Advisory | CVSS 3.1: 6.5 Medium | advisory | [advisory](advisories/cve-2026-160616.md) |
| 2026-12-31 | CVE-2026-149566 | VMware vCenter runs commands through its e-mail feature | Advisory | CVSS 3.1: 7.2 High | advisory | [advisory](advisories/cve-2026-149566.md) |
| 2026-12-31 | CVE-2026-13403 | Trellix HX Console runs commands through its PDF page | Advisory | CVSS 3.1: 9.8 Critical | advisory | [advisory](advisories/cve-2026-13403.md) |
| 2026-12-31 | CVE-2026-107101 | Trellix HX Console login can be bypassed with a fake Host header | Advisory | CVSS 3.1: 10.0 Critical | advisory | [advisory](advisories/cve-2026-107101.md) |
| 2026-12-30 | CVE-2026-52728 | GLPI GenericObject plugin writes an object type's name into PHP code | Suricata, YARA | CVSS 3.1: 7.2 High | experimental | [card](cards/cve-2026-52728.md) |
| 2026-12-30 | CVE-2026-162121 | Mercury MAC1200R router runs any text sent to port 443 | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-162121.md) |
| 2026-12-30 | CVE-2026-161211 | Nu Html Checker runs commands from a schema the visitor supplies | Sigma, Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-161211.md) |
| 2026-12-30 | CVE-2026-149358 | CAREL boss supervisors have a built-in admin account with predictable credentials | Advisory | CVSS 3.1: not yet scored | advisory | [advisory](advisories/cve-2026-149358.md) |
| 2026-12-30 | CVE-2020-15175 | GLPI lets anyone delete the file that protects its private folder | Sigma, Suricata | CVSS 3.1: 9.1 Critical | experimental | [card](cards/cve-2020-15175.md) |
| 2026-12-29 | CVE-2026-161356 | TimeTracker logs people in without a password in SAML mode | Sigma | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-161356.md) |
| 2026-12-29 | CVE-2026-160873 | PCLink lets an attacker approve their own device | Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-160873.md) |
| 2026-12-29 | CVE-2026-160872 | Little Backup Box runs commands hidden in a web address | Sigma, Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-160872.md) |
| 2026-12-29 | CVE-2026-160777 | HaloPSA trusts a stranger's ticket as a Slack import (Halo2Shell) | Sigma, Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-160777.md) |
| 2026-12-29 | CVE-2026-156984 | Velociraptor's debug log page can run an attacker's script | Advisory | CVSS 3.1: 9.6 Critical | advisory | [advisory](advisories/cve-2026-156984.md) |
| 2026-12-28 | CVE-2026-160657 | Papercut SMTP lets anyone set a program to run | Sigma, Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-160657.md) |
| 2026-12-28 | CVE-2026-160603 | Mercury MAX1500G router runs an attacker's commands | Advisory | CVSS 3.1: 10.0 Critical | advisory | [advisory](advisories/cve-2026-160603.md) |
| 2026-12-28 | CVE-2026-155261 | Rocket TE Web can be used as a tunnel into the internal network | Advisory | CVSS 3.1: 7.2 High | advisory | [advisory](advisories/cve-2026-155261.md) |
| 2026-12-28 | CVE-2026-152654 | SonicWall SMA 1000 management API works without a login | Advisory | CVSS 3.1: 9.8 Critical | advisory | [advisory](advisories/cve-2026-152654.md) |
| 2026-12-28 | CVE-2026-139968 | Movable Type runs Perl code hidden in a list filter, no login needed | Sigma, Suricata | CVSS 3.1: not yet scored | experimental | [card](cards/cve-2026-139968.md) |
| 2026-12-27 | CVE-2026-160235 | Ycode's site builder skips its login check with one database setting | Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-160235.md) |
| 2026-12-27 | CVE-2026-160227 | CodeFever lets attackers guess the password reset code | Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-160227.md) |
| 2026-12-27 | CVE-2026-160222 | Kotori runs Python code placed in a date field, no login needed | Sigma, Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-160222.md) |
| 2026-12-27 | CVE-2026-160205 | dots.ocr's batch demo runs any visitor's Python code | Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-160205.md) |
| 2026-12-27 | CVE-2026-160190 | Apinizer API Gateway's management addresses don't ask for a login | Sigma, Suricata | CVSS 3.1: 9.4 Critical | experimental | [card](cards/cve-2026-160190.md) |
| 2026-12-26 | CVE-2026-160131 | libreoffice-convert (npm) runs commands hidden in the output folder or format | Sigma | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-160131.md) |
| 2026-12-26 | CVE-2026-160086 | authentik lets crafted paths skip the login check behind nginx | Sigma, Suricata | CVSS 3.1: 9.1 Critical | experimental | [card](cards/cve-2026-160086.md) |
| 2026-12-26 | CVE-2026-150062 | Haivision StreamHub accepts forged administrator tokens, no login needed | Advisory | CVSS 3.1: 9.8 Critical | advisory | [advisory](advisories/cve-2026-150062.md) |
| 2026-12-26 | CVE-2026-108172 | Docusnap Server runs programs named in an uploaded snapshot | Suricata | CVSS 3.1: 9.6 Critical | experimental | [card](cards/cve-2026-108172.md) |
| 2026-12-26 | CVE-2026-105084 | translate5 left an old background-job address open without a login | Advisory | CVSS 3.1: 9.1 Critical | advisory | [advisory](advisories/cve-2026-105084.md) |
| 2026-12-25 | CVE-2026-159564 | Argo CD runs commands through a Helm release name | Sigma | CVSS 3.1: 9.9 Critical | experimental | [card](cards/cve-2026-159564.md) |
| 2026-12-25 | CVE-2026-159443 | facileManager runs database commands hidden in form field names, no login needed | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-159443.md) |
| 2026-12-25 | CVE-2026-128955 | Dell System Update can be made to run an attacker's code, no login needed | Advisory | CVSS 3.1: 9.8 Critical | advisory | [advisory](advisories/cve-2026-128955.md) |
| 2026-12-25 | CVE-2020-37295 | node-git-lib runs commands hidden in a file name | Sigma | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2020-37295.md) |
| 2026-12-24 | CVE-2026-158534 | TOTOLINK N350RT router overflows memory through a long time-server list | Suricata | CVSS 3.1: 9.9 Critical | experimental | [card](cards/cve-2026-158534.md) |
| 2026-12-24 | CVE-2026-156442 | Quantum CatDV Server accepts database commands from logged-in users; used in an attack | Advisory | CVSS 3.1: 8.1 High | advisory | [advisory](advisories/cve-2026-156442.md) |
| 2026-12-24 | CVE-2026-156441 | Quantum CatDV Server lets anyone create an administrator account; used in an attack | Advisory | CVSS 3.1: 9.1 Critical | advisory | [advisory](advisories/cve-2026-156441.md) |
| 2026-12-24 | CVE-2026-144980 | Movable Type Data API reveals hidden information, no login needed; being attacked | Advisory | CVSS 3.1: not yet scored | advisory | [advisory](advisories/cve-2026-144980.md) |
| 2026-12-24 | CVE-2026-125615 | Movable Type installation wizard runs an attacker's commands, no login needed | Sigma, Suricata | CVSS 3.1: not yet scored | experimental | [card](cards/cve-2026-125615.md) |
| 2026-12-23 | CVE-2026-157272 | CMSSW ECAL CondDB web app runs commands hidden in the run number, no login needed | Sigma, Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-157272.md) |
| 2026-12-23 | CVE-2026-156912 | Edimax BR-6428nS router accepts a replacement settings file, no login needed by default | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-156912.md) |
| 2026-12-23 | CVE-2026-156255 | Linksys Velop LN11 container page accepts a name that points outside its folder | Sigma, Suricata | CVSS 3.1: 9.9 Critical | experimental | [card](cards/cve-2026-156255.md) |
| 2026-12-23 | CVE-2026-145459 | Apple iOS and iPadOS can run an attacker's code while making a backup; used in targeted attacks | Advisory | CVSS 3.1: 7.0 High | advisory | [advisory](advisories/cve-2026-145459.md) |
| 2026-12-23 | CVE-2026-138442 | ServiceNow AI Platform lets anyone run code, no login needed; exploited before the fix | Advisory | CVSS 3.1: 10.0 Critical | advisory | [advisory](advisories/cve-2026-138442.md) |
| 2026-12-22 | CVE-2026-156833 | D-Link DIR-882 router's remote-management client overflows memory through one long UDP message | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-156833.md) |
| 2026-12-22 | CVE-2026-156584 | TOTOLINK A3700R router writes past its memory when it removes colons from a MAC address | Suricata | CVSS 3.1: 9.9 Critical | experimental | [card](cards/cve-2026-156584.md) |
| 2026-12-22 | CVE-2026-156256 | Linksys Velop routers run commands sent over Bluetooth, no pairing or login needed | Advisory | CVSS 3.1: 10.0 Critical | advisory | [advisory](advisories/cve-2026-156256.md) |
| 2026-12-22 | CVE-2026-147724 | Bricksforge for WordPress unpacks web shells from uploaded ZIP files, no login needed | Sigma, Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-147724.md) |
| 2026-12-22 | CVE-2019-25788 | Federated Wiki datalog plugin runs commands hidden in a web address value, no login needed | Sigma | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2019-25788.md) |
| 2026-12-21 | CVE-2026-156216 | D-Link DAP-2310 access point runs any command placed in the "exeshell" web address parameter | Suricata | CVSS 3.1: 9.9 Critical | experimental | [card](cards/cve-2026-156216.md) |
| 2026-12-21 | CVE-2026-156212 | TOTOLINK A7100RU router's ping test overflows memory through a long "ip" value, no login needed | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-156212.md) |
| 2026-12-21 | CVE-2026-156196 | TOTOLINK A720R router lets anyone upload and run a program, no login needed | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-156196.md) |
| 2026-12-21 | CVE-2026-155983 | TRENDnet TEW-921DAP access point lets anyone use its guest-portal user function without logging in | Advisory | CVSS 3.1: 10.0 Critical | advisory | [advisory](advisories/cve-2026-155983.md) |
| 2026-12-21 | CVE-2026-155980 | TRENDnet TEW-921DAP access point runs commands hidden in Wi-Fi mesh setup data | Advisory | CVSS 3.1: 10.0 Critical | advisory | [advisory](advisories/cve-2026-155980.md) |
| 2026-12-20 | CVE-2026-155294 | TOTOLINK X6000R router's login can be bypassed from the network | Advisory | CVSS 3.1: 10.0 Critical | advisory | [advisory](advisories/cve-2026-155294.md) |
| 2026-12-20 | CVE-2026-155217 | Tenda HG9 and HG10 factory-test service runs encrypted commands from the network, no login needed | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-155217.md) |
| 2026-12-20 | CVE-2026-155178 | DrayTek Vigor2960 memory overflow in the guest-list export file name | Suricata | CVSS 3.1: 9.9 Critical | experimental | [card](cards/cve-2026-155178.md) |
| 2026-12-20 | CVE-2026-155112 | Mitel MiCollab conferencing lets a logged-in user run commands | Advisory | CVSS 3.1: 8.8 High | advisory | [advisory](advisories/cve-2026-155112.md) |
| 2026-12-20 | CVE-2026-146857 | Mitel MiCollab conferencing lets an administrator's login turn a database flaw into commands | Advisory | CVSS 3.1: 7.2 High | advisory | [advisory](advisories/cve-2026-146857.md) |
| 2026-12-19 | CVE-2026-155911 | LinkPi ENC1 video encoder runs commands as root through its relay.php page, no login needed | Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-155911.md) |
| 2026-12-19 | CVE-2026-152079 | Acronis Backup plugin for cPanel & WHM lets a local user run commands with higher privileges | Advisory | CVSS 3.1: not yet scored | advisory | [advisory](advisories/cve-2026-152079.md) |
| 2026-12-19 | CVE-2026-152070 | Acronis Backup plugin for cPanel & WHM lets a local user gain higher privileges through log collection | Advisory | CVSS 3.1: not yet scored | advisory | [advisory](advisories/cve-2026-152070.md) |
| 2026-12-19 | CVE-2026-146888 | Mitel MiCollab conferencing runs attacker commands without a login | Advisory | CVSS 3.1: 9.0 Critical | advisory | [advisory](advisories/cve-2026-146888.md) |
| 2026-12-19 | CVE-2026-146868 | Mitel MiCollab and MiVoice Business let a logged-in user upload a file that runs as code | Advisory | CVSS 3.1: 9.9 Critical | advisory | [advisory](advisories/cve-2026-146868.md) |
| 2026-12-19 | CVE-2026-133323 | Mitel MiCollab conferencing runs commands hidden in an uploaded file's name, no login needed | Sigma, Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-133323.md) |
| 2026-12-18 | CVE-2026-154827 | Monoscope runs any SQL sent to its chart_data_shot page without a login | Sigma, Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-154827.md) |
| 2026-12-18 | CVE-2026-154269 | Drupal core's JSON:API reveals restricted data to visitors who aren't logged in | Advisory | CVSS 3.1: 5.3 Medium | advisory | [advisory](advisories/cve-2026-154269.md) |
| 2026-12-18 | CVE-2026-151754 | Barracuda Email Security Gateway runs commands hidden in its mail logs, no login needed | Advisory | CVSS 3.1: 9.8 Critical | advisory | [advisory](advisories/cve-2026-151754.md) |
| 2026-12-18 | CVE-2026-133146 | PingAM lets someone register a username that matches a reserved identity and gain elevated access | Advisory | CVSS 3.1: 9.8 Critical | advisory | [advisory](advisories/cve-2026-133146.md) |
| 2026-12-18 | CVE-2022-51036 | Landray OA runs Java code sent to its treexml.tmpl page without a login | Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2022-51036.md) |
| 2026-12-17 | CVE-2026-142383 | Fortinet FortiWeb lets anyone run admin API requests through a path-traversal web address | Sigma, Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-142383.md) |
| 2026-12-17 | CVE-2026-131524 | Cisco ASA and FTD VPN web server overflow lets anyone run code as root | Advisory | CVSS 3.1: 10.0 Critical | advisory | [advisory](advisories/cve-2026-131524.md) |
| 2026-12-17 | CVE-2025-4123 | Grafana's /public/ path can be bent into a redirect that loads an attacker's plugin | Sigma, Suricata | CVSS 3.1: 7.6 High | experimental | [card](cards/cve-2025-4123.md) |
| 2026-12-17 | CVE-2024-37152 | Argo CD shows its password-policy setting to anyone without a login | Advisory | CVSS 3.1: 5.3 Medium | advisory | [advisory](advisories/cve-2024-37152.md) |
| 2026-12-17 | CVE-2022-0342 | Zyxel USG, ATP, VPN and NSG firewalls let anyone bypass the web login and get admin access | Advisory | CVSS 3.1: 9.8 Critical | advisory | [advisory](advisories/cve-2022-0342.md) |
| 2026-12-16 | CVE-2026-152603 | D-Link DIR-629 router runs shell commands hidden in a saved service name | Suricata | CVSS 3.1: 9.9 Critical | experimental | [card](cards/cve-2026-152603.md) |
| 2026-12-16 | CVE-2026-152163 | D-Link DIR-629 router runs shell commands hidden in UPnP discovery requests, no login needed | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-152163.md) |
| 2026-12-16 | CVE-2026-152158 | Netis NC63 router's hidden web page turns on a root telnet server, no login needed | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-152158.md) |
| 2026-12-16 | CVE-2026-142119 | ONLYOFFICE Workspace on Linux runs attacker commands from a forged login-page form, no login needed | Sigma | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-142119.md) |
| 2026-12-16 | CVE-2026-123903 | VMware vCenter directory service accepts a failed login as the SSO administrator | Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-123903.md) |
| 2026-12-15 | CVE-2026-151616 | D-Link DIR-651 lets the read-only "user" account replace the admin password | Suricata | CVSS 3.1: 9.9 Critical | experimental | [card](cards/cve-2026-151616.md) |
| 2026-12-15 | CVE-2026-151342 | D-Link DIR-600L router runs commands hidden in a rogue DHCP server's domain name | Suricata | CVSS 3.1: 9.6 Critical | experimental | [card](cards/cve-2026-151342.md) |
| 2026-12-15 | CVE-2026-151302 | Tenda W18E router's web server runs a shell command hidden in the logoUrl setting | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-151302.md) |
| 2026-12-15 | CVE-2026-151156 | Ruijie Reyee discovery service runs a shell command hidden in one UDP packet | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-151156.md) |
| 2026-12-15 | CVE-2026-151115 | TRENDnet TEW-635BRM router's hidden vi_save action overwrites files as root | Suricata | CVSS 3.1: 9.9 Critical | experimental | [card](cards/cve-2026-151115.md) |
| 2026-12-14 | CVE-2026-151118 | TRENDnet TEW-635BRM router runs attacker commands as root through UPnP port-mapping requests, no login needed | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-151118.md) |
| 2026-12-14 | CVE-2026-151117 | TRENDnet TEW-635BRM router's ping and VPN pages run attacker commands as root | Suricata | CVSS 3.1: 9.9 Critical | experimental | [card](cards/cve-2026-151117.md) |
| 2026-12-14 | CVE-2026-151106 | BlackVue K970X Plus dashcam log page overflows, and can be hijacked, through one long web request | Sigma, Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-151106.md) |
| 2026-12-14 | CVE-2026-151073 | End-of-life D-Link DIR-820LW router runs attacker commands as root, no login needed | Advisory | CVSS 3.1: 9.8 Critical | advisory | [advisory](advisories/cve-2026-151073.md) |
| 2026-12-14 | CVE-2026-150724 | D-Link E15 range extender runs attacker commands as root through its NTP server setting | Suricata | CVSS 3.1: 9.1 Critical | experimental | [card](cards/cve-2026-150724.md) |
| 2026-12-13 | CVE-2026-150684 | Incus lets restricted remote clients reach its internal SQL endpoint during startup and take over the server | Suricata | CVSS 3.1: 9.9 Critical | experimental | [card](cards/cve-2026-150684.md) |
| 2026-12-13 | CVE-2026-150458 | BlackVue K970X Plus dashcam crashes, and can be hijacked, through one over-long web request | Sigma, Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-150458.md) |
| 2026-12-13 | CVE-2026-150454 | NASA Core Flight System's lab telemetry app accepts commands shorter than they should be | Advisory | CVSS 3.1: 10.0 Critical | advisory | [advisory](advisories/cve-2026-150454.md) |
| 2026-12-13 | CVE-2026-150428 | ADSLR HV MB4P lets an admin run system commands through the firmware upload | Advisory | CVSS 3.1: 9.1 Critical | advisory | [advisory](advisories/cve-2026-150428.md) |
| 2026-12-13 | CVE-2026-150421 | WAVLINK WL-WN570HA1-B and WL-WN570HA2 hand out an admin token without a password | Sigma, Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-150421.md) |
| 2026-12-12 | CVE-2026-86037 | Receipt Wrangler writes email attachments wherever their file name points (no login) | Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-86037.md) |
| 2026-12-12 | CVE-2026-84976 | HestiaCP web terminal gives a root shell to anyone who sends a crafted header (no login) | Sigma, Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-84976.md) |
| 2026-12-12 | CVE-2026-140097 | Vite dev server runs attacker code through unescaped virtual-module names (no login) | Sigma, Suricata | CVSS 3.1: not yet scored | experimental | [card](cards/cve-2026-140097.md) |
| 2026-12-12 | CVE-2026-137009 | HestiaCP lets any panel user run commands as root through the backup-restore scheduler | Sigma, Suricata | CVSS 3.1: 9.9 Critical | experimental | [card](cards/cve-2026-137009.md) |
| 2026-12-12 | CVE-2026-102348 | NextCRM sends its Rossum API token to any address a logged-in user chooses | Suricata | CVSS 3.1: 9.1 Critical | experimental | [card](cards/cve-2026-102348.md) |
| 2026-12-11 | VSHELL | StormBamboo's DuiLib.dll loader, spread through a fake Lantern VPN download | YARA | Behavior rule (no CVSS) | experimental | [card](cards/malware-vshell.md) |
| 2026-12-11 | CVE-2026-149307 | D-Link DIR-868L router runs attacker commands as root through its e-mail settings page | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-149307.md) |
| 2026-12-11 | CVE-2026-147577 | Fortinet FortiManager and FortiAnalyzer let attackers run commands without logging in | Advisory | CVSS 3.1: 9.8 Critical | advisory | [advisory](advisories/cve-2026-147577.md) |
| 2026-12-11 | CVE-2026-136858 | JetBrains TeamCity lets attackers take over build agents without a login | Advisory | CVSS 3.1: 9.1 Critical | advisory | [advisory](advisories/cve-2026-136858.md) |
| 2026-12-11 | CVE-2026-105519 | Microsoft IIS path flaw lets attackers bypass application access rules | Suricata | CVSS 3.1: 8.1 High | experimental | [card](cards/cve-2026-105519.md) |
| 2026-12-11 | CVE-2026-0342 | Palo Alto PAN-OS firewalls can be crashed, or made to send internal requests, with a crafted SAML login | Advisory | CVSS 3.1: 7.5 High | advisory | [advisory](advisories/cve-2026-0342.md) |
| 2026-12-10 | CVE-2026-23871 | WhatsApp for Android revealed a phone's IP address through crafted ad-reply messages | Advisory | CVSS 3.1: 3.5 Low | advisory | [advisory](advisories/cve-2026-23871.md) |
| 2026-12-10 | CVE-2026-145717 | F5 BIG-IP APM runs attacker code through its virtual desktop feature, no login needed | Advisory | CVSS 3.1: 9.8 Critical | advisory | [advisory](advisories/cve-2026-145717.md) |
| 2026-12-10 | CVE-2026-144435 | F5 AI Guardrails and AI Red Team let an administrator reach internal web services | Advisory | CVSS 3.1: 6.5 Medium | advisory | [advisory](advisories/cve-2026-144435.md) |
| 2026-12-10 | CVE-2026-142748 | "NemesIIS" lets one web request run code on IIS servers with ASP.NET | Sigma, Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-142748.md) |
| 2026-12-10 | CVE-2026-131530 | Cisco Secure Email Gateway runs attacker commands as root from crafted email headers | Advisory | CVSS 3.1: 6.5 Medium | advisory | [advisory](advisories/cve-2026-131530.md) |
| 2026-12-09 | CVE-2026-147579 | AIO Sandbox skips its API-key check when a request ends in ".json" | Sigma, Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-147579.md) |
| 2026-12-09 | CVE-2026-147360 | Edimax BR-6208AC router overflows on an oversized download address ("url1") on its DNS-proxy page | Suricata | CVSS 3.1: 9.9 Critical | experimental | [card](cards/cve-2026-147360.md) |
| 2026-12-09 | CVE-2026-147359 | Edimax BR-6208AC router overflows on an oversized "Delete Selected" value on its DNS-proxy page | Suricata | CVSS 3.1: 9.9 Critical | experimental | [card](cards/cve-2026-147359.md) |
| 2026-12-09 | CVE-2026-147357 | Edimax BR-6478AC router overflows on an oversized Wi-Fi password in its wireless settings | Suricata | CVSS 3.1: 9.9 Critical | experimental | [card](cards/cve-2026-147357.md) |
| 2026-12-09 | CVE-2026-147356 | Edimax BR-6478AC router overflows on oversized IP-address fields in its internet settings | Suricata | CVSS 3.1: 9.9 Critical | experimental | [card](cards/cve-2026-147356.md) |
| 2026-12-08 | CVE-2026-97388 | Sylius PayPal plugin sends the shop's PayPal token to any address in a fake refund webhook | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-97388.md) |
| 2026-12-08 | CVE-2026-146731 | D-Link DCS-931L camera runs commands hidden in the setup wizard's "BonjourName" value | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-146731.md) |
| 2026-12-08 | CVE-2026-146729 | D-Link DCS-931L/932L camera runs commands hidden in the wireless "APKey1" value | Suricata | CVSS 3.1: 9.9 Critical | experimental | [card](cards/cve-2026-146729.md) |
| 2026-12-08 | CVE-2026-146728 | D-Link DCS-931L camera runs commands hidden in the network page's "BonjourName" value | Suricata | CVSS 3.1: 9.9 Critical | experimental | [card](cards/cve-2026-146728.md) |
| 2026-12-08 | CVE-2026-145693 | Microsoft Exchange Server runs attacker script in Outlook on the web through a crafted email | Advisory | CVSS 3.1: 9.3 Critical | advisory | [advisory](advisories/cve-2026-145693.md) |
| 2026-12-07 | CVE-2026-145883 | Tenda AC8 router stuck in a crash loop by an oversized Wi-Fi password | Suricata | CVSS 3.1: 9.9 Critical | experimental | [card](cards/cve-2026-145883.md) |
| 2026-12-07 | CVE-2026-145875 | TOTOLINK LR350 router runs commands hidden in the modem "imei" setting | Suricata | CVSS 3.1: 9.9 Critical | experimental | [card](cards/cve-2026-145875.md) |
| 2026-12-07 | CVE-2026-145831 | Tbed image host lets anyone delete server files through the upload file name | Suricata | CVSS 3.1: 9.1 Critical | experimental | [card](cards/cve-2026-145831.md) |
| 2026-12-07 | CVE-2026-145770 | Edimax BR-6288ACL router runs commands hidden in the wireless "repeaterSSID" setting | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-145770.md) |
| 2026-12-07 | CVE-2026-145767 | Edimax BR-6288ACL router runs the "submit-url" form value as a shell command | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-145767.md) |
| 2026-12-06 | CVE-2026-145672 | LiteLLM Enterprise proxy reads a local file named in a request and sends it out, no login needed | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-145672.md) |
| 2026-12-06 | CVE-2026-145650 | pnpm v12 lets a malicious dependency write files anywhere through its version string | Advisory | CVSS 3.1: 10.0 Critical | advisory | [advisory](advisories/cve-2026-145650.md) |
| 2026-12-06 | CVE-2026-144990 | TOTOLINK CA1200-PoE access point runs shell commands hidden in the clock-sync "hostTime" value | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-144990.md) |
| 2026-12-06 | CVE-2026-144988 | TOTOLINK CA1200-PoE access point gives an admin session for any nonzero authCode, no password needed | Sigma, Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-144988.md) |
| 2026-12-06 | CVE-2026-144937 | Tenda AC5 router stack overflow in the "ucloud" component | Advisory | CVSS 3.1: 9.9 Critical | advisory | [advisory](advisories/cve-2026-144937.md) |
| 2026-12-05 | CVE-2026-80326 | PingIDM field-level access controls bypassed by copying managed objects | Advisory | CVSS 3.1: 8.8 High | advisory | [advisory](advisories/cve-2026-80326.md) |
| 2026-12-05 | CVE-2026-80325 | PingIDM lets logged-in users run scripts on the server through policy validation | Advisory | CVSS 3.1: 9.9 Critical | advisory | [advisory](advisories/cve-2026-80325.md) |
| 2026-12-05 | CVE-2026-144884 | D-Link DIR-505 SharePort web file service stack overflow gives root without a login | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-144884.md) |
| 2026-12-05 | CVE-2026-139934 | Azure API Management Classic tier lets anyone run administrative and secrets operations | Advisory | CVSS 3.1: 9.8 Critical | advisory | [advisory](advisories/cve-2026-139934.md) |
| 2026-12-04 | CVE-2026-87887 | Acronis Backup add-ons for cPanel & WHM and Plesk leak sensitive data without a login | Advisory | CVSS 3.1: not yet scored | advisory | [advisory](advisories/cve-2026-87887.md) |
| 2026-12-04 | CVE-2026-143966 | Nik Voice Ticketing AI (WordPress) lets anyone upload a PHP file as a "voice recording" | Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-143966.md) |
| 2026-12-04 | CVE-2026-143935 | Edimax BR-6208AC router runs commands hidden in the wireless "rootAPmac" setting | Suricata | CVSS 3.1: 9.1 Critical | experimental | [card](cards/cve-2026-143935.md) |
| 2026-12-04 | CVE-2026-143883 | Edimax BR-6208AC router runs the "submit-url" form value as a shell command | Suricata | CVSS 3.1: 9.1 Critical | experimental | [card](cards/cve-2026-143883.md) |
| 2026-12-04 | CVE-2026-137834 | Zimbra Classic web client runs script hidden in a calendar invite's "resource" address | Suricata | CVSS 3.1: 9.3 Critical | experimental | [card](cards/cve-2026-137834.md) |
| 2026-12-03 | CVE-2026-142709 | TRENDnet TEW-821DAP configuration-backup password runs shell commands | Suricata | CVSS 3.1: 9.1 Critical | experimental | [card](cards/cve-2026-142709.md) |
| 2026-12-03 | CVE-2026-142708 | TRENDnet TEW-821DAP captive-portal image upload runs commands hidden in the file name | Suricata | CVSS 3.1: 9.1 Critical | experimental | [card](cards/cve-2026-142708.md) |
| 2026-12-03 | CVE-2026-142488 | weborf WebDAV COPY/MOVE writes files outside the shared folder (no login) | Suricata | CVSS 3.1: 9.1 Critical | experimental | [card](cards/cve-2026-142488.md) |
| 2026-12-03 | CVE-2026-141455 | WP Event Aggregator lets anonymous visitors inject WordPress shortcodes | Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-141455.md) |
| 2026-12-03 | CVE-2026-126756 | Listdom WordPress plugin lets anonymous visitors run code through a stored PHP object | Advisory | CVSS 3.1: 9.8 Critical | advisory | [advisory](advisories/cve-2026-126756.md) |
| 2026-12-02 | CVE-2026-49929 | Android hotspot memory corruption in Wi-Fi 7 multi-link association | Advisory | CVSS 3.1: 9.8 Critical | advisory | [advisory](advisories/cve-2026-49929.md) |
| 2026-12-02 | CVE-2026-142005 | Wren:AM legacy pages turn an attacker-supplied Java object into code (no login) | Sigma, Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-142005.md) |
| 2026-12-02 | CVE-2026-140348 | PraisonAI web app runs AI agents for anyone, skipping its token check | Suricata | CVSS 3.1: 9.1 Critical | experimental | [card](cards/cve-2026-140348.md) |
| 2026-12-02 | CVE-2026-136666 | WTW-NEKO pet camera has built-in administrator credentials | Advisory | CVSS 3.1: not yet scored | advisory | [advisory](advisories/cve-2026-136666.md) |
| 2026-12-02 | CVE-2026-108044 | Weidmueller u-link VPN-Client routing service lets anyone change the Windows routing table | Advisory | CVSS 3.1: 9.8 Critical | advisory | [advisory](advisories/cve-2026-108044.md) |
| 2026-12-01 | CVE-2026-61500 | Rejetto HFS predictable session key lets an attacker forge an admin login and run code | Advisory | CVSS 3.1: 9.8 Critical | advisory | [advisory](advisories/cve-2026-61500.md) |
| 2026-12-01 | CVE-2026-140042 | WAVLINK WL-WN530BE1-A router crashes on an oversized device name | Suricata | CVSS 3.1: 9.9 Critical | experimental | [card](cards/cve-2026-140042.md) |
| 2026-12-01 | CVE-2026-137180 | Breeze RMM agent runs script parameter values as code | Advisory | CVSS 3.1: 9.9 Critical | advisory | [advisory](advisories/cve-2026-137180.md) |
| 2026-12-01 | CVE-2026-125160 | TYPO3 CMS form upload error reveals where uploaded files are stored | Advisory | CVSS 3.1: 5.3 Medium | advisory | [advisory](advisories/cve-2026-125160.md) |
| 2026-12-01 | CVE-2023-54425 | Kedacom streaming media server lets anyone upload a web shell through a path traversal | Sigma, Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2023-54425.md) |
| 2026-11-30 | CVE-2026-138417 | Tenda AX9 router runs a command stored in the MAC-filter type setting (no login) | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-138417.md) |
| 2026-11-30 | CVE-2026-138361 | D-Link R18 router stack buffer overflow in the DHMAPI "API-AUTH" session check | Advisory | CVSS 3.1: 10.0 Critical | advisory | [advisory](advisories/cve-2026-138361.md) |
| 2026-11-30 | CVE-2026-138280 | Tenda FH1201 router skips the login check for any URL containing "login.asp" | Sigma, Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-138280.md) |
| 2026-11-30 | CVE-2026-138227 | D-Link R95 router runs a command hidden in the time-zone setting (no login) | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-138227.md) |
| 2026-11-30 | CVE-2026-138226 | D-Link R95 router runs a command hidden in the secure-DNS server address (no login) | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-138226.md) |
| 2026-11-29 | CVE-2026-138201 | D-Link DIR-629 router runs a command hidden in the NTP time-server setting | Suricata | CVSS 3.1: 9.9 Critical | experimental | [card](cards/cve-2026-138201.md) |
| 2026-11-29 | CVE-2026-138199 | D-Link DIR-629 router runs a command hidden in the DHCP "domain" setting | Suricata | CVSS 3.1: 9.9 Critical | experimental | [card](cards/cve-2026-138199.md) |
| 2026-11-29 | CVE-2026-138165 | D-Link R15 router runs a command hidden in an uploaded file's name (/flupl/nodered, no password) | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-138165.md) |
| 2026-11-29 | CVE-2026-138090 | Tenda AC10U router's factory-test service runs commands sent in a UDP packet (no login while the admin password is empty) | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-138090.md) |
| 2026-11-29 | CVE-2026-138082 | Tenda AC10U factory-test service command injection (second CVE record for CVE-2026-138090) | Advisory | CVSS 3.1: 10.0 Critical | advisory | [advisory](advisories/cve-2026-138082.md) |
| 2026-11-28 | CVE-2026-138005 | TRENDnet TEW-751DR router runs commands from the UPnP "CALLBACK" header (no login) | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-138005.md) |
| 2026-11-28 | CVE-2026-138004 | TRENDnet TEW-751DR and TEW-733GR routers run commands from the soap.cgi "service" value (no login) | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-138004.md) |
| 2026-11-28 | CVE-2026-136716 | Drupal core installer still allows site takeover on sites in unusual install states | Advisory | CVSS 3.1: 9.8 Critical | advisory | [advisory](advisories/cve-2026-136716.md) |
| 2026-11-28 | CVE-2026-129243 | GeoServer skips its service security when the "service" name has a prefix (such as x/WFS) | Sigma, Suricata | CVSS 3.1: not yet scored | experimental | [card](cards/cve-2026-129243.md) |
| 2026-11-28 | CVE-2026-120705 | GeoServer lets anyone inject XML through the GetFeatureById "ID" value (file read and SSRF) | Sigma, Suricata | CVSS 3.1: 8.6 High | experimental | [card](cards/cve-2026-120705.md) |
| 2026-11-27 | CVE-2026-137721 | Mitel OpenScape 4000 and 4000 Manager command injection without login | Advisory | CVSS 3.1: 10.0 Critical | advisory | [advisory](advisories/cve-2026-137721.md) |
| 2026-11-27 | CVE-2026-137481 | Traefik skips login middleware for paths containing "/..;x/" | Sigma, Suricata | CVSS 3.1: 9.3 Critical | experimental | [card](cards/cve-2026-137481.md) |
| 2026-11-27 | CVE-2026-126984 | Pulp pulp_python package cache downloads any URL a client names (SSRF) | Sigma | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-126984.md) |
| 2026-11-27 | CVE-2026-106125 | Sneeit Framework lets anyone run PHP and WordPress functions through a menu AJAX call | Sigma, Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-106125.md) |
| 2026-11-27 | CVE-2026-104998 | Product Input Fields for WooCommerce lets anyone upload a web shell disguised as an image | Sigma, Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-104998.md) |
| 2026-11-26 | CVE-2026-133324 | Mitel MiCollab authentication bypass in the conferencing component | Advisory | CVSS 3.1: 5.3 Medium | advisory | [advisory](advisories/cve-2026-133324.md) |
| 2026-11-26 | CVE-2026-133311 | Mitel MiCollab conferencing component exposes information to anyone with an identifier | Advisory | CVSS 3.1: 5.9 Medium | advisory | [advisory](advisories/cve-2026-133311.md) |
| 2026-11-26 | CVE-2026-133303 | Mitel MiCollab XML injection in the conferencing component leads to command execution | Advisory | CVSS 3.1: 9.8 Critical | advisory | [advisory](advisories/cve-2026-133303.md) |
| 2026-11-26 | CVE-2026-133275 | Mitel MiCollab file upload without login, used to plant a web shell under /pictures/ | Sigma | CVSS 3.1: 5.3 Medium | experimental | [card](cards/cve-2026-133275.md) |
| 2026-11-26 | CVE-2026-103406 | Juniper Session Smart Conductor runs commands as root from a crafted Salt minion ID | Advisory | CVSS 3.1: 9.8 Critical | advisory | [advisory](advisories/cve-2026-103406.md) |
| 2026-11-26 | CVE-2025-41450 | Danfoss AK-SM 800A refrigeration controller accepts a hidden "code of the day" instead of a password | Advisory | CVSS 3.1: 8.2 High | advisory | [advisory](advisories/cve-2025-41450.md) |
| 2026-11-26 | CVE-2023-25915 | Danfoss AK-SM 800A refrigeration controller runs attacker commands | Advisory | CVSS 3.1: 8.8 High | advisory | [advisory](advisories/cve-2023-25915.md) |
| 2026-11-26 | CVE-2023-25914 | Danfoss AK-SM 800A refrigeration controller lets users read system files through its XML interface | Advisory | CVSS 3.1: 8.8 High | advisory | [advisory](advisories/cve-2023-25914.md) |
| 2026-11-25 | CVE-2026-136553 | Tenda RX3 router quick setup changes the admin password without checking the old one | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-136553.md) |
| 2026-11-25 | CVE-2026-136549 | Tenda RX3 router command injection through the remote-management "remoteIp" | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-136549.md) |
| 2026-11-25 | CVE-2026-132224 | Optimizely Web Experimentation signup flaw used to inject JavaScript into customer sites | Sigma, YARA | CVSS 3.1: 8.7 High | experimental | [card](cards/cve-2026-132224.md) |
| 2026-11-25 | CVE-2026-132165 | Drupal core lets outsiders use the installer on a live site | Sigma | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-132165.md) |
| 2026-11-25 | CVE-2026-131914 | Idunno.AntiCsrf (legacy ASP.NET library) deserializes the form token before checking it | Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-131914.md) |
| 2026-11-24 | CVE-2026-59415 | Spring AI TypesenseVectorStore document-ID injection lets callers delete other documents | Advisory | CVSS 3.1: 10.0 Critical | advisory | [advisory](advisories/cve-2026-59415.md) |
| 2026-11-24 | CVE-2026-135429 | Tabbycat lets anonymous users create, change and delete tournaments | Sigma, Suricata | CVSS 3.1: 9.1 Critical | experimental | [card](cards/cve-2026-135429.md) |
| 2026-11-24 | CVE-2026-135202 | backdoor (airwp-online.php) shipped in six WP connect WordPress plugins | Sigma, Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-135202.md) |
| 2026-11-24 | CVE-2026-134624 | N-able Mail Assure (SpamExperts) server-side request forgery in the LDAP sync connection check | Advisory | CVSS 3.1: not yet scored | advisory | [advisory](advisories/cve-2026-134624.md) |
| 2026-11-24 | CVE-2026-133469 | Xen Orchestra login bypass with an empty-object auth cookie | Sigma, Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-133469.md) |
| 2026-11-23 | CVE-2026-134882 | TOTOLINK A7100RU router command injection through the OpenVPN export user name | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-134882.md) |
| 2026-11-23 | CVE-2026-131782 | Simple Shopping Cart WordPress plugin PHP object injection, no login needed | Advisory | CVSS 3.1: 9.8 Critical | advisory | [advisory](advisories/cve-2026-131782.md) |
| 2026-11-23 | CVE-2026-131754 | APCu Manager WordPress plugin PHP object injection, no login needed | Advisory | CVSS 3.1: 9.8 Critical | advisory | [advisory](advisories/cve-2026-131754.md) |
| 2026-11-23 | CVE-2026-121613 | ifm O3D, O3DP and O3X industrial 3D cameras accept commands and firmware without a login | Advisory | CVSS 3.1: 9.8 Critical | advisory | [advisory](advisories/cve-2026-121613.md) |
| 2026-11-23 | CVE-2026-115899 | Cribl Stream REST Collector runs attacker code hidden in pagination data | Advisory | CVSS 3.1: 9.8 Critical | advisory | [advisory](advisories/cve-2026-115899.md) |
| 2026-11-22 | CVE-2026-134292 | SurrealDB embedded JavaScript can call built-in functions an admin has denied | Advisory | CVSS 3.1: 9.8 Critical | advisory | [advisory](advisories/cve-2026-134292.md) |
| 2026-11-22 | CVE-2026-133993 | D-Link DIR-600L router stack overflow through an oversized UPnP "service" value | Sigma, Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-133993.md) |
| 2026-11-22 | CVE-2026-133867 | @fastify/express skips regex-mounted middleware inside plugins with a parameterized prefix | Advisory | CVSS 3.1: 9.1 Critical | advisory | [advisory](advisories/cve-2026-133867.md) |
| 2026-11-22 | CVE-2026-125294 | Nexter Blocks Pro (WordPress) registration lets a look-alike field name make a new user an Administrator | Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-125294.md) |
| 2026-11-22 | CVE-2026-124626 | @fastify/express skips path-scoped middleware, such as login checks, when a route segment is empty | Advisory | CVSS 3.1: 9.1 Critical | advisory | [advisory](advisories/cve-2026-124626.md) |
| 2026-11-21 | CVE-2026-76466 | Cisco Expressway clusters let an attacker run commands as root through the database service | Advisory | CVSS 3.1: 9.8 Critical | advisory | [advisory](advisories/cve-2026-76466.md) |
| 2026-11-21 | CVE-2026-133968 | MONAI Label lets anyone write files anywhere through the datastore "image" name | Sigma, Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-133968.md) |
| 2026-11-21 | CVE-2026-133680 | D-Link DCS-935L camera command injection through the Local Recording account and password | Suricata | CVSS 3.1: 9.9 Critical | experimental | [card](cards/cve-2026-133680.md) |
| 2026-11-21 | CVE-2026-123890 | VMware vCenter authentication bypass in the Directory Service | Advisory | CVSS 3.1: 9.8 Critical | advisory | [advisory](advisories/cve-2026-123890.md) |
| 2026-11-21 | CVE-2025-42884 | SAP NetWeaver Enterprise Portal JNDI injection | Advisory | CVSS 3.1: 6.5 Medium | advisory | [advisory](advisories/cve-2025-42884.md) |
| 2026-11-20 | CVE-2026-77367 | Daptin SQL injection through the sort parameter, no login needed | Sigma | CVSS 3.1: 9.4 Critical | experimental | [card](cards/cve-2026-77367.md) |
| 2026-11-20 | CVE-2026-77312 | Flyto2 Core file-writing modules can write outside the sandbox (incomplete earlier fix) | Advisory | CVSS 3.1: 10.0 Critical | advisory | [advisory](advisories/cve-2026-77312.md) |
| 2026-11-20 | CVE-2026-133493 | D-Link DIR-600L router command injection in the UPnP event handler | Advisory | CVSS 3.1: 10.0 Critical | advisory | [advisory](advisories/cve-2026-133493.md) |
| 2026-11-20 | CVE-2026-114516 | Etherpad lets anyone read server files through encoded backslashes in /static/ | Sigma, Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-114516.md) |
| 2026-11-18 | CVE-2026-61680 | WeGIA lets anyone create charge (billing) records without logging in | Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-61680.md) |
| 2026-11-18 | CVE-2026-130856 | 53AIHub lets anyone re-run the installer and take over admin accounts | Sigma | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-130856.md) |
| 2026-11-18 | CVE-2026-130583 | Rootways Authorize.net CIM Pro (Magento 2) Apple Pay SSRF reads store secrets | Sigma, Suricata | CVSS 3.1: 9.3 Critical | experimental | [card](cards/cve-2026-130583.md) |
| 2026-11-18 | CVE-2026-115731 | Puppet Server runs attacker code from a crafted agent report | Advisory | CVSS 3.1: 9.9 Critical | advisory | [advisory](advisories/cve-2026-115731.md) |
| 2026-11-18 | CVE-2026-100397 | Rucio accepts SSH challenge nonces as login tokens (log in as any account, including root) | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-100397.md) |
| 2026-11-17 | CVE-2026-130072 | Cloud Commander unauthenticated file rename with path traversal | Suricata | CVSS 3.1: 9.1 Critical | experimental | [card](cards/cve-2026-130072.md) |
| 2026-11-17 | CVE-2026-130071 | go1cms lets anyone edit any record, including user accounts | Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-130071.md) |
| 2026-11-17 | CVE-2026-129955 | NodePress admin login works with the built-in default password "root" | Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-129955.md) |
| 2026-11-17 | CVE-2026-129941 | Prime CMS lets anyone register an admin account through GraphQL | Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-129941.md) |
| 2026-11-17 | CVE-2026-129448 | Apache Roller XML-RPC deserializes attacker objects before login | Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-129448.md) |
| 2026-11-16 | INC Ransom | post-access behavior on Windows (4 Sigma rules) | Sigma | Behavior rule (no CVSS) | experimental | [card](cards/actor-incransom.md) |
| 2026-11-16 | CVE-2026-129483 | Cyrus SASL's SRP mechanism lets anyone log in as any user without the password | Advisory | CVSS 3.1: 9.1 Critical | advisory | [advisory](advisories/cve-2026-129483.md) |
| 2026-11-16 | CVE-2026-129451 | DrayTek Vigor2960 path traversal in the guest-list export name lets an admin write and delete files as root | Suricata | CVSS 3.1: 9.9 Critical | experimental | [card](cards/cve-2026-129451.md) |
| 2026-11-16 | CVE-2026-129450 | DrayTek Vigor2960 path traversal in the web-backup archive name lets an admin write and delete files as root | Suricata | CVSS 3.1: 9.9 Critical | experimental | [card](cards/cve-2026-129450.md) |
| 2026-11-16 | CVE-2026-125769 | Advanced Form Integration (WordPress) privilege escalation to administrator | Advisory | CVSS 3.1: 9.8 Critical | advisory | [advisory](advisories/cve-2026-125769.md) |
| 2026-11-16 | CVE-2026-122662 | Document Library Pro (WordPress) PHP object injection without login | Advisory | CVSS 3.1: 9.8 Critical | advisory | [advisory](advisories/cve-2026-122662.md) |
| 2026-11-15 | CVE-2026-129449 | DrayTek Vigor2960 command injection through a multipart field name in the switch-config upload | Suricata | CVSS 3.1: 9.9 Critical | experimental | [card](cards/cve-2026-129449.md) |
| 2026-11-15 | CVE-2026-129444 | D-Link DSL-6740C modem ships a hard-coded FTP account with full access | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-129444.md) |
| 2026-11-15 | CVE-2026-129353 | D-Link DIR-600L login page stack overflow from an oversized "id" or "password", before login | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-129353.md) |
| 2026-11-15 | CVE-2026-129351 | TRENDnet TEW-657BRM router web server overflow from an oversized ".htm" request, before login | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-129351.md) |
| 2026-11-15 | CVE-2026-129250 | Edimax BR6478ACV2 router buffer overflow from an oversized PPTP user name | Suricata | CVSS 3.1: 9.9 Critical | experimental | [card](cards/cve-2026-129250.md) |
| 2026-11-14 | CVE-2026-63079 | RBH Integra32 access-control server runs attacker code as SYSTEM through its old .NET Remoting port | Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-63079.md) |
| 2026-11-14 | CVE-2026-129171 | NginxPulse log dashboard lets anyone run SQL through its stats API (no login) | Sigma, Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-129171.md) |
| 2026-11-14 | CVE-2026-126173 | AutomatorWP Webhooks lets anyone reset a WordPress admin's password (specific setup only) | Advisory | CVSS 3.1: 9.8 Critical | advisory | [advisory](advisories/cve-2026-126173.md) |
| 2026-11-14 | CVE-2026-123039 | Check Point Gaia DynamicCLI daemon runs any local user's command as root | Sigma | CVSS 3.1: 7.8 High | experimental | [card](cards/cve-2026-123039.md) |
| 2026-11-14 | CVE-2026-114713 | UnrealIRCd lets any ordinary user inject server-to-server commands on linked networks | Advisory | CVSS 3.1: 8.6 High | advisory | [advisory](advisories/cve-2026-114713.md) |
| 2026-11-13 | CVE-2026-127275 | Linksys EA8100 router lets anyone on the network change two settings without logging in | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-127275.md) |
| 2026-11-13 | CVE-2026-126378 | Vvveb CMS lets an admin upload a PHP web shell inside a theme ZIP (nginx deployments) | Advisory | CVSS 3.1: 9.1 Critical | advisory | [advisory](advisories/cve-2026-126378.md) |
| 2026-11-13 | CVE-2026-124014 | Copeland XWEB EVO refrigeration controller lets anyone overwrite its system configuration | Suricata | CVSS 3.1: 9.1 Critical | experimental | [card](cards/cve-2026-124014.md) |
| 2026-11-13 | CVE-2026-124010 | Copeland XWEB EVO refrigeration controller runs any command as root from one web request | Sigma, Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-124010.md) |
| 2026-11-13 | CVE-2026-119077 | ELEX WordPress HelpDesk plugin runs attacker code through a serialized object in a ticket label | Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-119077.md) |
| 2026-11-12 | CVE-2026-67449 | Portabase lets anyone overwrite its master encryption key through an upload header | Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-67449.md) |
| 2026-11-12 | CVE-2026-126768 | OpsTree REMS lets anyone log in as admin by setting an "is_local_auth" flag | Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-126768.md) |
| 2026-11-12 | CVE-2026-126259 | FortiOS high-availability clusters can be taken over with crafted HA packets | Advisory | CVSS 3.1: 9.8 Critical | advisory | [advisory](advisories/cve-2026-126259.md) |
| 2026-11-12 | CVE-2026-124814 | Ultimate Addons for Elementor Forms (WordPress) lets anyone upload a PHP file and take over the site | Advisory | CVSS 3.1: 9.8 Critical | advisory | [advisory](advisories/cve-2026-124814.md) |
| 2026-11-12 | CVE-2026-110697 | Red Hat Quay leaks other tenants' robot-account tokens through an underscore in a namespace name | Advisory | CVSS 3.1: 9.9 Critical | advisory | [advisory](advisories/cve-2026-110697.md) |
| 2026-11-11 | CVE-2026-20320 | Cisco BroadWorks reads attacker-chosen files through XML external entities in OCI-P messages | Suricata | CVSS 3.1: 7.5 High | experimental | [card](cards/cve-2026-20320.md) |
| 2026-11-11 | CVE-2026-125350 | Chrome and other Chromium browsers can run attacker code from a crafted web page (XML use-after-free) | Advisory | CVSS 3.1: 8.8 High | advisory | [advisory](advisories/cve-2026-125350.md) |
| 2026-11-11 | CVE-2026-124194 | Microsoft Outlook spoofing because a risky action happens without warning the user | Advisory | CVSS 3.1: 6.5 Medium | advisory | [advisory](advisories/cve-2026-124194.md) |
| 2026-11-11 | CVE-2026-116606 | Barracuda Email Security Gateway lets anyone with access to the admin interface import a configuration without logging in | Advisory | CVSS 3.1: not yet scored | advisory | [advisory](advisories/cve-2026-116606.md) |
| 2026-11-11 | CVE-2026-111560 | Barracuda appliances run attacker commands as root through the timezone setting | Advisory | CVSS 3.1: not yet scored | advisory | [advisory](advisories/cve-2026-111560.md) |
| 2026-11-10 | CVE-2026-125086 | D-Link M60 mesh router's MQTT broker accepts a hard-coded admin/admin login | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-125086.md) |
| 2026-11-10 | CVE-2026-123218 | IBM Aspera Faspex lets a logged-in user become a full administrator | Advisory | CVSS 3.1: 9.8 Critical | advisory | [advisory](advisories/cve-2026-123218.md) |
| 2026-11-10 | CVE-2026-123158 | OpenSSH password login bypass ("SSHole") on some Linux systems built without PAM | Advisory | CVSS 3.1: 8.1 High | advisory | [advisory](advisories/cve-2026-123158.md) |
| 2026-11-10 | CVE-2026-116779 | FreeSWITCH runs API commands sent in a SIP chat MESSAGE addressed to "api+" | Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-116779.md) |
| 2026-11-10 | CVE-2026-102895 | GPUStack grants admin to anyone whose request looks like it came from localhost | Sigma, Suricata | CVSS 3.1: 9.8 Critical | experimental | [card](cards/cve-2026-102895.md) |
| 2026-11-09 | CVE-2026-124580 | Feiyuxing VW2100 / VEC10GP command injection via the WeChat Wi-Fi login "extend" value | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-124580.md) |
| 2026-11-09 | CVE-2026-124560 | D-Link DIR-878 router heap overflow via the "uid" value in the CAPTCHA settings call | Advisory | CVSS 3.1: 9.8 Critical | advisory | [advisory](advisories/cve-2026-124560.md) |
| 2026-11-08 | CVE-2026-124058 | TOTOLINK CA300-PoE buffer overflow via an oversized "ApCliKeyStr" repeater password | Suricata | CVSS 3.1: 9.1 Critical | experimental | [card](cards/cve-2026-124058.md) |
| 2026-11-08 | CVE-2026-124057 | TOTOLINK CA300-PoE buffer overflow via an oversized "Key1Str1" Wi-Fi key | Suricata | CVSS 3.1: 9.1 Critical | experimental | [card](cards/cve-2026-124057.md) |
| 2026-11-08 | CVE-2026-123614 | imgproxy heap overflow from an ICO image that lies about its size | Advisory | CVSS 3.1: 9.8 Critical | advisory | [advisory](advisories/cve-2026-123614.md) |
| 2026-11-08 | CVE-2026-122041 | Checkout Field Editor for WooCommerce (Pro) lets anyone delete site media files | Advisory | CVSS 3.1: 9.1 Critical | advisory | [advisory](advisories/cve-2026-122041.md) |
| 2026-11-07 | CVE-2026-71495 | Wanderer trail app lets anyone make the server fetch internal addresses (SSRF) | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-71495.md) |
| 2026-11-07 | CVE-2026-19868 | SonicWall SSL-VPN lets some users skip SAML login and MFA | Advisory | CVSS 3.1: 7.5 High | advisory | [advisory](advisories/cve-2026-19868.md) |
| 2026-11-07 | CVE-2026-123966 | Tenda AC19 router heap overflow via an oversized "deviceId" in parental controls | Suricata | CVSS 3.1: 10.0 Critical | experimental | [card](cards/cve-2026-123966.md) |
| 2026-11-07 | CVE-2026-123958 | TOTOLINK CA300-PoE buffer overflow via oversized LAN DNS or language settings | Suricata | CVSS 3.1: 9.9 Critical | experimental | [card](cards/cve-2026-123958.md) |
| 2026-11-07 | CVE-2026-123957 | TOTOLINK CA300-PoE buffer overflow via an oversized "ipStart" setting | Suricata | CVSS 3.1: 9.9 Critical | experimental | [card](cards/cve-2026-123957.md) |
| 2026-11-07 | CVE-2026-118066 | LatePoint WordPress booking plugin account takeover with "IS NOT NULL" | Sigma | CVSS 3.1: 9.1 Critical | experimental | [card](cards/cve-2026-118066.md) |
<!-- feed:end -->

## What's inside

| Folder | Contents |
|---|---|
| [`advisories/`](advisories/) | Plain-English advisories for important vulnerabilities, especially ones that are actively exploited but have no published technical details yet |
| [`rules/`](rules/) | Detection rules: `sigma/`, `suricata/`, `yara/` |
| [`cards/`](cards/) | One **rule card** per vulnerability or threat actor: what the rule detects and why, the quoted source evidence, false-positive notes, test results, ATT&CK mapping, and what is still uncertain |
| [`tests/`](tests/) | The harmless test samples each rule was proven against (`match*` must alert, `nomatch*` must stay silent) |
| [`coverage/`](coverage/) | The [ATT&CK coverage map](coverage/README.md): which MITRE ATT&CK techniques the rules cover, as a table and an ATT&CK Navigator layer |
| [`docs/`](docs/) | [How we test](docs/how-we-test.md) and our [publishing policy](docs/release-policy.md) |

**Start with a card.** Two examples show the range:

- [`cards/cve-2026-118066.md`](cards/cve-2026-118066.md): a **Sigma** rule for web-server logs, with ready-to-use Splunk, Microsoft Sentinel and Elastic queries
- [`cards/cve-2026-123966.md`](cards/cve-2026-123966.md): a **Suricata** network rule

## Rule status levels

| Status | Meaning |
|---|---|
| `experimental` | Passed automated validation: syntax, it fires on the attack sample, and it stays silent on normal samples. Samples are built from the published advisory or proof of concept. |
| `test` | Also proven in a lab against the real vulnerable software or realistic traffic. |
| `stable` | In use for a period without problems. |

Severity is always the **CVSS v3.1** base score from NVD.

## Using these rules

- **Sigma:** convert with [sigma-cli](https://github.com/SigmaHQ/sigma-cli) for your SIEM, or use the ready-made queries in the rule's card. Map field names to your log source.
- **Suricata:** add the `.rules` file to your rule set and reload Suricata. Rules use `$HOME_NET` and `$EXTERNAL_NET`.
- **Network rules only see clear text.** HTTPS traffic must be decrypted, or the sensor placed behind TLS termination.
- **Test in your own environment first,** especially anything marked `experimental`. Each card's false-positive notes
  say what to watch for.

Feedback is welcome. If a rule misses a variant or fires on normal traffic, please open an issue.

## License

Rules are licensed under the [Detection Rule License (DRL) 1.1](LICENSE.md). You may use, share and modify them,
including commercially, as long as you keep the author attribution (the `MTS` prefix in alert names and the author
metadata) and a link to the source.

**Provided as-is, without warranty.** No detection rule catches every variant of an attack. Use these as one layer of
your defenses.
