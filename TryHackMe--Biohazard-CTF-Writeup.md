# TryHackMe- Biohazard CTF Writeup
สวัสดีครับวันนี้เราจะมาเล่น CTF ชื่อ Biohazard ใน Tryhackme กันนะครับ<br />
CTF Link: https://tryhackme.com/room/biohazard<br />
**Task 1 - Introduction:**<br />
![1](https://user-images.githubusercontent.com/78845680/225508723-c38b12f7-421c-4eb7-b2ae-9ae390038b47.PNG)<br />
Deploy the machine
***Nmap Scan:***<br />
***Nmap -sV -sC <TARGET_IP>***<br />
***-sV : Version detection***<br />
***-sV : Use Default Script***<br />
![6](https://user-images.githubusercontent.com/78845680/225509843-19919bef-446e-4c9d-8437-171efa422077.PNG)<br />
จากรูปจะเห็นว่ามี 3 port ที่เปิดอยู่<br />
***21/ftp- vsftpd 3.0.3***<br />
***22/ssh- OpenSSH 7.6p1***<br />
***80/http- Apache httpd 2.4.29***<br />

ลองมาดูที่ Port 80<br />
![7](https://user-images.githubusercontent.com/78845680/225510826-062c4be3-121f-48e5-a1ed-bb5ea8e9d427.PNG)<br />
![8](https://user-images.githubusercontent.com/78845680/225510947-2c86bbae-f780-4413-8e9f-34121275ce89.PNG)<br />
เจอหน้าแรกลอง inspect ดูเจอ comment /diningRoom/ ลองไปดูหน้า Manion ก่อนลองไปดู diningRoom<br />
![9](https://user-images.githubusercontent.com/78845680/225512472-70a0549c-c6ff-4efe-8be3-4464de8d9fe5.PNG)<br />
เข้ามาเจอหน้า Main hall ไม่มีอะไรตอนนี้เราได้คำตอบ task 1 ครบแล้ว<br />

***Deploy the machine and start the nightmare***<br />
***Ans:No ans***<br />
***How many open ports?***<br />
***Ans:3***<br />
***What is the team name in operation***<br />
***Ans:STARS alpha team***<br />

**Task 2 - The Mansion:**<br />
![2](https://user-images.githubusercontent.com/78845680/225516676-5bddf2b6-e97d-4bbe-aaf6-31fc4507f4c6.PNG)<br />


กลับมาลองไปดู diningRoom<br />
![10](https://user-images.githubusercontent.com/78845680/225513000-6b4f3021-6c23-4b65-ab3d-a121bb461283.PNG)<br />
ใน diningRoom มีข้อความให้หยิบ emblem ลอง inspect ก่อนหยิบเจอ comment ข้อความเข้ารหัส<br />
![11](https://user-images.githubusercontent.com/78845680/225513146-f61c6c26-659b-4191-bbd6-8d80ac636862.PNG)<br />
เจอห้องใหม่คือ teaRoom<br />
![12](https://user-images.githubusercontent.com/78845680/225514354-0312a34e-0d29-46e3-96f1-36b2623c4c24.PNG)<br />
ลองกดหยิบ emblem แล้วเจอ flag ข้อความใน refresh หน้าก่อนหน้านี้<br />

***What is the emblem flag***<br />
***Ans:emblem{fec832623ea498e20bf4fe1821d58727}***<br />

![13](https://user-images.githubusercontent.com/78845680/225517213-28c6f62e-aea4-4b35-aaab-e87606745192.PNG)<br />
กลับมาที่หน้าก่อนหน้านี้มี slot ให้ใส่ flag<br />
![14](https://user-images.githubusercontent.com/78845680/225517250-b21dd514-3ce5-4d76-8a8e-2c50485cdcf3.PNG)<br />
พอใส่แล้วไม่มีอะไรเหมือนจะใช้ไม่ได้ลองไปดูที่ teaRoom<br />
![15](https://user-images.githubusercontent.com/78845680/225525804-906db453-5d20-421b-82a4-0685381b403a.PNG)<br />
![16](https://user-images.githubusercontent.com/78845680/225526034-f8e79ca6-a092-4849-9acb-5d3fa40418f6.PNG)<br />
เจอ lockpick กับห้องใหม่ artRoom<br />

***What is the lock pick flag***<br />
***Ans:lock_pick{037b35e2ff90916a9abf99129c8e1837}***<br />

ลองมาห้อง artRoom<br />
![17](https://user-images.githubusercontent.com/78845680/225526621-bc432ee7-fde5-4558-ba51-78ed1328b722.PNG)<br />
![18](https://user-images.githubusercontent.com/78845680/225526682-93f85619-1be9-4401-be15-79c914964ef6.PNG)<br />
เจอ map ของ mansion นี้ลองไล่ดูทีละห้องเริ่มที่ barRoom<br />
![19](https://user-images.githubusercontent.com/78845680/225527165-55c312dc-9f6d-4834-bc5e-3884b834c365.PNG)<br />
มีให้ใส่ flag lockpick
![20](https://user-images.githubusercontent.com/78845680/225528264-d21a716e-ad4d-43c5-b532-adff3a61a4cd.PNG)<br />
เมื่อใส่ lockpick แล้วก็เข้ามาในอีกหน้าของ barRoom ซึ่งมี note กับ slot ให้ใส่ flag ของ music_flag<br />
![21](https://user-images.githubusercontent.com/78845680/225528899-0e7945c6-da73-455b-b798-bec8820e812b.PNG)<br />
ใน music note เจอข้อความเข้ารหัส
![25](https://user-images.githubusercontent.com/78845680/225530153-4c81ed57-88e3-404e-b5d2-8698079fce69.PNG)<br />
ลองไปถอดรหัสใน CyberChef<br />
***CyberChef link: https://gchq.github.io/CyberChef/***<br />
ได้ flag music sheet<br />

***What is the music sheet flag***<br />
***Ans:music_sheet{362d72deaf65f5bdc63daece6a1f676e}***<br />

เอากลับไปใส่ที่หน้า barRoom<br />
![26](https://user-images.githubusercontent.com/78845680/225530847-32b0a82d-837d-4198-bfa6-efdb6fc50daa.PNG)<br />
เจอหน้า secret barRoom มี flag gold_emblem<br />
![27](https://user-images.githubusercontent.com/78845680/225531101-8332815f-18b4-4542-850e-3b3f4c5fe1e5.PNG)<br />

***What is the gold emblem flag***<br />
***Ans:gold_emblem{58a8c41a9d08b8a4e38d02a4d7ff4843}***<br />

ย้อนกลับมามี slot ให้ใส่ emblem<br />
![31](https://user-images.githubusercontent.com/78845680/225532631-b34b928d-dc12-4b5c-a194-f16290665cf1.PNG)<br />
![32](https://user-images.githubusercontent.com/78845680/225532672-8d68189f-68f0-4df7-8e36-b465a05c60c7.PNG)<br />
เจอข้อความ 

เอากลับไปใส่ที่ diningRoom<br />
![28](https://user-images.githubusercontent.com/78845680/225531769-40b91a3d-9f21-4812-a97e-af78e662d394.PNG)<br />
ได้ข้อความ rebecca<br />
ไปต่อห้อง Dining Room 2F<br />
![22](https://user-images.githubusercontent.com/78845680/225533691-c83e9f4f-7086-4361-9505-e85dc83f73e5.PNG)<br />
เจอข้อความใน comment(ลืมแคปภาพมา) เอาไปถอดรหัส<br />
![29](https://user-images.githubusercontent.com/78845680/225533941-3137008d-43c7-4c99-acfc-c889da13c69c.PNG)<br />
พอถอดข้อความมาเจอหน้าใหม่ใน diningRoom<br />
![30](https://user-images.githubusercontent.com/78845680/225534231-72144b8c-0b1b-429d-a6a1-2add796f8ecc.PNG)<br />
เมื่อเข้ามาแล้วได้ flag ใหม่<br />

***What is the blue gem flag***<br />
***Ans:blue_jewel{e1d457e96cac640f863ec7bc475d48aa}***<br />

กลับมาที่ diningRoom ที่ emblem อันแรกใช้ไม่ได้ลองใส่ gold_emblem<br />
![28](https://user-images.githubusercontent.com/78845680/225534725-a6288586-67d0-4040-a67a-a955a28fc660.PNG)<br />
เจอข้อความเข้ารหัสลองเอาไปใส่ใน cipher identifier พบว่าเป็น Vigenere Cipher
![33](https://user-images.githubusercontent.com/78845680/225535357-8bb09e99-3504-4a56-bb12-c1197f26e41b.PNG)<br />
ใช้ข้อความ rebecca ที่เจอตอนแรกเป็น key พบว่ามีหน้าใหม่ใน diningRoom<br />
![34](https://user-images.githubusercontent.com/78845680/225535651-b24ad06c-43ad-45db-8823-e4d5547f5b6f.PNG)<br />
เจอ flag shield key<br />

***What is the shield key flag***<br />
***Ans:shield_key{48a7a9227cd7eb89f0a062590798cbac}***<br />

ลองไปหน้า Gallerty<br />
![23](https://user-images.githubusercontent.com/78845680/225536427-425447fa-d251-4500-aba0-143ff07b5f45.PNG)<br />
เจอ note <br />
![24](https://user-images.githubusercontent.com/78845680/225536621-3c282935-8cde-4c35-8407-904ec93f9cfc.PNG)<br />
ข้างใน note บอกว่าคือ crest2 เข้ารหัส 2 ครั้งและต้องใช้รวมกับอีก 3 crest<br />
ไปต่อที่หน้า tigerstatusRoom<br />
![35](https://user-images.githubusercontent.com/78845680/225537142-1033c5da-dab0-4638-b6dc-311e80c78ca6.PNG)<br />
มีให้ใส่ flag gem<br />
![36](https://user-images.githubusercontent.com/78845680/225537244-c97162e7-6144-4af5-bc95-41bd6b85df90.PNG)<br />
ใส่แล้วเจอ crest1<br />
ไปต่อที่ armorRoom<br />
![37](https://user-images.githubusercontent.com/78845680/225537479-3add4863-dc29-4497-bc2c-8047bd91ec5a.PNG)<br />
มีให้ใส่ helmet shield flag<br />
![38](https://user-images.githubusercontent.com/78845680/225537675-6de32bfd-2e5c-45ff-81df-235ba3729e19.PNG)<br />
![39](https://user-images.githubusercontent.com/78845680/225537699-da127c56-9567-4a9a-99c1-375e74929087.PNG)<br />
เจอ crest อีกอันไปห้อง attic ต่อ<br />
![40](https://user-images.githubusercontent.com/78845680/225537979-90806e79-9543-4bff-9a90-f0b5a8206d54.PNG)<br />
มีให้ใส่ shield flag<br />
![40](https://user-images.githubusercontent.com/78845680/225538449-c334fd56-a6b7-4b86-b305-dcafb098c936.PNG)<br />
![41](https://user-images.githubusercontent.com/78845680/225538505-62913fc8-a7b0-4aae-a6ec-03aabfdc45ed.PNG)<br />
![42](https://user-images.githubusercontent.com/78845680/225538560-a1938409-943d-4a44-9498-f82ca0961826.PNG)<br />
เมื่อเข้ามาแล้วเจอ note เป็น crest ตอนนี้เราได้ crest ครบแล้วไปถอดรหัสกัน<br />

***Crest 3***<br />
![43](https://user-images.githubusercontent.com/78845680/225539127-f4fa4909-2838-4ebc-8bdc-dd4ad6ba8561.PNG)<br />
![44](https://user-images.githubusercontent.com/78845680/225539147-0277f448-b2ea-4a82-b8bf-443c4c993733.PNG)<br />
![45](https://user-images.githubusercontent.com/78845680/225539176-79336ecb-82cc-4ef2-88b8-45e43dd99edd.PNG)<br />
***Crest 4***<br />
![46](https://user-images.githubusercontent.com/78845680/225539402-50bb6f89-613c-4496-941f-77a3b2a249e0.PNG)<br />
![47](https://user-images.githubusercontent.com/78845680/225539412-baf73b2f-afc4-4312-a6f7-b0ff794cfbee.PNG)<br />
***Crest 1***<br />
![48](https://user-images.githubusercontent.com/78845680/225539515-cc90b639-8f53-41cb-99f1-5d8909821943.PNG)<br />
![49](https://user-images.githubusercontent.com/78845680/225539526-3ff6bf47-bffe-4f30-9074-e93b8b80a363.PNG)<br />
***Crest 2***<br />
![50](https://user-images.githubusercontent.com/78845680/225539640-8276fbbf-f6c7-4cb6-933a-94013368f584.PNG)<br />
![51](https://user-images.githubusercontent.com/78845680/225539664-f9eaeffd-11e0-4533-90ff-908861641406.PNG)<br />
นำมารวมกันและไป hash decrypt<br />
![52](https://user-images.githubusercontent.com/78845680/225539957-a6a7f760-62a1-474e-b5ed-f53473437392.PNG)<br />

***What is the FTP username***<br />
***Ans:hunter***<br />
***What is the FTP password***<br />
***Ans:you_cant_hide_forever***<br />

**Task 3 - The guard house:**<br />
![3](https://user-images.githubusercontent.com/78845680/225540383-bd5f2056-6950-483b-8574-354d49668e3b.PNG)<br />

ลอง ftp เข้าไปดู<br />
![54](https://user-images.githubusercontent.com/78845680/225540656-6cfd5a02-36f9-4d81-b966-1aada95c95f6.PNG)<br />
![53](https://user-images.githubusercontent.com/78845680/225540912-ca24c3ee-fe5e-4141-bb56-71e5b4205e32.PNG)<br />
ในนี้มี 5 ไฟล์และใน important.txt เหมือนมี path อีกหน้า<br />
![55](https://user-images.githubusercontent.com/78845680/225541360-7a1e8c51-5468-4d5b-8c79-dfb18432e4e5.PNG)<br />
ในไฟล์ภาพมีไฟล์ txt ซ่อนอยู่ซึ่งเหมือนจะต้องใช้ข้อความจากอีก 2 รูปที่เหลือใช้ steghide tools ในการ extect<br />
![56](https://user-images.githubusercontent.com/78845680/225541806-59934743-0236-449e-a63d-f90b2ddac4c6.PNG)<br />
ใช้คำสั่ง strings บรรทัด 2 เหมือนเป็นข้อความ
![58](https://user-images.githubusercontent.com/78845680/225542234-7f0ccde0-1c49-4874-a10e-6ab7a70001a1.PNG)<br />
ใช้ binwalk tools ในการหาข้อความ<br />
![59](https://user-images.githubusercontent.com/78845680/225542763-afd99bc0-cbcd-4d36-b791-94ac7be5609e.PNG)<br />
นำมารวมกันและถอดรหัส<br />
![61](https://user-images.githubusercontent.com/78845680/225543011-51031523-fa94-45eb-a99e-feb66f7eb65e.PNG)<br />
ต่อมาไฟล์ gpg ใช้ข้อความที่พึ่งถอดรหัสได้มาเป็นรหัสไฟล์นี้และเราได้ helmet flag<br />

***Where is the hidden directory mentioned by Barry***<br />
***Ans:/hidden_closet/***<br />
***Password for the encrypted file***<br />
***Ans:plant42_can_be_destroy_with_vjolt***<br />
***What is the helmet key flag***<br />
***Ans:helmet_key{458493193501d2b94bbab2e727f8db4b}***<br />

**Task 4 - The Revisit:**<br />
![4](https://user-images.githubusercontent.com/78845680/225544833-42be0264-f290-4050-a751-2ae9e663d98a.PNG)<br />

ไปดูใน path ที่ได้มาใหม่<br />
![60](https://user-images.githubusercontent.com/78845680/225543361-a55db5a5-9aab-42de-a03c-d47d1db01bd8.PNG)<br />
![62](https://user-images.githubusercontent.com/78845680/225543389-9e466b7a-7062-46eb-9a7d-cf4c1898cc63.PNG)<br />
![63](https://user-images.githubusercontent.com/78845680/225545526-26d9768d-1f08-4172-b0dc-a6a3bbc8082e.PNG)<br />
![64](https://user-images.githubusercontent.com/78845680/225545536-fa7f6d11-24d0-42d4-9240-159948884e98.PNG)<br />
เมื่อเข้ามาแล้วมีให้ใส่ flag จากนั้นมี MO disk 1 ที่มีข้อความเข้ารหัสและ ssh password<br />
เหลือห้องที่เรายังไม่ได้เข้าไปดูอีกห้องคือ studyRoom<br />
![65](https://user-images.githubusercontent.com/78845680/225546218-19175546-b39e-42a6-88f0-1d856eab8833.PNG)<br />
![66](https://user-images.githubusercontent.com/78845680/225546264-e1199607-b489-4089-b309-b31e3e05c6f5.PNG)<br />
เมื่อเข้ามาใส่ flag เราจะได้โหลดไฟล์ 1 ไฟล์
![67](https://user-images.githubusercontent.com/78845680/225546426-3d91ce50-2060-422f-aa75-629d5487ea3b.PNG)<br />
แตกไฟล์<br />
***tar -xvf filename***<br />
ข้างในมีไฟล์ .txt ที่มี ssh user<br />

***What is the SSH login username***<br />
***Ans:umbrella_guest***<br />
***What is the SSH login password***<br />
***Ans:T_virus_rules***<br />
***Who the STARS bravo team leader***<br />
***Ans:Enrico***<br />

**Task 5 - Underground laboratory:**<br />
![5](https://user-images.githubusercontent.com/78845680/225547358-25f4dd59-cd37-458d-bdcd-e15f030554d6.PNG)<br />

![68](https://user-images.githubusercontent.com/78845680/225547736-7b977a2e-492f-47b7-a0b7-95117fd12b76.PNG)
เมื่อ ssh เข้ามา ls ดูพบ dir .jailcell ลองเข้าไปดูพบไฟล์ .txt และมีข้อความเขียนว่า MO disk 2 albert<br />
![70](https://user-images.githubusercontent.com/78845680/225547961-9e4c422a-f3d8-4c60-a6d1-ef4d3fa74b6a.PNG)<br />
เอาข้อความใน MO disk1 ไปหาดูว่าคือการเข้ารหัสแบบไหนผลคืออันดับแรก Beaufort Cipher(ลองแล้วไม่ใช่) อันที่สอง Vigenere Cipher
![71](https://user-images.githubusercontent.com/78845680/225548939-3cc100db-d627-473d-8d59-46be37700eb3.PNG)<br />
ได้ user กับ pass ของอีก user ลองเข้า<br />
![72](https://user-images.githubusercontent.com/78845680/225549113-7fbd89a8-67fc-4d30-987a-8ece4f0d0351.PNG)<br />
![73](https://user-images.githubusercontent.com/78845680/225549189-39badda9-ce26-44a1-b735-1eb03a539469.PNG)<br />
เมื่อเข้ามาเจอ note ลอง sudo -l เพื่อดูว่า user นี้ทำอะไรได้บ้าง<br />
![74](https://user-images.githubusercontent.com/78845680/225549420-c9a1a64b-1671-47cc-8d24-66cf0d0cc02b.PNG)<br />
ผลคือสามารถ sudo su เอาสิทธิ์ได้เลย<br />
![75](https://user-images.githubusercontent.com/78845680/225549544-f84a9aa0-e719-47bc-b5f9-b536bdd7f38a.PNG)<br />

***Where you found Chris***<br />
***Ans:.jailcell***<br />
***Who is the traitor***<br />
***Ans:Weasker***<br />
***The login password for the traitor***<br />
***Ans:stars_members_are_my_guinea_pig***<br />
***The name of the ultimate form***<br />
***Ans:Tyrant***<br />
***The root flag***<br />
***Ans:XXXXXXXXXXXXXX***<br />





















