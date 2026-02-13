Install the below packages,

<img width="602" height="20" alt="image" src="https://github.com/user-attachments/assets/9989eaf5-272a-4183-9a0d-c0ce852341c4" />
<img width="487" height="25" alt="image" src="https://github.com/user-attachments/assets/aad82fe2-4ae3-4bb7-aa62-7d7e7e825bdc" />
<img width="555" height="26" alt="image" src="https://github.com/user-attachments/assets/22524d07-0c63-4482-9a28-2ef072ded11d" />

Add below OS groups,

<img width="511" height="100" alt="image" src="https://github.com/user-attachments/assets/172a2e89-0314-43f9-a4ce-935f1d21f0e9" />

Add asmdba as secondary group to Oracle user,

<img width="537" height="33" alt="image" src="https://github.com/user-attachments/assets/522c825b-fd88-49e4-abcd-482dd7e64148" />

Create Grid User

<img width="1034" height="41" alt="image" src="https://github.com/user-attachments/assets/e9d3138e-f02c-4c86-b846-6565422c65cc" />

Change the password for Oracle and Grid user

<img width="671" height="305" alt="image" src="https://github.com/user-attachments/assets/2dab9160-622b-4ee7-bd4b-07ae0cc729f1" />

Create the Directories for Oracle Database installation

<img width="761" height="100" alt="image" src="https://github.com/user-attachments/assets/741525c6-ecb4-44e9-9a93-e213707dd3fc" />

Create the Directories for Oracle Grid installation

<img width="802" height="169" alt="image" src="https://github.com/user-attachments/assets/af4a519a-9877-4704-bd44-f07c7705c4d7" />

# # 2. Configure Oracle ASM

Let us configure Oracle ASM

<img width="846" height="358" alt="image" src="https://github.com/user-attachments/assets/8af468b6-88ad-4a47-9087-ac0cb2dc3e38" />

Load / initiate Oracle ASM

<img width="697" height="153" alt="image" src="https://github.com/user-attachments/assets/27f9a324-5948-4310-b8e3-c99899b48080" />

Add 30GB Harddisk

<img width="304" height="18" alt="image" src="https://github.com/user-attachments/assets/3aedf91f-1f46-4fff-b072-c08319f97ab8" />

<img width="1060" height="571" alt="image" src="https://github.com/user-attachments/assets/c2b10f32-98b8-4549-9483-095d17d78e1f" />

<img width="1076" height="604" alt="image" src="https://github.com/user-attachments/assets/a0e25356-1c27-4e0e-aa3c-825eb804e084" />

<img width="1069" height="617" alt="image" src="https://github.com/user-attachments/assets/4cd5fd34-f894-4624-b103-41348b27121e" />

<img width="1057" height="616" alt="image" src="https://github.com/user-attachments/assets/0efcfcc9-01b7-40a0-85bd-1cb5d2ef28bc" />

<img width="845" height="570" alt="image" src="https://github.com/user-attachments/assets/c760a9c1-3d42-4cdc-b667-54985790cc2a" />

## Start virtual machine and login as root user to format the newly added disk

<img width="627" height="546" alt="image" src="https://github.com/user-attachments/assets/7b738f19-0580-4973-886c-0f39dc8352f9" />

## In the above output the/dev/sdb is not yet formatted. Let's create 2 partitions on sdb

<img width="676" height="208" alt="image" src="https://github.com/user-attachments/assets/5253fe17-deb4-4a5d-9594-b000ab2eeb26" />
<img width="634" height="481" alt="image" src="https://github.com/user-attachments/assets/a94e303e-f0fc-4617-bf21-bbaeafe9e544" />

# 3. Create separate ASM Disk for each partition

<img width="567" height="291" alt="image" src="https://github.com/user-attachments/assets/d8ddd113-c429-4d74-a7ca-ebf621e0a24f" />

To check asm disks
<img width="432" height="183" alt="image" src="https://github.com/user-attachments/assets/3560672c-f3d8-4f89-bade-aae4104513fd" />

# 4. Install Grid Software


## Edit Grid user Bash_Profile but take .bash_profile backup before editing it

## From Grid user,

<img width="1094" height="541" alt="image" src="https://github.com/user-attachments/assets/cb99aa7a-a34f-45ae-94fc-bc26bd5470cb" />

### Save and close vi editor. Execute the bash profile and check the environment variables

<img width="759" height="364" alt="image" src="https://github.com/user-attachments/assets/5889bf24-f558-40c2-bbf0-ce3e0267279e" />

# From Root user,

<img width="886" height="359" alt="image" src="https://github.com/user-attachments/assets/84ff105a-9b8e-4932-8356-6195fb642289" />

## Unzip 19c grid software under grid home

<img width="816" height="71" alt="image" src="https://github.com/user-attachments/assets/32a7d8c2-1a54-4edc-b595-66e03218997c" />

