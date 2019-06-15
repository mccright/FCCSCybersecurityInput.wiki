#### Some relatively-random cybersecurity incidents as an introduction  
(use 'current' incidents... and there should be no trouble finding 'current' incidents whenever the session is presented):  

 *  Last Friday ZDNet published a note by Steve Ranger announcing that the hacking group believed to be behind a successful attack on industrial control systems at a petrochemical plant in Saudi Arabia are now poking at US and Asia-Pacific power grids.  Malware linked malware to a Russian state owned research lab targeted safety systems and was designed to cause loss of life or physical damage.  The attacks begin by getting a foothold using lists of previously stolen credentials and by coaxing targeted users to '*click*' - email, browser plug-ins, watering-hole links, etc.    [https://www.zdnet.com/article/this-most-dangerous-hacking-group-is-now-probing-power-grids/](https://www.zdnet.com/article/this-most-dangerous-hacking-group-is-now-probing-power-grids/)  

 * Last Thursday The U.S. Securities and Exchange Commission published an alert about risks associated with misconfigured data storage systems. SEC inspections find that companies have failed to properly secure network-accessible storage systems - for example misconfigured network attached storage [NAS], databases, and cloud storage servers.  "Although the majority of these network storage solutions offered encryption, password protection, and other security features designed to prevent unauthorized access, [OCIE] examiners observed that firms did not always use the available security features."   The SEC highlighted three core issues: 1. misconfiguring the security settings; 2. inadequate oversight of vendor-provided third-party services; 3. unfamiliarity with their data led companies to configure inappropriate access.   [https://www.zdnet.com/article/sec-security-alert-warns-about-misconfigured-nas-dbs-and-cloud-storage-servers/](https://www.zdnet.com/article/sec-security-alert-warns-about-misconfigured-nas-dbs-and-cloud-storage-servers/) also [https://threatpost.com/files-exposed-record-misconfigs/145177/](https://threatpost.com/files-exposed-record-misconfigs/145177/)  

 * Last Thursday Yubico announced a vulnerability in some of their hardware tokens used in high-security use cases.  Yubico will be replacing the vulnerable YubiKey FIPS security keys for all users that request them.  This follows a similar hardware token vulnerability and replacement program by Google last month.  These types of tokens are generally used in strong 2-factor authentication systems, were vulnerabilities cannot be ignored.  [https://www.yubico.com/support/security-advisories/ysa-2019-02/](https://www.yubico.com/support/security-advisories/ysa-2019-02/) and [https://security.googleblog.com/2019/05/titan-keys-update.html](https://security.googleblog.com/2019/05/titan-keys-update.html)  

 * Last Monday researchers disclosed that major vulnerabilities in HSMs (Hardware Security Modules) were impacting financial services enterprises, cloud providers, governments, and more.  HSMs are hardware-isolated crypto devices that store and manipulate sensitive information like digital keys, passwords, PINs, and other secrets.  They are add-in cards in servers, PCs, even some mobile devices, network-connected encryption devices, or units that look like USB-connected thumb drives.  Two security researchers revealed vulnerabilities [*back doors*] in HSMs that can be exploited remotely to retrieve sensitive data stored inside these specialized computer components.  [https://cryptosense.com/blog/how-ledger-hacked-an-hsm/](https://cryptosense.com/blog/how-ledger-hacked-an-hsm/) and related [https://cryptosense.com/blog/the-untold-story-of-pkcs11-hsm-vulnerabilities/](https://cryptosense.com/blog/the-untold-story-of-pkcs11-hsm-vulnerabilities/)  

 * Last month Microsoft released security updates for some out-of-support systems to fix a bug that could be weaponized as a worm if exploited.
 [https://www.darkreading.com/endpoint/microsoft-patches-wormable-vuln-in-windows-7-2003-xp-server-2008/d/d-id/1334709](https://www.darkreading.com/endpoint/microsoft-patches-wormable-vuln-in-windows-7-2003-xp-server-2008/d/d-id/1334709)
 This is a critical **unauthenticated, remote code execution** flaw in Remote Desktop Services (RDS, also known as Terminal Services) which affects some older versions of Windows
 This type of vulnerability supports malware propagating across vulnerable machines -- 'worm' behavior.  

 * Last month, more than a week after a ransomware cyberattack hobbled Baltimore’s computer network, city officials were still saying they can’t predict when its operations will be up and running...  Some of their operations remain unavailable.
 [https://wtop.com/baltimore/2019/05/8-days-after-cyberattack-baltimores-network-still-hobbled/](https://wtop.com/baltimore/2019/05/8-days-after-cyberattack-baltimores-network-still-hobbled/)
Their email was out for weeks.  They still cannot fully support financial or property transactions.   

 * Last month, the more than 1.5 billion WhatsApp users learned that the application's end-to-end encryption failed to stop attacks against its audio call features that **allowed attackers to install malware & conduct surveillance on exploited users -- even when they did not even answer the attacker's call**.
 [https://www.wired.co.uk/article/whats-app-hacked](https://www.wired.co.uk/article/whats-app-hacked)  

### 'Cybersecurity' - What is it?  
Discuss the breadth of this topic: [https://en.wikipedia.org/wiki/Computer_security](https://en.wikipedia.org/wiki/Computer_security) and [https://en.wikipedia.org/wiki/Category:Computer_security](https://en.wikipedia.org/wiki/Category:Computer_security)  

RESOURCES 
------------------- 
* List of Data Breaches [https://en.wikipedia.org/wiki/List_of_data_breaches](https://en.wikipedia.org/wiki/List_of_data_breaches)  
* Brian Krebs' Data Breaches in Depth [https://krebsonsecurity.com/category/data-breaches/](https://krebsonsecurity.com/category/data-breaches/)  
* Data Breach Today [https://www.databreachtoday.com/](https://www.databreachtoday.com/)  
* Privacy Rights Clearinghouse [https://www.privacyrights.org/data-breaches](https://www.privacyrights.org/data-breaches)  
* Data Breaches Reported to the State of Iowa [https://www.iowaattorneygeneral.gov/for-consumers/security-breach-notifications/](https://www.iowaattorneygeneral.gov/for-consumers/security-breach-notifications/)  
* ';--have i been pwned? [https://haveibeenpwned.com/](https://haveibeenpwned.com/)  