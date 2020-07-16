1. Membuat file view dengan nama add_new_user.php di App/Views yang berisi form HTML dengan action diarahkan ke controller User dan fungsi save.
![1](https://user-images.githubusercontent.com/62323154/87622016-6427e700-c74c-11ea-9918-6661df645419.PNG)

2. Menambahkan fungsi add_new dan save pada controller User.php di app/controller.
![2](https://user-images.githubusercontent.com/62323154/87622201-c84aab00-c74c-11ea-8368-c61c21bdd4a6.PNG)

3. Tambahkan fungsi saveUser pada UserModel.php di app/Models.

![3](https://user-images.githubusercontent.com/62323154/87622319-12cc2780-c74d-11ea-9d24-e2b4fb393874.PNG)

4. Kemudian untuk mengupdate dan menghapus data, tambahkan link untuk memanggil form edit dan delete ke masing - masing data pada user_view.php di app/views.
![4](https://user-images.githubusercontent.com/62323154/87622649-c46b5880-c74d-11ea-9707-691c078dc55e.PNG)

5. Kemudian tambahkan fungsi edit, update dan delete pada controller User.
![5](https://user-images.githubusercontent.com/62323154/87622840-2e83fd80-c74e-11ea-9ff4-5d84ccf5edb1.PNG)

6. Membuat file view edit_user_view.php di app/views
![6](https://user-images.githubusercontent.com/62323154/87622980-891d5980-c74e-11ea-88de-1becac887505.PNG)

7. Kemudian tambahkan fungsi saveUser dan deleteUser pada UserModel.php di app/models.
![7](https://user-images.githubusercontent.com/62323154/87623097-d39ed600-c74e-11ea-84af-0653e4d3fa03.PNG)
