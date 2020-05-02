**“Visualisasi data menggunakan CodeIgniter, Uikit dan Google Charts”**

Berikut ini merupakan catatan penting dalam pembuatan Project Visualisasi data penjualan :

1. Instal Aplikasi **CodeIgniter**, **Uikit** dan **Google Charts.**

![Picture1](https://user-images.githubusercontent.com/56031402/80853751-6e623b00-8c5d-11ea-9675-7cb2d2f23f47.png)
![Picture2](https://user-images.githubusercontent.com/56031402/80853753-70c49500-8c5d-11ea-8602-d8baaba74be7.png)

2. Buka **xampp → htdocs** dan letakkan CI yang sudah kita instal tadi dengan mengubah nama foldernya menjadi **visin-gcharts** seperti berikut ini.

![Picture3](https://user-images.githubusercontent.com/56031402/80853755-728e5880-8c5d-11ea-8bca-66a2328f7f3d.png)

3. Buat folder **vendor** yang di dalam nya berisi **CSS** dan **JS** dari uikit yang sudah kita download

![Picture4](https://user-images.githubusercontent.com/56031402/80853760-74f0b280-8c5d-11ea-8dbe-561889d3e7c8.png)
![Picture5](https://user-images.githubusercontent.com/56031402/80853762-76ba7600-8c5d-11ea-923b-c664115a64d1.png)

4. Kemudian Instal **xampp** sebagai syarat dalam pembuatan project

5. DoubelClick **xampp-control**, kemudian klik **Start** pada bagian **Apache** dan **MySQL**

![Picture6](https://user-images.githubusercontent.com/56031402/80853763-78843980-8c5d-11ea-9780-9bf81793a5aa.png)

6. Buka Browser dengan alamat http://localhost/visin-gcharts/

![Picture7](https://user-images.githubusercontent.com/56031402/80853765-7b7f2a00-8c5d-11ea-870a-77e271c325aa.png)

7. Klik **Local Disk (C) → xampp → htdocs → visin-gcharts → app → Config** lalu buka **autoload.PHP**

![Picture8](https://user-images.githubusercontent.com/56031402/80853766-7de18400-8c5d-11ea-8c60-9a61ffa0f6f2.png)

8. Cari baris kode **$autoload['helper']=array()** kemudian ubah menjadi **$autoload['helper']=array('url')**

![Picture9](https://user-images.githubusercontent.com/56031402/80853767-7fab4780-8c5d-11ea-8daa-6b53df58abce.png)
![Picture10](https://user-images.githubusercontent.com/56031402/80853769-80dc7480-8c5d-11ea-8043-d906c4a783bc.png)

9. Buat file di folder **views** dengan nama **visin.PHP** dan isi dengan kode sebagai berikut

![Picture11](https://user-images.githubusercontent.com/56031402/80853770-820da180-8c5d-11ea-985d-fc7701048b9f.png)
![Picture12](https://user-images.githubusercontent.com/56031402/80853775-85a12880-8c5d-11ea-8d12-65a216eb14ff.png)

10. Buat file di folder **application > controllers** dengan nama **Visin.PHP** dan isi dengan kode sebagai berikut

![Picture13](https://user-images.githubusercontent.com/56031402/80853776-876aec00-8c5d-11ea-8867-ca315a497733.png)
![Picture14](https://user-images.githubusercontent.com/56031402/80853780-8a65dc80-8c5d-11ea-9358-4c213d95c6a9.png)

11. Update file **application > config > routes.php**. kemudian cari baris kode yang berisi **$route['default_controller'] = 'welcome';** dan ganti menjadi **$route['default_controller'] = 'visin';**. Ini akan membuat default controller mengarah ke **Visin.php** sehingga saat diakses melalui browser localhost/visin-gcharts maka akan langsung mengarah ke halaman **visin**.

![Picture15](https://user-images.githubusercontent.com/56031402/80853781-8afe7300-8c5d-11ea-9689-cc4b9943e771.png)
![Picture16](https://user-images.githubusercontent.com/56031402/80853786-8df96380-8c5d-11ea-83f0-8b686c5e8495.png)

Ubah menjadi seperti berikut.
![Picture17](https://user-images.githubusercontent.com/56031402/80853787-8f2a9080-8c5d-11ea-87c9-e78ed9e96d5c.png)

12. Sehingga tampilannya akan seperti berikut ini

![Picture18](https://user-images.githubusercontent.com/56031402/80853788-8fc32700-8c5d-11ea-8310-c8552bda83b3.png)

13. Update file pada **application>views>visin.php**. Kemudian Lampirkan tautan librari Javascript pada elemen head seperti berikut ini

![Picture19](https://user-images.githubusercontent.com/56031402/80853790-92258100-8c5d-11ea-8333-df60e2931d3d.png)
![Picture20](https://user-images.githubusercontent.com/56031402/80853792-93ef4480-8c5d-11ea-9ab3-6b8641b9676e.png)

Ubahlah menjadi seperti berikut
![Picture21](https://user-images.githubusercontent.com/56031402/80853797-994c8f00-8c5d-11ea-8f5c-44ef38c0cf0d.png)

14. Buat sample grafik berikut ini untuk memeriksa apakah librari sudah berhasil 	diintegrasikan kedalam Codeigniter. Update file **application>views>visin.php**

![Picture22](https://user-images.githubusercontent.com/56031402/80853799-9fdb0680-8c5d-11ea-9dcb-c7ea75539f0c.png)

Diupdate menjadi seperti berikut
![Picture23](https://user-images.githubusercontent.com/56031402/80853808-a5d0e780-8c5d-11ea-80d0-eaccafa77aa0.png)

15. Buka browser dengan alamat http://localhost/visin-gcharts/ sehingga tampilannya akan seperti berikut ini

![Picture24](https://user-images.githubusercontent.com/56031402/80853809-a9646e80-8c5d-11ea-95ef-554e603ad8ca.png)

**- Menentukan data row**

1. Untuk menggunakan file JSON pada project Codeigniter, buat folder pada proyek Codeigniter **visin-gcharts>assets** dan letakkan file **json** di dalamnya.

![Picture25](https://user-images.githubusercontent.com/56031402/80853812-ab2e3200-8c5d-11ea-90db-1afc84cc70ab.png)
![Picture26](https://user-images.githubusercontent.com/56031402/80853814-ae292280-8c5d-11ea-92f5-18e004f94255.png)

2. Update file **application>controllers>Visin.php** menjadi seperti berikut ini

![Picture27](https://user-images.githubusercontent.com/56031402/80853817-b1bca980-8c5d-11ea-9240-04d833dcc178.png)
![Picture28](https://user-images.githubusercontent.com/56031402/80853819-b4b79a00-8c5d-11ea-9445-2bce7371c5d5.png)

Diupdate menjadi seperti berikut
![Picture29](https://user-images.githubusercontent.com/56031402/80853821-b7b28a80-8c5d-11ea-80c7-e18626b915ae.png)

3. Ubah dibagian **$dataUrl=base_url('assets/data_row.json');** menjadi **$dataUrl=base_url('assets/sales.json');**

![Picture30](https://user-images.githubusercontent.com/56031402/80853822-bbdea800-8c5d-11ea-8ea4-1c13d1fda9ba.png)

4. Untuk sementara kode **$this->load->view('visin');** dinonaktifkan terlebih dahulu untuk memeriksa apakah file json sudah berhasil dibaca. Pembacaan file json tersebut menggunakan fungsi **file_get_contens()**. Buka **browser** untuk memastikan file berhasil terbaca.

![Picture31](https://user-images.githubusercontent.com/56031402/80853823-be410200-8c5d-11ea-850b-0664403aac40.png)
![Picture32](https://user-images.githubusercontent.com/56031402/80853826-c5681000-8c5d-11ea-950e-5a835e3e7e14.png)

5. Mengkonversi data **JSON** menjadi **Array PHP** dengan update kode pada **Visin.php** menjadi seperti berikut ini

![Picture33](https://user-images.githubusercontent.com/56031402/80853831-cc8f1e00-8c5d-11ea-8f3f-671b6c2dfe53.png)

Update menjadi seperti berikut ini dan jangan lupa pada bagian **$dataUrl=base_url('assets/data_row.json');** diubah menjadi **$dataUrl=base_url('assets/sales.json');**

![Picture34](https://user-images.githubusercontent.com/56031402/80853832-cef17800-8c5d-11ea-9ef4-1ac3bea5c7f6.png)

Sehingga tampilannya akan seperti berikut ini
![Picture35](https://user-images.githubusercontent.com/56031402/80853839-d4e75900-8c5d-11ea-9ece-712153bc6d54.png)

6. Menentukan layout visualisasi dengan mengupdate **visin.php**

![Picture36](https://user-images.githubusercontent.com/56031402/80853842-d9137680-8c5d-11ea-9fd1-c71aa9a50bf9.png)

Update menjadi seperti berikut
![Picture37](https://user-images.githubusercontent.com/56031402/80853844-dc0e6700-8c5d-11ea-95fc-a39b4d40972d.png)

Tampilannya akan seperti berikut ini
![Picture38](https://user-images.githubusercontent.com/56031402/80853845-de70c100-8c5d-11ea-8c90-4023388a60f3.png)

7. Data penjualan berdasarkan region dengan mengupdate **Visin.php** sebagai berikut ini

![Picture39](https://user-images.githubusercontent.com/56031402/80853853-e7619280-8c5d-11ea-881a-d0f2c16d10f2.png)

Update menjadi seperti berikut
![Picture40](https://user-images.githubusercontent.com/56031402/80853855-e9c3ec80-8c5d-11ea-97c9-5a80fe484733.png)

Perhitungan tabulasi menggunakan fungsi **region($data)**. Buka **browser** maka tampilannya akan seperti berikut ini
![Picture41](https://user-images.githubusercontent.com/56031402/80853856-efb9cd80-8c5d-11ea-95fb-94faafb76214.png)

8.Update **Visin.php** untuk mengkonversi data tersebut agar sesuai. Lakukan prosedur konversi sehingga fungsi** region()** menjadi seperti kode berikut

![Picture42](https://user-images.githubusercontent.com/56031402/80853858-f3e5eb00-8c5d-11ea-84bc-58d99c207293.png)

Update menjadi seperti berikut ini
![Picture43](https://user-images.githubusercontent.com/56031402/80853861-fa746280-8c5d-11ea-8757-8841a8b3798a.png)

Tampilannya akan seperti berikut ini
![Picture44](https://user-images.githubusercontent.com/56031402/80853864-0a8c4200-8c5e-11ea-968b-57f20b23bdb6.png)

9. Pastikan bahwa kode pada file **controllers>Visin.php** adalah seperti berikut

![Picture45](https://user-images.githubusercontent.com/56031402/80853872-1546d700-8c5e-11ea-934d-20b02caf4f54.png)

**Tampilannya**
![Picture46](https://user-images.githubusercontent.com/56031402/80853875-255eb680-8c5e-11ea-83bf-3ebcb7e73802.png)

**- Data penjualan berdasarkan region**

10. Selanjutnya update kode Javascript yang ada pada file **view>visin.php** menjadi seperti berikut ini

![Picture47](https://user-images.githubusercontent.com/56031402/80853892-4921fc80-8c5e-11ea-9ad1-9518e7cc8681.png)
![Picture48](https://user-images.githubusercontent.com/56031402/80853897-5212ce00-8c5e-11ea-94d0-bc6203a617b9.png)

11. Update file **Controller>Visin.php** menjadi seperti berikut ini

![Picture49](https://user-images.githubusercontent.com/56031402/80853902-5ccd6300-8c5e-11ea-8448-cdd4d992f646.png)

**Tampilannya**
![Picture50](https://user-images.githubusercontent.com/56031402/80853906-635bda80-8c5e-11ea-9262-934b84789ce4.png)

**- Data Penjualan Berdasarkan Sales**

12.Update kode **Javascript** yang ada pada file **view>visin.php** menjadi seperti berikut ini

![Picture51](https://user-images.githubusercontent.com/56031402/80853907-6951bb80-8c5e-11ea-85f2-5749780deff0.png)
![Picture52](https://user-images.githubusercontent.com/56031402/80853911-6eaf0600-8c5e-11ea-95d6-463828f2c504.png)

13.Update file **Controller>Visin.php** menjadi seperti berikut ini

![Picture53](https://user-images.githubusercontent.com/56031402/80853913-740c5080-8c5e-11ea-95e8-f3611ce6f524.png)
![Picture54](https://user-images.githubusercontent.com/56031402/80853917-7d95b880-8c5e-11ea-9cee-401552764f24.png)

**Tampilannya**
![Picture55](https://user-images.githubusercontent.com/56031402/80853920-825a6c80-8c5e-11ea-8349-6e65f1fe4e69.png)

**- Data Penjualan Berdasarkan Produk**

14.Update kode Javascript yang ada pada **file view>visin.php** menjadi seperti berikut ini

![Picture56](https://user-images.githubusercontent.com/56031402/80853923-86868a00-8c5e-11ea-99cf-6361ebda5ed3.png)
![Picture57](https://user-images.githubusercontent.com/56031402/80853931-8b4b3e00-8c5e-11ea-9024-1560e589dce4.png)

**- Data Penjualan Berdasarkan Bulan di Tahun Tertentu**

15.Update file **Controller>Visin.php** menjadi seperti berikut ini

![Picture58](https://user-images.githubusercontent.com/56031402/80853932-8e462e80-8c5e-11ea-823b-56b093a53924.png)
![Picture59](https://user-images.githubusercontent.com/56031402/80853934-943c0f80-8c5e-11ea-97e1-dc85ba86457d.png)
![Picture60](https://user-images.githubusercontent.com/56031402/80853939-9aca8700-8c5e-11ea-8f1d-c7038bf1a384.png)

**Tampilannya** 
![Picture61](https://user-images.githubusercontent.com/56031402/80853941-9e5e0e00-8c5e-11ea-851d-077e2f701768.png)

16. Update kode **Javascript** yang ada pada file **view>visin.php **menjadi seperti berikut ini

![Picture62](https://user-images.githubusercontent.com/56031402/80853947-a4ec8580-8c5e-11ea-8d54-1c5690799511.png)
![Picture63](https://user-images.githubusercontent.com/56031402/80853951-ac139380-8c5e-11ea-9710-df7be521ce37.png)
![Picture64](https://user-images.githubusercontent.com/56031402/80853954-b3d33800-8c5e-11ea-8a9f-b9998393a448.png)

17.Update file **Controller>Visin.php** menjadi seperti berikut ini

![Picture65](https://user-images.githubusercontent.com/56031402/80853957-b7ff5580-8c5e-11ea-9be3-054762ba8743.png)
![Picture66](https://user-images.githubusercontent.com/56031402/80853961-bcc40980-8c5e-11ea-8050-147df750018c.png)
![Picture67](https://user-images.githubusercontent.com/56031402/80853964-c0579080-8c5e-11ea-8e9d-dcfa3539ac54.png)

**Tampilannya**
![Picture68](https://user-images.githubusercontent.com/56031402/80853966-c3528100-8c5e-11ea-8d32-e9026a1f9eb9.png)

* Ikuti perintah seperti dibawah ini untuk menampilkan semua gambar visualisasi data penjualan.

Update kode **Javascript** yang ada pada file **view>visin.php** menjadi seperti berikut ini

![Picture69](https://user-images.githubusercontent.com/56031402/80853970-c8173500-8c5e-11ea-8a27-1090c94c7e31.png)
![Picture70](https://user-images.githubusercontent.com/56031402/80853973-cd747f80-8c5e-11ea-95b3-652a359f90c3.png)
![Picture71](https://user-images.githubusercontent.com/56031402/80853977-d49b8d80-8c5e-11ea-850e-c0ce2b3d5a09.png)
![Picture72](https://user-images.githubusercontent.com/56031402/80853981-d9f8d800-8c5e-11ea-9156-552f9366c564.png)

Update file **Controller>Visin.php** menjadi seperti berikut ini

![Picture73](https://user-images.githubusercontent.com/56031402/80853984-dc5b3200-8c5e-11ea-9dd6-42a3a18a93af.png)
![Picture74](https://user-images.githubusercontent.com/56031402/80853987-dfeeb900-8c5e-11ea-9764-55efbe91b1e0.png)
![Picture75](https://user-images.githubusercontent.com/56031402/80853991-e7ae5d80-8c5e-11ea-9453-e0504c2e1edd.png)
![Picture76](https://user-images.githubusercontent.com/56031402/80853993-ed0ba800-8c5e-11ea-8ca4-c0608487c0cf.png)
![Picture77](https://user-images.githubusercontent.com/56031402/80853995-f1d05c00-8c5e-11ea-99fb-2b0d78ae287c.png)
![Picture78](https://user-images.githubusercontent.com/56031402/80853996-f6951000-8c5e-11ea-909f-24934b786984.png)
![Picture79](https://user-images.githubusercontent.com/56031402/80853998-fc8af100-8c5e-11ea-8fba-55ffd9ce89ad.png)

Tampilannya akan seperti berikut ini 

![Picture80](https://user-images.githubusercontent.com/56031402/80854113-baae7a80-8c5f-11ea-8777-72ad21d33e23.png)
![Picture81](https://user-images.githubusercontent.com/56031402/80854018-1b898300-8c5f-11ea-9271-e503ff763393.png)
![Picture82](https://user-images.githubusercontent.com/56031402/80854020-20e6cd80-8c5f-11ea-8a5a-7ffe3d5bd555.png)
![Picture83](https://user-images.githubusercontent.com/56031402/80854023-247a5480-8c5f-11ea-981f-7bb1ad5f002c.png)

 


