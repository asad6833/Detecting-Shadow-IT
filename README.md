# Detecting-Shadow-IT
🖥️ Step 1: Launch Wireshark (Kali Linux)
<img width="1500" height="1168" alt="wireshark" src="https://github.com/user-attachments/assets/4aa0ee96-1b2b-42ab-97fa-4db2ba35ba02" />
<img width="865" height="652" alt="image" src="https://github.com/user-attachments/assets/d50558fb-7ad3-4689-809c-d3ee1287d73f" />
<img width="1196" height="686" alt="image" src="https://github.com/user-attachments/assets/71607228-ad2f-4b4d-89de-0e087d76799f" />
What’s happening here:

Open Applications → Sniffing & Spoofing → Wireshark
Tool launches and is ready to analyze traffic
📂 Step 2: Open Packet Capture File
<img width="724" height="512" alt="image" src="https://github.com/user-attachments/assets/e0f00f74-6aa7-4113-aad8-272f09f7e6c0" />
<img width="729" height="510" alt="image" src="https://github.com/user-attachments/assets/88d27f16-7d3b-41ca-91bf-b155f9beed69" />
<img width="1200" height="658" alt="image" src="https://github.com/user-attachments/assets/dc65cee6-8b1c-40b5-8e7f-4101efa8f15c" />

**Steps:
Click File → Open
Navigate to:
Documents → Labfiles → Lab07
Open: traffic.pcapng**

🔍 Step 3: Apply DNS Filter (udp.port == 53)
<img width="888" height="618" alt="image" src="https://github.com/user-attachments/assets/cdea5c61-e41b-4ca1-b55c-a7c4dc0317e9" />
<img width="750" height="623" alt="image" src="https://github.com/user-attachments/assets/c69826ab-f95c-4784-98e0-599b04752463" />
<img width="766" height="604" alt="image" src="https://github.com/user-attachments/assets/098ea98b-aad7-4cc1-b9bf-5d0818a0094e" />

**Command used:

udp.port == 53
What this does:
Shows only DNS traffic
Helps detect domain queries to external sites**

**💾 Step 4: Export Filtered DNS Traffic**
<img width="729" height="619" alt="image" src="https://github.com/user-attachments/assets/1de759e1-93ec-4543-be21-0b74f3213be3" />
<img width="729" height="510" alt="image" src="https://github.com/user-attachments/assets/36a7ea7d-de7a-415f-8d26-78c0bb38bbcd" />
<img width="882" height="572" alt="image" src="https://github.com/user-attachments/assets/36226678-de67-483b-89c5-dc9528134eac" />

Steps:

Click File → Export Specified Packets
Save as:
dns.pcapng
Location:
Documents/Labfiles/Lab07

**🔎 Step 5: Find Dropbox / OneDrive Traffic**
<img width="1066" height="792" alt="image" src="https://github.com/user-attachments/assets/fbee4bda-4fd6-4625-890f-2f0b4b7fd092" />
<img width="888" height="618" alt="image" src="https://github.com/user-attachments/assets/e37d275c-a1e8-49ac-9679-b5ee15cbac49" />
<img width="1032" height="776" alt="image" src="https://github.com/user-attachments/assets/735601ab-4afe-4b35-ba87-5699ee7201f1" />

**Steps:

Click Edit → Find Packet
Change filter type → String
Search:
dropbox

Example Results Found:

www.dropbox.com
onedrive.live.com
drive.google.com



File Created:

Personal_Drives.txt

Content Example:

www.dropbox.com
onedrive.live.com
drive.google.com
box.com
**

🛡️ GPO Configuration Screenshots
⚙️ Step 7: Open Group Policy Management
<img width="868" height="616" alt="image" src="https://github.com/user-attachments/assets/43e3a833-36a1-4f7b-8064-905175d53f14" />
<img width="814" height="766" alt="image" src="https://github.com/user-attachments/assets/c6bf1071-7ad9-4ceb-bec9-2984420b0967" />
<img width="615" height="360" alt="image" src="https://github.com/user-attachments/assets/86745945-d97c-410a-acb3-e7d8be437b37" />


**Steps:

Open Server Manager
Go to Tools → Group Policy Management
Select:
Default Domain Policy
🚫 Step 8: Block URLs in Microsoft Edge Policy**
<img width="962" height="925" alt="image" src="https://github.com/user-attachments/assets/c6525241-9654-46ed-b8e1-1a44402fb1e2" />
<img width="1219" height="710" alt="image" src="https://github.com/user-attachments/assets/364582bb-423f-487c-92b5-4749ee058459" />
<img width="1012" height="537" alt="image" src="https://github.com/user-attachments/assets/5277a589-8aa1-4173-b34f-f5f13d2e0491" />

Path:

Computer Configuration
→ Administrative Templates
→ Microsoft Edge
→ Block access to a list of URLs

Configured Values:

dropbox.com
onedrive.live.com
drive.google.com
box.com

🔄 Step 9: Apply Policy (gpupdate)
<img width="1303" height="622" alt="image" src="https://github.com/user-attachments/assets/952c5145-3076-4b1f-9143-4ddcfbb5d08a" />
<img width="559" height="283" alt="image" src="https://github.com/user-attachments/assets/f839e84c-2014-495e-a5a6-f58f055177a8" />
<img width="586" height="444" alt="image" src="https://github.com/user-attachments/assets/4df06e5c-245f-470f-9902-3af0ef635be5" />


Command:

gpupdate
🚷 Step 10: Verify Website Blocking

<img width="1691" height="751" alt="image" src="https://github.com/user-attachments/assets/1f2d866b-310b-4c54-939f-2c7ed08b2185" />


Result in Browser:

dropbox.com is blocked
