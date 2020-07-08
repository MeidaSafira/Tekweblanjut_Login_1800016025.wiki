<br><br>
<b>NAMA   : MEIDA SAFIRA</b><br><br>
<b>NIM    : 1800016025</b><br><br>
<b>MATKUL : TEKWEB LANJUT A</b><br><br>

===============================================================================================================<br><br>

<h1>LANGKAH-LANGKAH MEMBUAT LOGIN DENGAN CODEIGNITER 4</h1>
Form login (username/email, password, dengan dengan framework CodeIgniter. Menggunakan tabel user dalam modul, dengan menambahkan field password. Jika username password ada di tabel user maka akan diredirect ke halaman Home, jika salah tetap di halaman login dan akan muncul peringatan (warning)<br><br><br>

Pertama kita <b>download XAMPP versi 7 keatas</b><br><br>
![1](https://user-images.githubusercontent.com/62318532/86901881-64febe80-c137-11ea-9733-0f0dcce564ba.jpg)<br><br>

Selanjutnya kita ekstrak file xampp yang telah kita download tadi, lalu selanjutnya kita install<br><br>
![2](https://user-images.githubusercontent.com/62318532/86888713-d6814180-c124-11ea-9093-9fab748da442.png)<br><br>

Download souce Code Igniter 4 di :<b>https://github.com/CodeIgniter4/framework/releases/latest</b>
![5](https://user-images.githubusercontent.com/62318532/86889144-7d65dd80-c125-11ea-9ec7-337a86e5501e.png)<br><br>

Lalu kita ekstrak filenya <br><br>
![6](https://user-images.githubusercontent.com/62318532/86889290-b8681100-c125-11ea-9d50-7f3d6637b016.png)<br><br>

Pindah ke file <b>XAMPP/htdocs</b> file CodeIgniter tersebut ganti nama menjadi ci<br><br>
![7](https://user-images.githubusercontent.com/62318532/86889405-e0f00b00-c125-11ea-9332-7a49c57cec1f.png)<br><br>

Berikut adalah Struktur file CodeIgniternya<br><br>
![8](https://user-images.githubusercontent.com/62318532/86889464-f9f8bc00-c125-11ea-87b6-87f21b31673d.png)<br><br>

Untuk menjalankannya ketikkan <b>php spark serve</b> seperti tampilan dibawah ini<br><br>
![9](https://user-images.githubusercontent.com/62318532/86889557-2280b600-c126-11ea-902b-226622f7f58d.png)<br><br>

Untuk mengetes hasil instalasi gunakan browser dan buka alamat: <b>http://localhost:8080</b><br><br>
![10](https://user-images.githubusercontent.com/62318532/86889597-33c9c280-c126-11ea-9064-2e9b453a7520.png)
<br><br>

Selanjutnya kita buat data untuk usernya di phpMyAdmin seperti tampilan dibawah ini:<br><br>
![11](https://user-images.githubusercontent.com/62318532/86890424-7fc93700-c127-11ea-8910-0178bbe1b098.png)<br><br>

Pertama kita setting di <b>database.php</b> isikan hostname dg <b>'localhost'</b>, username isi dg <b>'root'</b>, password kita kosongi dan untuk database kita isikan <b>'datauser' </b>-> kenapa datauser karena nama database yang saya buat saya beri nama <b>datauser</b><br><br>
![12](https://user-images.githubusercontent.com/62318532/86890640-d33b8500-c127-11ea-9058-dc2d8b111c48.png)<br><br>

Pertama kita buat folder baru di Models dengan nama  <b>Model_User.php</b> caranya yaitu <b>klik kanan pada Models</b> lalu <b>pilih new file</b> <br><br>
![13](https://user-images.githubusercontent.com/62318532/86890692-e4849180-c127-11ea-807f-6307377951fd.png)<br><br>

Lalu ketikkan seperti tampilan dibawah ini. nama classnya kita sesuaikan dg nama file yaitu <b>Model_User</b>, lalu kita membuat <b>fuction get_data</b> untuk mengambil data dari database, lalu fuction kita kasih parameter email dan password<br><br>
![14](https://user-images.githubusercontent.com/62318532/86891198-a3d94800-c128-11ea-8036-665d5ae23292.png)<br><br>

Selanjutnya kita buat controller baru, caranya <b>klik kanan pada Controller</b> lalu <b>pilih new file</b> kita kasih nama <b>Login.php</b><br><br>
![15](https://user-images.githubusercontent.com/62318532/86891244-b94e7200-c128-11ea-856b-8c81ce472599.png)<br><br>

Class nya kita sesuaikan yaitu<b> Login, return view ke login_form</b><br><br>
![16](https://user-images.githubusercontent.com/62318532/86891626-58736980-c129-11ea-872b-2f3a9696ef0a.png)<br><br>

Lalu kia buat file baru di view dengan nama <b>login_form.php</b><br><br>
![17](https://user-images.githubusercontent.com/62318532/86891913-bbfd9700-c129-11ea-9ceb-08a07ce9b513.png)<br><br>

Kita bisa copy tamplate di getboostrap, lalu kita paste di <b>login_form.php </b>kita lalu sesuaikan dengan keinginann kita<br><br>
![22](https://user-images.githubusercontent.com/62318532/86892135-0bdc5e00-c12a-11ea-9669-e763dd050b4c.png)<br><br>

Selanjutnya kita cek dengan mengetikkan <b>localhost:8080/Login</b>. maka akan muncul tampilannya seperti gambar dibawah ini<br><br>
![24](https://user-images.githubusercontent.com/62318532/86892623-b2286380-c12a-11ea-9adb-11d653467e7e.png)<br><br>

Di form kita <b>tambahkan method post</b> dan <b>actionnya kita arahkan halaman sedang login ke login/go_login</b><br><br>
![Untitled](https://user-images.githubusercontent.com/62318532/86892918-19deae80-c12b-11ea-8a2a-5139b9048176.png)<br><br>

Jangan lupa kita kasih name: email dan passwordnya<br><br>
![Untitled 2png](https://user-images.githubusercontent.com/62318532/86893263-8e195200-c12b-11ea-9cf4-8b4c0313da96.png)<br><br>

Kita akan buat <b>fuction go_login di controller Login.php</b> seperti tampilan dibawah ini, penjelasannya dapat dilihat pada penjelasan dibawah ini <br><br>
![Untitled3](https://user-images.githubusercontent.com/62318532/86894293-0f251900-c12d-11ea-8007-8f127049828d.png)<br><br>

Kita buat controller <b>user.php</b> lalu classnya yaitu <b>user lalu return mengarah ke view home_user</b><br><br>
![Untitled4](https://user-images.githubusercontent.com/62318532/86894449-4693c580-c12d-11ea-84b5-290c35d474f5.png)<br><br>

Lalu kita buat home_user.php di view , seperti tampila dbawah ini<br><br>
![Untitled5](https://user-images.githubusercontent.com/62318532/86894652-91154200-c12d-11ea-8051-33af75735df1.png)<br><br>

Selanjutnya kita coba, buka <b>localhost:8080/Login</b> lalu isikan email serta password sesuai tabbel yang kita buat pada database di <b>phpMyAdmin</b><br><br>
![Untitled6](https://user-images.githubusercontent.com/62318532/86895370-9030e000-c12e-11ea-9760-7cd81ccc7253.png)<br><br>

Jika kita memasukkan email dan password yang benar maka kita akan masuk ke<b> home_user</b><br><br>
![Untitled7](https://user-images.githubusercontent.com/62318532/86895463-b2c2f900-c12e-11ea-879f-86b5f42c1616.png)<br><br>

Sebaliknya jika kita salah memasukkan data email dan password maka kita akan ke load di login seperti tampilan dibawah ini.<br><br>
![Untitled9](https://user-images.githubusercontent.com/62318532/86895724-19481700-c12f-11ea-8d94-a1cc32cb13d9.png)
<br><br>

Langkah selanjutnya kita beri alert atau peringatan untuk memberirtahukan jika  kita salah memasukkan email ataupun password yaitu langkah pertama kita tambahkan <b>session()->setFlashdata('gagal','Username / Password salah !!!');</b> pada Controller <b>Login.php</b><br><br>
![Untitled10](https://user-images.githubusercontent.com/62318532/86895913-5f04df80-c12f-11ea-9bf4-3bf5def61f0d.png)<br><br>

Buka <b>login_form.php</b> lalu tambahkan kodingan seperti dibawah ini<br><br>
![Untitled11](https://user-images.githubusercontent.com/62318532/86896046-92476e80-c12f-11ea-9964-3e69cacb22bc.png)<br><br>

Kita akan coba buka <b>localhost:8080/Login</b> masukkan email atau password yang tidak sesuai dengan tabel datauser maka akan muncul alert yag mengatakan bahwa email atau password salah<br><br>
![Untitled8](https://user-images.githubusercontent.com/62318532/86895556-d6863f00-c12e-11ea-8553-386ec64a4f2a.png)<br><br>

Langkah terakir kita buat <b>function logout di controller Login.php</b> seperti tampilan dibawah ini, jika kita logout maka kita akan ke load ke halaman login<br><br>
![Untitled12](https://user-images.githubusercontent.com/62318532/86896236-e3eff900-c12f-11ea-9e7d-2f7991966bc8.png)<br><br>

Tambahkan <b><?= base_url('login/logout'); ?></b> agar ketika tombol logout diklik maka akan ke load mengarah ke <b>login/logout</b><br><br>
![Untitled13](https://user-images.githubusercontent.com/62318532/86896434-27e2fe00-c130-11ea-91aa-9292d2d510f4.png)<br><br>

Seperti biasanya kita cek di <b>localhost:8080/Login</b> lalu masukkan email dan password yang sesuai lalu kita akan diarahkan ke halaman <b>home_user</b> lalu kita coba klik <b>logout</b> maka kita akan kembali ke halaman <b>login_form </b><br><br>
![Untitled14](https://user-images.githubusercontent.com/62318532/86896576-58c33300-c130-11ea-9c88-f098b1bbe497.png)<br><br>

Agar kita <b>tak perlu mengetikkan localhost:8080/Login</b> setiap kali masuk, kita bisa ganti <b>Home::index </b>menjadi <b>Login:index</b> pada file <b>app/roters.php</b> seperti tampilan dibawah ini <br><br>
![Untitled15](https://user-images.githubusercontent.com/62318532/86896689-8f994900-c130-11ea-8692-f6225889734f.png)<br><br>

Dapat kita coba ketikkan <b>localhost:8080</b> maka langsung akan ke Login. Seperti tampilan dibawah ini<br><br>
![Untitled16](https://user-images.githubusercontent.com/62318532/86896775-b3f52580-c130-11ea-8645-25a23cf79adc.png)<br><br>

<h3><b>TAMPILAN KESELURUHAN</b></h3>
Tampilan Awal<br><br>

![tam1](https://user-images.githubusercontent.com/62318532/86905447-44853300-c13c-11ea-9424-65e9dd3cd9bf.jpg)<br><br>

<br><br>Tampilan saat berhasil Login<br><br>
![tam2](https://user-images.githubusercontent.com/62318532/86900850-1270d280-c136-11ea-9e0c-aa19a8716d99.png)<br><br>

Tampilan saat gagal login atau salah memasukkan email dan password<br><br>
![tam3](https://user-images.githubusercontent.com/62318532/86900864-156bc300-c136-11ea-978d-2851afa35ac2.png)<br><br>

Tampilan saat klik logout <br><br>
![tam4](https://user-images.githubusercontent.com/62318532/86900874-17ce1d00-c136-11ea-8943-1b44b0fba1b2.png)<br><br>




<h1>LANGKAH PUSH FILE KE GITHUB</h1><br>
Pertama kita klik kanan pada folder file <b>CI, lalu klik “Git Bash Here"</b><br><br>

![git1 - Copy](https://user-images.githubusercontent.com/62318532/86905768-bfe6e480-c13c-11ea-8bd0-16959697cdd2.jpg))<br><br>

Maka akan tampil command git bash seperti dibawah ini, dan ketik perintah  <b>git init</b><br><br>
![git2](https://user-images.githubusercontent.com/62318532/86897642-e6ebe900-c131-11ea-97a1-a94c8fe71337.png)<br><br>

Lanjut ketik perintah <b>git add .</b><br><br>
![git3](https://user-images.githubusercontent.com/62318532/86897943-48ac5300-c132-11ea-83f1-0eff9cfc27ef.png)<br><br>

Selanjutnya ketik: <b>git commit –m Tekweblanjut_Login_1800016025</b><br><br>
![git4](https://user-images.githubusercontent.com/62318532/86898327-c4a69b00-c132-11ea-859c-d1748b843122.png)<br><br>

Berikutnya ketikkan <b>git remote add origin https://github.com/MeidaSafira/Tekweblanjut_Login_1800016025.git</b><br><br>
![git5](https://user-images.githubusercontent.com/62318532/86898842-66c68300-c133-11ea-86ae-7aa21d5dbad2.png)<br><br>

Lalu ketik <b>git push -u origin master</b>, Sesaat kemudian, proses upload pun berlangsung.<br><br>
![git6](https://user-images.githubusercontent.com/62318532/86899953-dee17880-c134-11ea-907f-af49c4b18d32.png)<br><br>

Hasilnya dapat dilihat pada guthub, seprti tampilan dibawah ini<br><br>
![git7](https://user-images.githubusercontent.com/62318532/86900145-2c5de580-c135-11ea-83ee-6669a38efdc9.png)<br><br>
