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

0: Ignored, such rules do not generate alerts in the Wazuh Dashboard <br>
1-6: Regular system events, such as process creation, login, web request<br>
7-11: Notable events or security notifications (e.g., low-priority IDS alerts)<br>
12-14: High-severity events or attack indicators (e.g., suspicious process)<br>
15: Critical alerts that require your immediate attention and response <br>
Testing Rules
Continue with the TryHackMe web event source from the previous task, but now use these events:<br>
<img width="1124" height="144" alt="image" src="https://github.com/user-attachments/assets/1e9916f3-965c-4aeb-830a-7d1475633a7d" /> <br>
Let's say you want to detect a successful login to the admin page. For this, you need two rules.

The first rule captures logs parsed by the thm-web decoder (level=0)<br>
The second detects and alerts on every admin page login (level=12)<br>
<img width="1127" height="432" alt="image" src="https://github.com/user-attachments/assets/d7e6905a-9cec-4fbf-a7c3-01c7fb470094" /> <br>
Before testing in Wazuh, note that status and url filters don't follow the <field name="x"> format. Wazuh reserves certain field names, such as status, url, user, and srcip, so they require dedicated tags, such as <status> and <url>. Beyond that, the syntax should be familiar to you: all field names come directly from the decoder.

Next, upload the rules to the local_rules.xml file via Server Management > Rules:<br>
<img width="1895" height="605" alt="image" src="https://github.com/user-attachments/assets/f3ac95d5-958a-46a3-aba0-4841adc106e9" /> <br>
Finally, paste the events into the Ruleset Test, clear the session, and verify if any rules matched.
In the output, you should see that one out of three events matched the level 12 rule:<br>
<img width="1904" height="638" alt="image" src="https://github.com/user-attachments/assets/ae73059f-10e0-4c2f-9d47-70e9349dc664" /> <br>
Once rules are saved, they will analyze all incoming logs and generate alerts on every match.
Check out the Explore > Discover page in Wazuh to see the alerts coming from real endpoints.<br>
Answer the questions below
<br>
<img width="1161" height="269" alt="image" src="https://github.com/user-attachments/assets/b8f24264-0aac-4d46-9e7b-0e96e786a3fa" />​<br>
<br>
[Task4]-Advanced Roles <br>
CDB Lists (Lookups)
CDB (constant database) is a file on the Wazuh server that contains enrichment fields or indicators of compromise. For enrichment, such files may contain Windows event code descriptions or asset inventory mappings. For threat intel, they may contain malicious IPs, domains, or file hashes. You can write a detection rule whenever a field from the event matches one of the CDB lists:<br>
<img width="833" height="240" alt="image" src="https://github.com/user-attachments/assets/35835b22-130e-4510-8d16-43322d722203" /> <br>
The rule above is a classic example of using CDB lists. The rule:

1-Expands the rule with ID 200000 that you applied in the previous task
2-Uses a CDB list located at [/var/ossec/]etc/lists/malicious-ioc/malicious-ip
3-Compares the srcip field from the event with every malicious IP within the CDB list
4-If there is a match, it generates a level 15 alert (Critical severity)<br>
Frequency-Based Rules
Classic field-matching rules work for independent events, but it is often necessary to alert on suspicious sequences of events, such as brute-force or DoS attacks. You can do it in Wazuh by using the frequency and timeframe rule properties. For example, the rule below is triggered if there are 3 failed logins within 60 seconds:<br>
<img width="699" height="461" alt="image" src="https://github.com/user-attachments/assets/fc2d44b6-5765-4048-9e38-b820458c4d1f" /> <br>
The rule with ID 200004 works like this:

1-Checks if the event matches the conditions of rule 200003 (<if_matched_sid>)
2-Groups matched events into buckets by the srcip field (<same_srcip />)
3-Alerts every time the bucket has 3 events within 60 seconds (frequency="3", timeframe="60")
4-Comparing the rule above to Splunk's SPL, it is very similar to:<br>
index=web method=POST status=401 url=/admin/login.php
| bin _time span=60s
| stats count by _time, srcip
| where count > 3
<br>
Rule Pitfalls
Continuing the frequency-based rules topic, how would Wazuh log 8 login failures from a single IP?

