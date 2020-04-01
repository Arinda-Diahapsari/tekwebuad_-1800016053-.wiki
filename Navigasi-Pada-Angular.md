1. Buatlah halaman baru di project angular kalian kemarin masing masing (dengan perintah ng generate )
2. Buatlah navigasi ke halaman baru tersebut dan juga navigasi untuk kembali
3. Push hasil pekerjaan diatas ke github masing masing

Langkah-langkah
1. Buatlah component baru dengan perintah ng generate component pages/home, Seperti contoh dibawah ini.
![image](https://user-images.githubusercontent.com/62322498/78166866-aec07480-7477-11ea-86bf-2274a90e6f8c.png)

2. Maka akan tampil pages baru dengan nama yang sudah kalian buat sebelumnya.
![image](https://user-images.githubusercontent.com/62322498/78167126-21315480-7478-11ea-8fb0-2b242d6abcfc.png)

3. Lalu kalian buka app.module.ts untuk melihat import dan deklrasi yang sudah dibuat kemudian copy import tersebut ke app-routing.module.ts.
![image](https://user-images.githubusercontent.com/62322498/78167506-ca784a80-7478-11ea-972b-eb004719d278.png)

4. Kemudian pada app routing.module.ts paste yang sudah di copy sebelumnya, setelah itu buatlah path dengan nama component Home,Student, dan Teacher. seperti contoh dibawah ini.
![image](https://user-images.githubusercontent.com/62322498/78167842-59856280-7479-11ea-923f-c32d6739e9ba.png)

5. Pada app.component.html buatlah link.
![image](https://user-images.githubusercontent.com/62322498/78168324-ef20f200-7479-11ea-855a-d436b232c999.png)

6. Pada isi link kalian bisa buat isi sesuai dengan keinginan kalian.
7. Selanjutnya buka command prompt(windows+R lalu ketik cmd) kemudian cari letak file yang kalian simpan, masukkan perintah ng serve setelah itu copy localhostnya dan paste pada newbrowser.
![image](https://user-images.githubusercontent.com/62322498/78168574-635b9580-747a-11ea-9226-ee55e9f3dffe.png)

8. Lakukan push dengan perintah git commit -m "update" setelah itu perintah git push origin master seprti dibawah ini.
![image](https://user-images.githubusercontent.com/62322498/78168954-e846af00-747a-11ea-9b33-934f45434c3a.png)
![image](https://user-images.githubusercontent.com/62322498/78169701-0365ee80-747c-11ea-8a12-8f432118cf5a.png)
