### ขั้นตอนการติดตั้ง Jenkins  
1.โหลดตัวติดตั้งมาแล้วติดตั้งให้กด Next  
[[https://github.com/muthitade/Assignment-1/blob/main/image_jenkins/jenkins1.jpg|width=500px]]  
  
2.กด Next  
[[https://github.com/muthitade/Assignment-1/blob/main/image_jenkins/jenkins2.jpg|width=500px]]
  
3.เลือก Run service as LocalSystem แล้ว กด Next  
[[https://github.com/muthitade/Assignment-1/blob/main/image_jenkins/jenkins3.jpg|width=500px]]  
  
4.กด Test Port  
[[https://github.com/muthitade/Assignment-1/blob/main/image_jenkins/jenkins4.jpg|width=500px]]  
  
5.เมื่อขึ้นเครื่องหมายถูกให้กด Next  
[[https://github.com/muthitade/Assignment-1/blob/main/image_jenkins/jenkins5.jpg|width=500px]]  
  
6.เลือก java Version 11 แล้วกด Next  
[[https://github.com/muthitade/Assignment-1/blob/main/image_jenkins/jenkins6.jpg|width=500px]]  
  
7.กด Next  
[[https://github.com/muthitade/Assignment-1/blob/main/image_jenkins/jenkins7.jpg|width=500px]]  
  
8.กด Install  
[[https://github.com/muthitade/Assignment-1/blob/main/image_jenkins/jenkins8.jpg|width=500px]]  
  
9.รอ jenkins ติดตั้ง  
[[https://github.com/muthitade/Assignment-1/blob/main/image_jenkins/jenkins9.jpg|width=500px]]  
  
10.กด finish  
[[https://github.com/muthitade/Assignment-1/blob/main/image_jenkins/jenkins10.jpg|width=500px]]  
  
11.เข้าไปเอา password ในที่อยู่ตามลิงค์สีแดง  
[[https://github.com/muthitade/Assignment-1/blob/main/image_jenkins/jenkins11.jpg|width=500px]]  
  
12.เลือกติดตั้ง Install suggested plugin  
[[https://github.com/muthitade/Assignment-1/blob/main/image_jenkins/jenkins12.jpg|width=500px]]  
  
13.รอติดตั้ง plugin จากนั้นใส่ข้อมูลส่วนตัวตามขั้นตอน  
[[https://github.com/muthitade/Assignment-1/blob/main/image_jenkins/jenkins13.jpg|width=500px]]  
  
14.กด save and finish  
[[https://github.com/muthitade/Assignment-1/blob/main/image_jenkins/jenkins14.jpg|width=500px]]  
  
15.กด start  
[[https://github.com/muthitade/Assignment-1/blob/main/image_jenkins/jenkins15.jpg|width=500px]]  
  
16.เข้ามาที่หน้าเว็บ jenkins  
[[https://github.com/muthitade/Assignment-1/blob/main/image_jenkins/jenkins16.JPG|width=500px]]  
  
### ขั้นตอนการ Pull code จาก GitHub ด้วย jenkins    
1.เข้าไป download plugin "Github pull request builder"  
[[https://github.com/muthitade/Assignment-1/blob/main/image_jenkins/jenkins17.JPG|width=500px]]  
  
2.เมื่อ download plugin เสร็จแล้ว ให้เข้าไปตั้งค่า Job ใน Jenkins โดยใน General ให้เลือก Github project และใส่ link repository ของตนเอง  
[[https://github.com/muthitade/Assignment-1/blob/main/image_jenkins/jenkins18.JPG|width=500px]]  
  
3.ตรง source code manager ให้กรอกข้อมูลและเพิ่ม credencial  
[[https://github.com/muthitade/Assignment-1/blob/main/image_jenkins/jenkins20.JPG|width=500px]]  
  
4.ใส่ username และ password ลงไปในช่อง  
[[https://github.com/muthitade/Assignment-1/blob/main/image_jenkins/jenkins19.JPG|width=500px]]  
  
5.ตรง build trigger ให้เลือก Github pull request builder  
[[https://github.com/muthitade/Assignment-1/blob/main/image_jenkins/jenkins21.JPG|width=500px]]  
จากนั้นจะสามารถ pull code จาก Github ได้โดยการ build  
  
### ขั้นตอนการ Compile code ที่เขียนด้วยภาษาต่างๆ เช่น ภาษา Python  
1.เข้าไป download plugin "python"   
[[https://github.com/muthitade/Assignment-1/blob/main/image_jenkins/jenkins22.JPG|width=500px]]  
  
2.เมื่อ download แล้วไปที่ Buildแล้วเลื่อก python  
[[https://github.com/muthitade/Assignment-1/blob/main/image_jenkins/jenkins23.JPG|width=500px]]  
  
### วิธีทำให้ Jenkins สามารถทำงานร่วมกับ Robotframework เพื่อทำการทดสอบระดับ UAT บน Web application
1.เข้าไป download plugin "Robotframework "   
  
2.เมื่อ download แล้วไปที่ Buildแล้วเลื่อก window bacth command  
[[https://github.com/muthitade/Assignment-1/blob/main/image_jenkins/jenkins23.JPG|width=500px]]  
  