-Option A: 8 Admin Page Failure (200003) alerts + 1 Admin Page Bruteforce (200004) alert
-Option B: 8 Admin Page Failure (200003) alerts + 2 Admin Page Bruteforce (200004) alerts
-Option C: 6 Admin Page Failure (200003) alerts + 2 Admin Page Bruteforce (200004) alerts <br>
The correct answer is Option C. Wazuh works pretty simply: it generates at most one alert per event, so if there are 8 login failure events, it will generate eight alerts (or fewer, if some events didn't match any existing rules). For this scenario, if all 8 failures come from a single IP within 60 seconds:<br>
<img width="1117" height="156" alt="image" src="https://github.com/user-attachments/assets/83df5100-db6a-4a39-a126-0d8b2e07373b" /> <br>
This logic may seem counterintuitive compared to other SIEM solutions and can be confusing when multiple rules "compete" to match the same event. To help reduce alert noise, Wazuh also provides an ignore property that suppresses repeated alerts. For example, <rule id="x" ignore="300"> silences further alerts from the same rule for the next 5 minutes.<br>
Testing Advanced Rules
To answer the questions below, edit the local_rules.xml file and add the CDB and frequency-based rules:<br>
<img width="1887" height="708" alt="image" src="https://github.com/user-attachments/assets/31970f82-94d1-4393-b126-10b526d5612d" /> <br>
Then, open Ruleset Test and paste the TryHackMe web logs listed below.
Don't forget to click Clear session whenever you make changes to the rules:<br>
<img width="942" height="217" alt="image" src="https://github.com/user-attachments/assets/da5f46a1-e3bc-4925-93b9-ed766b878c6d" /> <br>
Answer the questions below <br>
Question 1 - What MITRE tactic do you see in the Ruleset Test output for the brute-force alert? <br>
This answer is Credential Access. <br>
<img width="1128" height="89" alt="image" src="https://github.com/user-attachments/assets/f5ba54ff-1e37-4e57-b3ee-6aa752c3c8e1" /> <br>
Question 2 - Which IP address matched the CDB list and generated a "Bad IP" alert?<br>
<img width="931" height="205" alt="image" src="https://github.com/user-attachments/assets/f73f830d-d5a6-4fee-b196-9f9d2980e6a7" /> <br>
As we see the screenshoot, bad IP alert is: 158.51.96.38 <br>
<img width="1138" height="96" alt="image" src="https://github.com/user-attachments/assets/61f52800-5ab1-45c6-b394-b183ed82b772" /> <br>
<br>
[Task5]-Mini Challenge <br>
SOC Scenario
Your SOC has received a Wazuh level 15 alert about a brute-force attack on rick.brown user to the SRV-JMP01 server. Open Discover, build the table as shown in the screenshot below, and start the threat investigation! To see the same results as in the screenshot, please follow these steps:<br>
1-Apply this query: rule.id: (160001 or 60122)
(The query filters for two rules detecting failed logins)
2-Select the time: Last 10 years
(Or any other time range to include events for April 2026)
3-Build the table:
(You can add fields to the table by using the menu on the left)
-data.win.eventdata.targetUserName
-data.win.system.eventRecordID
-rule.description
<br>
<img width="1887" height="821" alt="image" src="https://github.com/user-attachments/assets/3569c76f-3414-4b42-9cfb-d0cf0cb894e1" /> <br>
Answer the questions below
<br>
Question 1 - How many times did the adversary try to log in to rick.brown? <br>
We go to Wazuh login with user and password.<br>
<img width="708" height="631" alt="image" src="https://github.com/user-attachments/assets/5f986c11-7cae-4be2-b431-e99667537fd2" /> <br>
Go to Discover<br>
<img width="511" height="512" alt="image" src="https://github.com/user-attachments/assets/6cc71ea1-19f5-4d37-a638-df34b143935c" /> <br>
<img width="1886" height="765" alt="image" src="https://github.com/user-attachments/assets/49b684b3-4c0c-4b27-a753-721aac7dd1dd" /><br>
Then apply this query: rule.id: (160001 or 60122) <br>
Select the time: Last 10 years <br>
And Build the table <br>
data.win.eventdata.targetUserName,data.win.system.eventRecordID,rule.description<br>
<img width="1547" height="554" alt="image" src="https://github.com/user-attachments/assets/19dcecbc-b5a8-445b-ab66-5ca86e0b227a" /> <br>
add target user name rick.brown <br>
<img width="1523" height="848" alt="image" src="https://github.com/user-attachments/assets/655bfbb4-07a0-4378-aa0e-a44518032aec" /> <br>
The result we see 18 hits<br>
<img width="1127" height="98" alt="image" src="https://github.com/user-attachments/assets/9d252615-fed6-481a-ab26-cf205fa5545c" /><br>
Question 2 - Find the definition of the brute force rule in the Wazuh rule files.
What is the hidden flag you see at the end of the rule file?<br>
We need to check rule file first by go to Server Management and click on Rule<br>
<img width="317" height="408" alt="image" src="https://github.com/user-attachments/assets/fc4caf98-5278-4255-91a1-b9fa366acbbd" /> <br>
<img width="1889" height="643" alt="image" src="https://github.com/user-attachments/assets/f21725e7-1f45-4e8e-9372-b9b01d46a1fc" /> <br>
We see number of rule has 4516 so we need to search rule by :  rule.id: (160001 or 60122) <br>
<img width="600" height="319" alt="image" src="https://github.com/user-attachments/assets/f19c1db0-ba1a-42b0-a63d-5bb79d62d8d1" /> <br>

<img width="1888" height="401" alt="image" src="https://github.com/user-attachments/assets/205f228b-3feb-4c94-ae58-14d0cc48e001" /> <br>


<img width="1242" height="615" alt="image" src="https://github.com/user-attachments/assets/c50165e9-04fc-4d33-bb09-9addb9ba6031" /> <br>
The flag: THM{wazuh_detection_engineer} <br>
<img width="1137" height="117" alt="image" src="https://github.com/user-attachments/assets/19b05c76-2120-481b-92f9-16d562a6c07a" /><br>
Question 3 - A CDB rule from the same file caught another adversarial action.
Which IP address matched the rule and generated Wazuh alerts? <br>
We check the rule again on wazuh and search rule.id: (160001 or 60122) <br>
<img width="354" height="161" alt="image" src="https://github.com/user-attachments/assets/a5a31ffc-b011-4e25-a016-972c2ef4bf73" /> <br>
We see ID has 150001,150002and 160001<br>
<img width="1402" height="393" alt="image" src="https://github.com/user-attachments/assets/b2f24629-7277-443f-979e-3623e9e88c75" /> <br>
Then go to discover on Wazuh again, query Rule ID: rule.id: (150001 or 150002 or 160001) <br>
<img width="908" height="326" alt="image" src="https://github.com/user-attachments/assets/214b07be-fc59-4f03-b9e7-13a7d05170ca" /> <br>
<img width="1892" height="669" alt="image" src="https://github.com/user-attachments/assets/cd7c3799-efcf-43c1-8a77-725f1314a18e" /> <br>
Check data.win.eventdata.destinationIp is 92.118.39.57 <br>
<img width="941" height="825" alt="image" src="https://github.com/user-attachments/assets/73f0496f-c460-4aee-87bd-97268d8424d0" /> <br>
<img width="1142" height="130" alt="image" src="https://github.com/user-attachments/assets/661618db-8a00-4395-a5a7-4aa109f579ce" /> <br>
Question 3 - Which program initiated the connection to the detected IP address?
Answer Example: curl.exe <br>
Check data.win.eventdata.image : C:\\Windows\\System32\\certutil.exe <br>
<img width="996" height="817" alt="image" src="https://github.com/user-attachments/assets/062fba46-2ec4-4cdf-bb55-3585ed92f460" /> <br>
<img width="1118" height="110" alt="image" src="https://github.com/user-attachments/assets/efa0de24-d55a-4100-b0e1-add2aad4572a" /> <br>
<br>
[Task6]- Fine-Tuning <br>
Alert Exclusions
Handling false positives in Wazuh is different from handling them in Splunk or Elastic. Rather than adding NOT filters directly to a rule, exclusions are implemented as child rules with level="0". Let's imagine a scenario below. The rule 100005 detects Auditd file creation events for files containing malware or shell keywords, and rule 100006 acts as an exclusion for it:<br>
<img width="836" height="442" alt="image" src="https://github.com/user-attachments/assets/09569606-731f-4865-b37d-c01529dc682c" /> <br>
How Wazuh processes exclusions

1-Evaluates the conditions of rule 100005
2-Checks for child rules and finds 100006
3-Evaluates the conditions of rule 100006
-If matched, the event is mapped to rule 100006. Since it has level="0", the event is discarded.
-If not matched, the event is mapped to rule 100005, and a level="12" alert appears in Discover.<br>
Fine-Tuning
To modify or tune a built-in rule, avoid editing its original XML file directly, as it may be overwritten during a Wazuh update. Instead, copy the rule into your local rulefile (e.g., overwrite_rules.xml), keep the same rule ID, and use the overwrite property. For example, to extend the rule from the previous section with the detection of dropper and linpeas keywords, you can use the rule below. Keep in mind that any existing exclusions may also need to be revisited after tuning.<br>
<img width="821" height="246" alt="image" src="https://github.com/user-attachments/assets/19f5c2c5-b431-4beb-8455-874ddc9ff793" /> <br>
Answer the questions below <br>
Question 1 - A Linux process creates a file named shell-checker-thm.sh.
What rule ID from the task will be triggered? <br>
<img width="812" height="435" alt="image" src="https://github.com/user-attachments/assets/4849f01b-374a-4a8d-b896-91dd17e69625" /> <br>
<img width="1134" height="117" alt="image" src="https://github.com/user-attachments/assets/060e0c6f-983b-400f-bf9b-5da8663c82bc" /> <br>
Question 2 - A Linux process creates a file named malware.elf.
What will be the level of the generated alert?<br>
<img width="792" height="218" alt="image" src="https://github.com/user-attachments/assets/7a13fb87-5aa3-4009-bae5-32d4d2f4c143" /> <br>
<img width="1130" height="114" alt="image" src="https://github.com/user-attachments/assets/d5d1ad5e-b874-40fe-88e7-55a73a7fe7e9" /> <br>
<br>
[Task7]-Conclusion<br>
You should now know how to create custom rules to expand your organization's detection capabilities. You would need to make many rules to cover a wide range of attacks, but each is necessary to improve your security further. As a recap, we learned the following:

-How decoders extract essential data from logs
-How rules use extracted data from decoders
-How rules are triggered and in what order
-How to customize, test, and fine-tune rules<br>
<img width="1135" height="133" alt="image" src="https://github.com/user-attachments/assets/71ac1d9a-ea46-40b9-8504-901ed951fc30" /> <br>

































































