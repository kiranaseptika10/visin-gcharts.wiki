Welcome to the visin-gcharts wiki!
# VISUALISASI INFORMASI
Visualisasi informasi dari projek penjualan menggunakan interaksi anatra php framework CI V.3.1.11, framework UIKIT v.3.4.0, google charts dan XAMPP sebagai Webservice. Selanjutnya untuk data yang digunakan menggunakan format JSON.
Adapun Catatan Penting dalam membangun project visualisasi informasi.
### 1. Mengetahui Interaksi antara CI, UIKIT, GOOGLE CHARTS dan XAMPP.
       * Instalasi CI   
         pada tahap ini instalasi CI sebagai framework php di letakkan pada htdocs, dengan tujuan untuk dapat dipanggil di 
         webbrowser. 
       * Instalasi UIKIT
         Selanjutnya memasukkan Framework UI pada projek tersebut. Framework UIKIT berisi bahasa JS dan CSS. Kemudian, 
         untuk membaca UI pada web browser maka lakukan configurasi atau update pada file app/config/autoload.php dengan  
         |$autoload['helper'] = array('url')|. Tahap selanjutnya membuat file visin.php app/view dan file Visin.php pada 
         app/controller. dan terakhir untuk dapat membaca UIKIT, update file  app/config/route.php dengan 
         |$route['default_controller'] = 'visin';|
       * Instalasi Google Charts
         Caranya yaitu denganupdate file visin.php pada app/view. Pada javascript elemen head untuk menampilkat chart maka 
         perlu cara mengambil API Visualisasi dengan code |google.charts.load ...| kemudian cara mengambil fungsi 
         drawcharts yaitu dengan code |google.charts.setOnLoadCallback(drawChart);|. Selanjutnya menentukan data yang akan 
         ditampilkan dengan membuat function drawCharts tersendiri yang berisi code data tabel, pengaturan Chart, dan 
         Gambar chart kedalam elemen dengan id diagram yang dipilih dan tetulis pada code yang ada di dalam body.
### 2. Mengetahui tahapan visualisasi.
       * Menentukan data yang diolah.
         Data yang diolah yang berbentuk data row, yang digunakan disini yaitu sumber data JSON. Ditahap ini hal yang 
         perlu diperhatikan yaitu menyiapkan data JSON terlebih dahulu dengan membuat folder tersendiri pada projek CI 
         yang dipakai, membaca data JSON ini dengan update file app/controller/Visin.php. Cara membaca file json dengan 
         $dataUrl=base_url('_nama letak file json_') dan file_get_contents(). Setelah file dapat terbaca langkah 
         selanjutnya memahami struktur data JSON dan terakhir konversi data JSON kedalam format PHP. Tahap konversi ini 
         yaitu membaca file json berbentuk string dengan $dataStringJson, mengkonversi data sting ke array dengan 
         json_decode(), terakhir akses data row yang diperlukan.
       * Menyusun Problem statment data
         Setelah data row siap, tahap selanjutnya menyusun problem statement data. Pada tahap ini yang dilakukan adalah 
         membuat data tabel dalam format cross tabulation, kemudian menyusun cross tabulation berdasar problem statment 
         yang ada. Pada tahap cross tabulatian ini memungkinkan terdapat algorithma pada data row. Algoritma ini terletak 
         pada file app/controller/Visin.php.
       * Menentukan teknik Visualisasi
         Teknik visualisasi terdiri dari pie chart, bar chart, line chart atau gabungan antara bar dan line chart.
       * Menentukan Lay out
         Tahap ini merupakan tahap untuk menentukan posisi dari setiap visualisasi dari problem statment yang dibuat.

Kesimpulan
Tahapan terpenting visualisasi yaitu pada proses menyusun problem statement data yang kemudian di ubah ke cross tabulation dan memerlukan algoritma tersendiri. Dalam Project yang dibuat ini ada beberapa langkah yang kurang maksimal dan keliru yaitu pada proses layouting. Karena layout yang saya buat tidak sesuai yang dicontohkan.