<img width="615" height="42" alt="image" src="https://github.com/user-attachments/assets/8ccf1d88-5704-4dd7-805c-e7d19a27702a" />

## From Grid user,

<img width="621" height="63" alt="image" src="https://github.com/user-attachments/assets/b1a8e07b-7c7b-4e8b-a9e4-3f7d14a18277" />

<img width="809" height="631" alt="image" src="https://github.com/user-attachments/assets/b9966592-f2d9-4a7a-8c4b-4084ce841008" />

<img width="417" height="177" alt="image" src="https://github.com/user-attachments/assets/5eb29b09-8ee8-4833-8f7a-4c63e2623cc8" />

<img width="806" height="631" alt="image" src="https://github.com/user-attachments/assets/0b20f9da-38c9-4781-84bf-e1d8f435a950" />

<img width="804" height="616" alt="image" src="https://github.com/user-attachments/assets/4855e8a5-bcf2-4ce5-ae9b-abfea8fb9a6e" />

<img width="802" height="637" alt="image" src="https://github.com/user-attachments/assets/75fa3b2f-3ac0-43db-b480-28768e4fc8cf" />

<img width="828" height="657" alt="image" src="https://github.com/user-attachments/assets/7bbab341-28e5-46fd-85eb-26f652cc39b0" />

<img width="807" height="637" alt="image" src="https://github.com/user-attachments/assets/f9363e3f-5dfd-45e5-9a10-fafca3a4480f" />

<img width="807" height="650" alt="image" src="https://github.com/user-attachments/assets/3905d985-d6c1-41b8-b940-c54f698c4017" />

<img width="818" height="642" alt="image" src="https://github.com/user-attachments/assets/efa8a93f-516e-4a1e-8914-e91b8fe6b188" />

<img width="804" height="636" alt="image" src="https://github.com/user-attachments/assets/e96e5b0b-5a7e-4469-b8a3-18aeab495c56" />

<img width="588" height="422" alt="image" src="https://github.com/user-attachments/assets/ff44daca-38c0-455d-93ac-c9d90c6aec1a" />

<img width="988" height="71" alt="image" src="https://github.com/user-attachments/assets/fdf62448-5196-4ef2-a34d-8f9007a3f25a" />

<img width="803" height="632" alt="image" src="https://github.com/user-attachments/assets/314deba8-6528-49cc-81f2-ca355d40ab4c" />

<img width="807" height="632" alt="image" src="https://github.com/user-attachments/assets/b09ef580-a0c6-41b8-9194-f94c1ae62a1c" />

<img width="812" height="650" alt="image" src="https://github.com/user-attachments/assets/d5a1e91b-c172-499b-8984-521306c44725" />

<img width="626" height="380" alt="image" src="https://github.com/user-attachments/assets/c4bacd91-0de3-452e-b43d-94c66200c151" />

<img width="620" height="83" alt="image" src="https://github.com/user-attachments/assets/b9a759ca-081a-4b9b-8459-1397191e49c8" />

<img width="694" height="258" alt="image" src="https://github.com/user-attachments/assets/470cf050-7e27-4c5b-a61e-65689ba7243e" />

<img width="1066" height="445" alt="image" src="https://github.com/user-attachments/assets/b74f9925-2d48-4065-a5b9-6d8f60534b44" />

<img width="783" height="621" alt="image" src="https://github.com/user-attachments/assets/9af3097b-63f5-495e-b019-31e641c9ba80" />

<img width="687" height="109" alt="image" src="https://github.com/user-attachments/assets/2de1f2ce-2e78-4d67-ba48-4ff1aea6cf1b" />

<img width="942" height="597" alt="image" src="https://github.com/user-attachments/assets/53856042-bcea-432a-9cd7-d3142c4b4e12" />

<img width="941" height="622" alt="image" src="https://github.com/user-attachments/assets/086a7b2c-16e2-44de-86ad-85ca42f474bf" />

<img width="934" height="629" alt="image" src="https://github.com/user-attachments/assets/015212e8-d265-4bbf-93b6-b48047de0dc9" />

# 5. Install Oracle Software

## Edit Oracle user bash profile and put below

## From Oracle user,

<img width="922" height="166" alt="image" src="https://github.com/user-attachments/assets/334adc06-ac39-4c77-9706-6df8ae11cc94" />

<img width="959" height="533" alt="image" src="https://github.com/user-attachments/assets/43609112-8c38-45e8-bc93-c623e466aadf" />

<img width="781" height="522" alt="image" src="https://github.com/user-attachments/assets/55c9e33b-1715-471d-a31b-5ef12616f974" />

## Execute the Bash_Profile

<img width="527" height="166" alt="image" src="https://github.com/user-attachments/assets/96a68023-35de-425d-baf3-60a6ce774f7a" />

# From Root user,

