<img width="1200" height="1200" alt="image" src="https://github.com/user-attachments/assets/6622a6ed-05bc-441e-be4d-36fce33688ce" /> <br>
Building Wazuh Rules <br>
Learn how to create rules in Wazuh for your environment.<br>
<br>
[Task1]-Introduction <br>
In the previous room, Exploring Wazuh, you learned about basic Wazuh concepts: decoders and rules. Out of the box, Wazuh has a comprehensive set of pre-configured rules, but there are still scenarios or risks unique to an organization that these rules may not cover. To compensate for this, organizations can create custom alert rules, which is the focus of this room.

Learning Objectives
Learn how important data is extracted from logs using Decoders
Learn how alerts are triggered using custom Wazuh Rules
Learn how to add new rules to extend detection capabilities
Learn how to simulate a real-world attack to test existing rules
Prerequisites
If you need a high-level overview of Wazuh features, visit the Exploring Wazuh room
Wazuh relies on regex, so brush up by checking out the Regular Expressions room
We'll use Sysmon logs as an example for this room, so consider the Sysmon room
Machine Access
We will interact with the Wazuh dashboard and server installed on a lab machine for this room. Start the lab machine in split-screen view by clicking on the Start Lab Machine button below. Leave the VM running for 5 minutes for Wazuh to finish setting up, and access the dashboard with these credentials:

URL: https://10-49-133-237.reverse-proxy.cell-prod-ap-south-1b.vm.tryhackme.com:8443
Username: thmuser
Password: TryHackMe! <br>
Answer the questions below <br>
Open Wazuh and let's continue! <br>
<img width="1141" height="144" alt="image" src="https://github.com/user-attachments/assets/4452b3d7-ba90-4726-91ad-4dde83539b35" /> <br>
<br>
[Task2]-Decoder <br>
Data Parsing
Wazuh can ingest logs from many sources and generate alerts based on their contents. Common formats like JSON, CSV, EVTX, and Syslog are supported out of the box. However, you may encounter logs in an unsupported format, such as the custom web access logs from the TryHackMe website below. Wazuh won't know how to read such logs, so you'd need to build a custom decoder.<br>
<img width="1121" height="98" alt="image" src="https://github.com/user-attachments/assets/29e28d9a-1104-4e03-8e2b-0ca1c774da6e" /> <br>
Understanding Decoders
To process the raw events and make them available for use in rules and dashboards, Wazuh uses decoders. Decoders are configurable event processors that use regex to extract fields and their values. Below is a custom decoder built for the TryHackMe web logs, divided into three blocks: <br>
<img width="1133" height="432" alt="image" src="https://github.com/user-attachments/assets/73f5b658-0ddf-4d39-8939-9967a40adf9e" /> <br>
Let's break down the three blocks of the thm-web decoder: <br>
<img width="1127" height="387" alt="image" src="https://github.com/user-attachments/assets/773c82db-ca6b-4199-9388-6b82a3a7bd8f" /> <br>
Decoding Step by Step
The log entry at the beginning of this task shows a GET request to the TryHackMe website. It contains many different fields, all of which are useful and should be extracted. While the extraction can be merged into a single decoder block, we split it into three parts for readability: the first checks if the event prefix matches the expected format, and the remaining two extract the fields using regular expressions. Below are step-by-step actions performed by the decoder:

