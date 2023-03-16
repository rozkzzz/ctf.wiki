# TryHackMe- Wonderland CTF Writeup
สวัสดีครับวันนี้เราจะมาเล่น CTF ชื่อ Wonderland ใน Tryhackme กันนะครับ<br />
CTF Link: https://tryhackme.com/room/wonderland<br />
**Task 1 - Capture the flags:**<br />
![1](https://user-images.githubusercontent.com/78845680/223887310-a3d62c69-5e2e-47f1-8f4d-9715fb65029c.PNG)<br />
Deploy the machine<br />
***Nmap Scan:***<br />
***Nmap -sV -sC -Pn <TARGET_IP>***<br />
***-sV : Version detection***<br />
***-sC : Use Default Script***<br />
***-Pn : Skip ping test***<br />
![2](https://user-images.githubusercontent.com/78845680/223888605-dea6fb17-8522-4a35-ae20-255ab04647be.PNG)<br />
จากรูปจะเห็นว่ามี 2 port ที่เปิดอยู่<br />
***22/ssh- OpenSSH 7.6p1***<br />
***80/http- Golang net/http server***<br />

จากนั้นผมก็เข้าไปดูที่ port 80<br />
![3](https://user-images.githubusercontent.com/78845680/223889161-45c6f1f2-4ece-49e9-88e2-b6e3cd419896.PNG)<br />
บนเว็บมีข้อความว่า Follow the white rabbit. ลอง inspect ดูไม่มี comment อะไรไว้ผมเลยลอง scan directory<br />
***Directory Scan:***<br />
***gobuster dir --wordlist=<WORDLIST> -u <TARGET_URL> -t 250 --no-error***<br />
***--wordlist : Wordlist***<br />
***-u : target url***<br />
***-t : thread***<br />
***--no-error : ไม่แสดง error***<br />
![7](https://user-images.githubusercontent.com/78845680/223890848-3adfccb1-44df-4ce3-bb41-b06b37cd11e8.PNG)<br />
จากการ scan มี dir ที่น่าสนใจอยู่ 3 อันคือ img, r, poem<br />
1.img ไม่มีอะไรน่าสนใจ<br />
2.poem เป็นบทกวีเกี่ยวกับ jabberwocky<br />
![6](https://user-images.githubusercontent.com/78845680/223891542-873913ca-4ced-4ecd-96ac-473f9052d69b.PNG)<br />
3.r มีข้อความว่า Keep Going<br />
![5](https://user-images.githubusercontent.com/78845680/223892116-49106e33-b07f-4e63-a742-e3d63734b6c7.PNG)<br />
จากข้อความ Keep Going ผมเลยลอง scan dir ดูอีกครั้ง<br />
![7](https://user-images.githubusercontent.com/78845680/223892271-536a0e32-08f2-4a13-b8a0-3dd9552ee788.PNG)<br />
เจอ dir a น่าสนใจลองเข้าไปดู<br />
![8](https://user-images.githubusercontent.com/78845680/223892395-e4b0529b-31ea-48ab-a8f4-8ee2caf0e5a3.PNG)<br />
เจอ Keep Going ลอง scan ต่อ<br />
![9](https://user-images.githubusercontent.com/78845680/223892784-2a189a80-1986-49e4-8cc8-e67e64a292fb.PNG)<br />
เจอ dir b น่าสนใจลองเข้าไปดู<br />
![10](https://user-images.githubusercontent.com/78845680/223892866-cdba2127-62b4-40a6-9c5e-3e7d0757e1f5.PNG)<br />
เจอ Keep Going ถ้าเราลองดูที่ url ด้านบนจะพบว่าเป็นคำว่า rab ซึ่งผมเดาว่าต้องเป็น rabbit แน่ๆเพราะในตอนแรกมีข้อความเขียนว่า follow the white rabbit ผมเลยลองเดา dir ถัดไปคือ b<br />
![11](https://user-images.githubusercontent.com/78845680/223893541-80fe742a-0104-485a-90bd-bacb2fa94fd1.PNG)<br />
เจอ Keep Going อีกตัวถัดไปคือ i<br />
![12](https://user-images.githubusercontent.com/78845680/223893637-1725936f-69d5-45e8-a502-dc7786711fde.PNG)<br />
ไปต่อตัวถัดไปคือ t<br />
![13](https://user-images.githubusercontent.com/78845680/223893727-a45be710-3726-44d7-9d85-31a4f5f24e1c.PNG)<br />
หน้านี้น่าจะเป็นหน้าสุดท้ายมีข้อความว่า open the door and enter wonderland ผมเลยลอง inspect ดูพบว่ามีข้อความที่ไม่แสดงอยู่ซึ่งถ้าเราจำได้ตอน scan port จะพบว่ามีอีก port นึงคือ ssh ทำให้ผมคิดว่านี่น่าจะเป็น user และ password ssh<br />
![14](https://user-images.githubusercontent.com/78845680/223894579-10eb2fb0-c675-4d66-ba4a-0c7a1ac03ea0.PNG)<br />
![15](https://user-images.githubusercontent.com/78845680/223897352-31a9b516-6b02-4a68-8320-f4844689df10.PNG)<br />
![16](https://user-images.githubusercontent.com/78845680/223897571-05cdf891-3564-426e-84b0-29d50fb379f5.PNG)<br />
เมื่อเข้ามาผมลอง sudo -l ดูพบว่าเราสามารถรันไฟล์ python ด้วยสิทธิ์ของ user rabbit<br />
![17](https://user-images.githubusercontent.com/78845680/223897847-56d382dd-70b9-4ee7-a598-28c84d2929bb.PNG)<br />
ผมลองรันพบว่าทุกครั้งที่รันจะมีข้อความออกมา 10 บรรทัดเมื่อ nano เข้าไปดูจะพบว่ามีการ import random library มาจากนั้นสุ่มพิมพ์ออกมา 10 บรรทัด<br />
![21](https://user-images.githubusercontent.com/78845680/223898216-091fa23e-2a84-4ec3-9f26-97b0207050f6.PNG)<br />
ผมเปิดดู hint user flag บอกว่าที่นี่ทุกอย่ากลับด้าน<br />
![22](https://user-images.githubusercontent.com/78845680/223898645-cf556ee9-77be-4a53-9c40-5211b1313007.PNG)<br />
ผมจึงลองอ่าน user flag ใน /root ดูก็พบ user flag ในข้อแรก<br />
![23](https://user-images.githubusercontent.com/78845680/223898919-12c87615-303e-424f-9e8d-cb048434723f.PNG)<br />
กลับมาที่ไฟล์ python เราเนื่องจากไฟล์มีการใช้ random ผมจึงคิดว่าจะสร้าง random.py มาหลอกว่าเป็น library random ที่ข้างในมีโค้ดเปิด shell ไว้เมื่อไฟล์ python เรียกใช้ random จะทำให้เราสามารถใช้ shell ใน user rabbit ได้<br />
![24](https://user-images.githubusercontent.com/78845680/223899769-7959f032-c690-4c52-bc38-84eedd1bebd8.PNG)<br />
![25](https://user-images.githubusercontent.com/78845680/223899814-5a8f90bc-84aa-4329-8a11-14f7d26a7641.PNG)<br />
![26](https://user-images.githubusercontent.com/78845680/223899849-39e293f4-7ac0-4e0e-b84d-a35c235f7a47.PNG)<br />
เมื่อเราเข้า user rabbit มาแล้วใน home dir ของ rabbit มีไฟล์ elf ชื่อว่า teaParty เป็นของ user hatter ผมจึงตัดสินใจส่งไฟล์ teaParty กลับมาที่เครื่องผมเพื่อที่จะได้ decompile ดูว่า teaParty ทำงานยังไงโดยใช้ ghidra<br />
![27](https://user-images.githubusercontent.com/78845680/223900738-c8132455-fde5-4915-bc06-322dfb34ea5a.PNG)<br />
![28](https://user-images.githubusercontent.com/78845680/223900761-64880bf0-74f3-4066-8f7a-1309eb3d5ee6.PNG)<br />
![29](https://user-images.githubusercontent.com/78845680/223900782-67ac3c77-00e4-4ec7-9567-535fc3f1985a.PNG)<br />
จากการ decompile จะพบว่ามีการเรียกใช้ print date เมื่อกลับไปที่ target machine ผมสร้าง date ที่มีโค้ดเปิด shell เอาไว้และได้เพิ่ม tmp ลงในตัวแปร PATH ซึงเมื่อโปรแกรมมีการเรียกใช้คำสั่ง DATE โปรแกรมจะมาค้นหาคำสั่งจากตัวแปร PATH<br />
![30](https://user-images.githubusercontent.com/78845680/223902386-9b33b83a-1c15-447d-946d-fe6afc40087a.PNG)<br />
![31](https://user-images.githubusercontent.com/78845680/223902428-423cdc06-d6b3-4d89-9191-59c6dd44d079.PNG)<br />
![32](https://user-images.githubusercontent.com/78845680/223902576-2e6b4bec-cedb-4f54-a33d-7d52862b1b59.PNG)<br />
และเมื่อรัน teaParty ทำให้เราสามารถยึด user hatter ได้แล้วโดยใน home ของ hatter มีไฟล์ password.txt ผมจึงลอง ssh user hatter โดยใช้ password ที่ได้<br />
![33](https://user-images.githubusercontent.com/78845680/223902987-872df04b-5594-4bf2-8253-8f67dd4af260.PNG)<br />
![34](https://user-images.githubusercontent.com/78845680/223903026-43ef5f2a-1ef3-4fb9-800d-3ecf0fdd483d.PNG)<br />
โดยต่อไปผมจะ privilege escalation เพื่อเอาสิทธิ์ root ในการอ่าน root.txt<br />
ผมจะใช้ linpeas ในการดูว่ามีอะไรใช้ทำ privilege escalation ได้บ้าง<br />
***linpeas link:*** https://github.com/carlospolop/PEASS-ng/<br />
ผมได้ใช้ python เปิด local server เพื่อที่จะได้ให้ target machine download ไปใช้ได้<br />
![36](https://user-images.githubusercontent.com/78845680/223903440-20746117-0788-41e8-acf1-c06c72a8780c.PNG)<br />
![35](https://user-images.githubusercontent.com/78845680/223903506-09dd1264-ecd0-4718-8de3-5b11d3af8ca5.PNG)<br />
![37](https://user-images.githubusercontent.com/78845680/223903879-3419cdec-92f7-4eb6-9e37-399aba65d852.PNG)<br />
จากการใช้ linpeas พบว่าสามารถใช้ capability ของ perl ได้โดย cap_setuid+ep ใช้เพื่อจัดการ process uid และสามารถใช้เป็น backdoor เก็บสิทธิระดับสูง<br />
เราสามารถหาวิธีใช้ได้จาก GTFOBins<br />
***GTFOBins Link:*** https://gtfobins.github.io/<br />
![38](https://user-images.githubusercontent.com/78845680/223904776-873043fa-793f-48fd-a416-41e61841f11a.PNG)<br />
![39](https://user-images.githubusercontent.com/78845680/223904834-21bf392e-7b27-4bbe-9adc-54c953b1a8ec.PNG)

























