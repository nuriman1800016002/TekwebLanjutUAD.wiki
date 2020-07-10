Membuat Login Form dengan CodeIgniter 4
1. Configurasi database di “app/Config/Database.php” sesuaikan host, nama
database, user nama, password, dst.
![1](https://user-images.githubusercontent.com/62323154/87147827-85fe1580-c2d7-11ea-87c1-d79d68280d4d.PNG)

2. Membuat file controller dengan nama User.php di folder ‘app/Controllers’

![2](https://user-images.githubusercontent.com/62323154/87148145-0fade300-c2d8-11ea-9518-c26ce091e198.PNG)

Controller akan menampilkan suatu view di folder tempalates.

3. Buat folder dengan nama tempaltes di folder 'app/Views', kemudian didalam folder templates buat file dengan nama content.php, header.php, footer.php, wrapper.php.
wrapper.php berfungsi untuk memanggil content.php, header.php, footer.php

![wrapper](https://user-images.githubusercontent.com/62323154/87148961-91524080-c2d9-11ea-9e64-ffaa235bdc58.PNG)

4. Buat file view dengan nama login.php di folder ‘app/Views’

![login](https://user-images.githubusercontent.com/62323154/87149111-d5dddc00-c2d9-11ea-89a1-14ad0b345873.PNG)