1-The first block verifies the entry starts with an expected pattern:
Regex: ^\d+/\w+/\d+ \d+:\d+:\d+ WEB
Matches: 29/Mar/2025 13:36:36 WEB
Result: Match is verified, continuing to #2
2-The second block extracts hostname and source IP:
Regex: ^\S+ \S+ WEB (\S+) (\S+)
Matches: 29/Mar/2025 13:36:36 WEB tryhackme.com 203.45.12.88
Extracts: website=tryhackme.com, srcip=203.45.12.88
3-The third block continues the extraction of other fields:
Regex: "(\w+) (\S+) \S+" (\d+) ...
Matches: "GET /index.php HTTP/1.1" 200 ...
Extracts: method=GET, url=/index.php, status=200 ...
Eventually, Wazuh puts the extracted fields into JSON and saves the event for further rule processing: <br>
<img width="1121" height="301" alt="image" src="https://github.com/user-attachments/assets/461738d9-d657-4ffd-b25c-c5650c7bf552" /> <br>
Testing Decoders
In Wazuh, you can test decoders interactively. Open Server Management > Ruleset Test.
Once in there, paste the raw web logs from the beginning of this task and click Test: <br>
<img width="1898" height="750" alt="image" src="https://github.com/user-attachments/assets/5f24aad8-f0df-472d-9c3e-825096589f7a" /> <br>
You will see that no decoder matched. Let's create a new one in Server Management > Decoders.
Once in there, search for local_decoder.xml and open it. This is the file for your custom decoders.<br>
<img width="1894" height="757" alt="image" src="https://github.com/user-attachments/assets/35ecf38b-a5c4-4a00-9e35-304823f373a2" /> <br>
Paste the decoder blocks from this task, click Save, and then Reload to apply the changes.
Now, come back to Ruleset Test, click Clear session, and try again. The logs should be decoded! <br>
<img width="1907" height="645" alt="image" src="https://github.com/user-attachments/assets/e5bb0a17-1417-4f9a-b870-bb75ebb94f28" /> <br>
All future events from the TryHackMe website will now be processed using the custom decoder, allowing them to be parsed into specific fields, such as srcip and method. This is important because Wazuh rules can only operate on decoded data. Repeat the steps outlined above to answer the questions and proceed to the next task.<br>

Answer the questions below <br>
Question 1 - What decoded (parsed) field contains the value tryhackme.com? <br>
<img width="687" height="316" alt="image" src="https://github.com/user-attachments/assets/0e339845-d247-4851-9088-8f48e56e16b4" /> <br>
So the answer is website. <br>
<img width="1135" height="81" alt="image" src="https://github.com/user-attachments/assets/d672b8c1-2949-4005-bfdd-49674e993910" /> <br>
Question 2 - What is the last field extracted by the thm-web decoder? <br>
<img width="641" height="285" alt="image" src="https://github.com/user-attachments/assets/926ebcd2-a93a-4f60-a3a3-31670cc35d61" /> <br>
So the answer is useragent. <br>
<img width="1141" height="111" alt="image" src="https://github.com/user-attachments/assets/b09645aa-f6dc-4cb9-932d-3c0b556c9ac3" /> <br>
<br>
[Task3]-Wazuh Rules<br>
Wazuh Rules
Once decoders are ready, it's time to write some rules! The rules contain conditions to detect specific events using data extracted from decoders. Wazuh ships with hundreds of prebuilt rules, such as the Sysmon ruleset from GitHub(opens in new tab), but they are not sufficient for mature security teams. To compensate for this, let's review two custom rules: one that detects all Sysmon/1 events, and another that alerts on whoami, a commonly abused discovery command: <br>
<img width="1131" height="388" alt="image" src="https://github.com/user-attachments/assets/6ef33120-fb86-452e-a2a6-acb68ab062a2" /> <br>
A rule block has multiple options. In this case, the options that interest us at this moment are the following:<br>
<img width="1132" height="357" alt="image" src="https://github.com/user-attachments/assets/ca11780b-281c-4f96-8948-936e433a84ba" /> <br>
Rules in Wazuh are hierarchical. A parent rule defines base conditions, and child rules, like our whoami detector, extend them with more specific logic using if_group or if_sid. The parent is typically level 0, while children carry the actual severity. Refer to the Wazuh levels below, or check out the documentation(opens in new tab) for more details:

0: Ignored, such rules do not generate alerts in the Wazuh Dashboard
1-6: Regular system events, such as process creation, login, web request
7-11: Notable events or security notifications (e.g., low-priority IDS alerts)
12-14: High-severity events or attack indicators (e.g., suspicious process)
15: Critical alerts that require your immediate attention and response <br>

