## Unzip the Oracle software

<img width="757" height="313" alt="image" src="https://github.com/user-attachments/assets/2158ce0e-820a-4311-9c8a-744cd6044b10" />

<img width="791" height="61" alt="image" src="https://github.com/user-attachments/assets/a1efcefd-7151-447c-a2b7-25e0e690c00b" />

<img width="634" height="36" alt="image" src="https://github.com/user-attachments/assets/8a3e466d-c706-4e53-8e3e-514034becb4a" />

# From Oracle user,

<img width="619" height="104" alt="image" src="https://github.com/user-attachments/assets/a976dd14-c61f-41e3-af88-8db9ef4309e9" />

<img width="805" height="629" alt="image" src="https://github.com/user-attachments/assets/4057c5f9-6ba0-431b-b618-559016931979" />

<img width="799" height="631" alt="image" src="https://github.com/user-attachments/assets/861e42d0-538f-4b4d-9b64-74597448073a" />

<img width="794" height="639" alt="image" src="https://github.com/user-attachments/assets/54aa4da7-8cb5-42d6-9bec-743046daab6e" />

<img width="799" height="641" alt="image" src="https://github.com/user-attachments/assets/95fc902a-cfdf-4907-902b-b9bb226b7852" />

<img width="804" height="631" alt="image" src="https://github.com/user-attachments/assets/badba33c-8c36-4581-8cf5-78c1cfdfee37" />

<img width="790" height="629" alt="image" src="https://github.com/user-attachments/assets/5c227647-a070-4917-9f6a-6603f37db0ed" />

<img width="805" height="636" alt="image" src="https://github.com/user-attachments/assets/9a02fe19-f1fd-435a-9b16-d092b7e19941" />

<img width="796" height="639" alt="image" src="https://github.com/user-attachments/assets/a01ccd5f-182e-430c-92a7-a571867b306a" />

<img width="607" height="369" alt="image" src="https://github.com/user-attachments/assets/8a6c85c0-4dcd-4d76-b209-ca26ff7ec8e0" />

<img width="1105" height="476" alt="image" src="https://github.com/user-attachments/assets/51261b86-88a8-47e7-a5b4-8cbbfbb2362d" />

<img width="805" height="639" alt="image" src="https://github.com/user-attachments/assets/70f45f12-5437-4a4d-bb60-9d6a05172aec" />

<img width="1099" height="59" alt="image" src="https://github.com/user-attachments/assets/d4aa7abc-a5f3-4b20-8c12-963afb27f419" />

<img width="805" height="633" alt="image" src="https://github.com/user-attachments/assets/c6c7f45d-ffcf-429b-a338-3e761e95b5e5" />

<img width="802" height="653" alt="image" src="https://github.com/user-attachments/assets/672b0a64-fc64-4440-a0a2-94700365c907" />

<img width="822" height="652" alt="image" src="https://github.com/user-attachments/assets/41aa08a7-90b8-4ae8-b282-44b2628b05d4" />

<img width="807" height="650" alt="image" src="https://github.com/user-attachments/assets/a7790159-dd23-4703-935f-2eb3ae7fe310" />

<img width="795" height="638" alt="image" src="https://github.com/user-attachments/assets/fd5806cb-66f8-4e84-9905-712772ff97e4" />

<img width="842" height="657" alt="image" src="https://github.com/user-attachments/assets/9da23f5e-05c9-4f2c-aacb-57174fb67c03" />

<img width="809" height="648" alt="image" src="https://github.com/user-attachments/assets/13814735-c5a7-4764-a5f0-c0ad3c26ec5d" />

<img width="787" height="617" alt="image" src="https://github.com/user-attachments/assets/2648e7fd-a0d5-4388-916b-1782be42ac21" />

<img width="813" height="651" alt="image" src="https://github.com/user-attachments/assets/3c8a70b1-a04e-4ba5-a39b-3691f5bc1e48" />

<img width="803" height="641" alt="image" src="https://github.com/user-attachments/assets/0edfddfe-7a09-428b-84a7-5f220ec45c58" />

<img width="813" height="655" alt="image" src="https://github.com/user-attachments/assets/911fd7ac-f2dd-419a-a741-244fdf54ef49" />

<img width="799" height="632" alt="image" src="https://github.com/user-attachments/assets/542c9638-2b2e-4ed3-894f-3d975fc824d3" />

<img width="796" height="635" alt="image" src="https://github.com/user-attachments/assets/d5070e4d-7fe7-4118-a28c-cfb26922e8b6" />

<img width="796" height="640" alt="image" src="https://github.com/user-attachments/assets/d7c9b5c2-6b8a-4c37-b62c-8b796cda8b92" />

<img width="796" height="634" alt="image" src="https://github.com/user-attachments/assets/f4878697-74e9-4a80-aedf-1a3f741d1258" />
















