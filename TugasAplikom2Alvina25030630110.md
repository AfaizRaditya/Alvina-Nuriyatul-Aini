# Pendahuluan dan Pengenalan Cara Kerja EMT
Selamat datang! Ini adalah pengantar pertama ke Euler Math Toolbox (disingkat EMT
atau Euler). EMT adalah sistem terintegrasi yang merupakan perpaduan kernel
numerik Euler dan program komputer aljabar Maxima.


* 
Bagian numerik, GUI, dan komunikasi dengan Maxima telah dikembangkan oleh R.
* Grothmann, seorang profesor matematika di Universitas Eichstätt, Jerman. Banyak
* algoritma numerik dan pustaka software open source yang digunakan di dalamnya.


* 
Maxima adalah program open source yang matang dan sangat kaya untuk perhitungan
* simbolik dan aritmatika tak terbatas. Software ini dikelola oleh sekelompok
* pengembang di internet.


* 
Beberapa program lain (LaTeX, Povray, Tiny C Compiler, Python) dapat digunakan
* di Euler untuk memungkinkan perhitungan yang lebih cepat maupun tampilan atau
* grafik yang lebih baik.


Yang sedang Anda baca (jika dibaca di EMT) ini adalah berkas notebook di EMT.
Notebook aslinya bawaan EMT (dalam bahasa Inggris) dapat dibuka melalui menu
File, kemudian pilih "Open Tutorias and Example", lalu pilih file "00 First
Steps.en". Perhatikan, file notebook EMT memiliki ekstensi ".en". Melalui
notebook ini Anda akan belajar menggunakan software Euler untuk menyelesaikan
berbagai masalah matematika.


Panduan ini ditulis dengan Euler dalam bentuk notebook Euler, yang berisi teks
(deskriptif), baris-baris perintah, tampilan hasil perintah (numerik, ekspresi
matematika, atau gambar/plot), dan gambar yang disisipkan dari file gambar.


Untuk menambah jendela EMT, Anda dapat menekan [F11]. EMT akan menampilkan
jendela grafik di layar desktop Anda. Tekan [F11] lagi untuk kembali ke tata
letak favorit Anda. Tata letak disimpan untuk sesi berikutnya.


Anda juga dapat menggunakan [Ctrl]+[G] untuk menyembunyikan jendela grafik.
Selanjutnya Anda dapat beralih antara grafik dan teks dengan tombol [TAB].


Seperti yang Anda baca, notebook ini berisi tulisan (teks) berwarna hijau, yang
dapat Anda edit dengan mengklik kanan teks atau tekan menu Edit -&gt; Edit Comment
atau tekan [F5], dan juga baris perintah EMT yang ditandai dengan "&gt;" dan
berwarna merah. Anda dapat menyisipkan baris perintah baru dengan cara menekan
tiga tombol bersamaan: [Shift]+[Ctrl]+[Enter].


## Komentar (Teks Uraian)

Komentar atau teks penjelasan dapat berisi beberapa "markup" dengan sintaks
sebagai berikut.


   - * Judul  
   - ** Sub-Judul  
   - latex: F (x) = \int_a^x f (t) \, dt  
   - mathjax: \frac{x^2-1}{x-1} = x + 1  
   - maxima: 'integrate(x^3,x) = integrate(x^3,x) + C  
   - http://www.euler-math-toolbox.de  
   - See: http://www.google.de | Google  
   - image: hati.png  
   - ---  

Hasil sintaks-sintaks di atas (tanpa diawali tanda strip) adalah sebagai berikut.


# Judul

## Sub-Judul

$$\frac{x^2-1}{x-1} = x + 1$$


maxima: 'integrate(x^3,x) = integrate(x^3,x) + C


  <a href="http://www.euler-math-toolbox.de">http://www.euler-math-toolbox.de</a>


  <a href="http://www.google.de">Google</a>


image: hati.png


---

Gambar diambil dari folder images di tempat file notebook berada dan tidak dapat
dibaca dari Web. Untuk "See:", tautan (URL)web lokal dapat digunakan.


Paragraf terdiri atas satu baris panjang di editor. Pergantian baris akan memulai
baris baru. Paragraf harus dipisahkan dengan baris kosong.


\>// baris perintah diawali dengan \>, komentar (keterangan) diawali dengan //


# Baris Perintah

Mari kita tunjukkan cara menggunakan EMT sebagai kalkulator yang sangat
canggih.


EMT berorientasi pada baris perintah. Anda dapat menuliskan satu atau lebih
perintah dalam satu baris perintah. Setiap perintah harus diakhiri dengan koma
atau titik koma.


* 
Titik koma menyembunyikan output (hasil) dari perintah.

* 
Sebuah koma mencetak hasilnya.

* 
Setelah perintah terakhir, koma diasumsikan secara otomatis (boleh tidak
* ditulis).


Dalam contoh berikut, kita mendefinisikan variabel r yang diberi nilai 1,25.
Output dari definisi ini adalah nilai variabel. Tetapi karena tanda titik koma,
nilai ini tidak ditampilkan. Pada kedua perintah di belakangnya, hasil kedua
perhitungan tersebut ditampilkan.


\>r=1.25; pi\*r^2, 2\*pi\*r


    4.90873852123
    7.85398163397

## Latihan untuk Anda

* 
Sisipkan beberapa baris perintah baru

* 
Tulis perintah-perintah baru untuk melakukan suatu perhitungan yang Anda
* inginkan, boleh menggunakan variabel, boleh tanpa variabel.
* ---
* Beberapa catatan yang harus Anda perhatikan tentang penulisan sintaks perintah
* EMT.


* 
Pastikan untuk menggunakan titik desimal, bukan koma desimal untuk bilangan!

* 
Gunakan * untuk perkalian dan ^ untuk eksponen (pangkat).

* 
Seperti biasa, * dan / bersifat lebih kuat daripada + atau -.

* 
^ mengikat lebih kuat dari *, sehingga pi * r ^ 2 merupakan rumus luas
* lingkaran.

* 
Jika perlu, Anda harus menambahkan tanda kurung, seperti pada 2 ^ (2 ^ 3).


Perintah r = 1.25 adalah menyimpan nilai ke variabel di EMT. Anda juga dapat
menulis r: = 1.25 jika mau. Anda dapat menggunakan spasi sesuka Anda.


Anda juga dapat mengakhiri baris perintah dengan komentar yang diawali dengan dua
garis miring (//).


\>r := 1.25 // Komentar: Menggunakan  := sebagai ganti =


    1.25

Argumen atau input untuk fungsi ditulis di dalam tanda kurung.


\>sin(45°), cos(pi), log(sqrt(E))


    0.707106781187
    -1
    0.5

Seperti yang Anda lihat, fungsi trigonometri bekerja dengan radian, dan derajat
dapat diubah dengan °. Jika keyboard Anda tidak memiliki karakter derajat tekan
[F7], atau gunakan fungsi deg() untuk mengonversi.


EMT menyediakan banyak sekali fungsi dan operator matematika.Hampir semua fungsi
matematika sudah tersedia di EMT. Anda dapat melihat daftar lengkap fungsi-fungsi
matematika di EMT pada berkas Referensi (klik menu Help -&gt; Reference)


Untuk membuat rangkaian komputasi lebih mudah, Anda dapat merujuk ke hasil
sebelumnya dengan "%". Cara ini sebaiknya hanya digunakan untuk merujuk hasil
perhitungan dalam baris perintah yang sama.


\>(sqrt(5)+1)/2, %^2-%+1 // Memeriksa solusi x^2-x+1=0


    1.61803398875
    2

## Latihan untuk Anda

* 
Buka berkas Reference dan baca fungsi-fungsi matematika yang tersedia di EMT.

* 
Sisipkan beberapa baris perintah baru.

* 
Lakukan contoh-contoh perhitungan menggunakan fungsi-fungsi matematika di EMT.
* ---


# Satuan

EMT dapat mengubah unit satuan menjadi sistem standar internasional (SI).
Tambahkan satuan di belakang angka untuk konversi sederhana.


\>1miles  // 1 mil = 1609,344 m


    1609.344

Beberapa satuan yang sudah dikenal di dalam EMT adalah sebagai
berikut. Semua unit diakhiri dengan tanda dolar ($), namun boleh tidak
perlu ditulis dengan mengaktifkan easyunits. 


kilometer$:=1000;


km$:=kilometer$;


cm$:=0.01;


mm$:=0.001;


minute$:=60;


min$:=minute$;


minutes$:=minute$;


hour$:=60*minute$;


h$:=hour$;


hours$:=hour$;


day$:=24*hour$;


days$:=day$;


d$:=day$;


year$:=365.2425*day$;


years$:=year$;


y$:=year$;


inch$:=0.0254;


in$:=inch$;


feet$:=12*inch$;


foot$:=feet$;


ft$:=feet$;


yard$:=3*feet$;


yards$:=yard$;


yd$:=yard$;


mile$:=1760*yard$;


miles$:=mile$;


kg$:=1;


sec$:=1;


ha$:=10000;


Ar$:=100;


Tagwerk$:=3408;


Acre$:=4046.8564224;


pt$:=0.376mm;


Untuk konversi ke dan antar unit, EMT menggunakan operator khusus,
yakni -&gt;.


\>4km -\> miles, 4inch -\> " mm"


    2.48548476895
    101.6 mm

# Format Tampilan Nilai

Akurasi internal untuk nilai bilangan di EMT adalah standar IEEE,
sekitar 16 digit desimal. Aslinya, EMT tidak mencetak semua digit
suatu bilangan. Ini untuk menghemat tempat dan agar terlihat lebih
baik. Untuk mengatrtamilan satu bilangan, operator berikut dapat
digunakan.


\>pi


    3.14159265359

\>longest pi


          3.141592653589793 

\>long pi


    3.14159265359

\>short pi


    3.1416

\>shortest pi


       3.1 

\>fraction pi


    312689/99532

\>short 1200\*1.03^10, long E, longest pi


    1612.7
    2.71828182846
          3.141592653589793 

Format aslinya untuk menampilkan nilai menggunakan sekitar 10 digit.
Format tampilan nilai dapat diatur secara global atau hanya untuk satu
nilai.


Anda dapat mengganti format tampilan bilangan untuk semua perintah
selanjutnya. Untuk mengembalikan ke format aslinya dapat digunakan
perintah "defformat" atau "reset".


\>longestformat; pi, defformat; pi


    3.141592653589793
    3.14159265359

Kernel numerik EMT bekerja dengan bilangan titik mengambang (floating point)
dalam presisi ganda IEEE (berbeda dengan bagian simbolik EMT). Hasil numerik
dapat ditampilkan dalam bentuk pecahan.


\>1/7+1/4, fraction %


    0.392857142857
    11/28

# Perintah Multibaris

Perintah multi-baris membentang di beberapa baris yang terhubung
dengan "..." di setiap akhir baris, kecuali baris terakhir. Untuk
menghasilkan tanda pindah baris tersebut, gunakan tombol
[Ctrl]+[Enter]. Ini akan menyambung perintah ke baris berikutnya dan
menambahkan "..." di akhir baris sebelumnya. Untuk menggabungkan suatu
baris ke baris sebelumnya, gunakan [Ctrl]+[Backspace].


Contoh perintah multi-baris berikut dapat dijalankan setiap kali
kursor berada di salah satu barisnya. Ini juga menunjukkan bahwa ...
harus berada di akhir suatu baris meskipun baris tersebut memuat
komentar.


\>a=4; b=15; c=2; // menyelesaikan a\*x^2+b\*x+c=0 secara manual ...  
\>   D=sqrt(b^2/(a^2\*4)-c/a); ...  
\>   -b/(2\*a) + D, ...  
\>   -b/(2\*a) - D


    -0.138444501319
    -3.61155549868

# Menampilkan Daftar Variabe

Untuk menampilkan semua variabel yang sudah pernah Anda definisikan
sebelumnya (dan dapat dilihat kembali nilainya), gunakan perintah
"listvar".


\>listvar


    r                   1.25
    a                   4
    b                   15
    c                   2
    D                   1.73655549868123

Perintah listvar hanya menampilkan variabel buatan pengguna.
Dimungkinkan untuk menampilkan variabel lain, dengan menambahkan
string  termuat di dalam nama variabel yang diinginkan.


Perlu Anda perhatikan, bahwa EMT membedakan huruf besar dan huruf
kecil. Jadi variabel "d" berbeda dengan variabel "D".


Contoh berikut ini menampilkan semua unit yang diakhiri dengan "m"
dengan mencari semua variabel yang berisi "m$".


\>listvar m$


    km$                 1000
    cm$                 0.01
    mm$                 0.001
    nm$                 1853.24496
    gram$               0.001
    m$                  1
    hquantum$           6.62606957e-34
    atm$                101325

Untuk menghapus variabel tanpa harus memulai ulang EMT gunakan
perintah "remvalue".


\>remvalue a,b,c,D

\>D


    Variable D not found!
    Error in:
    D ...
     ^

# Menampilkan Panduan

Untuk mendapatkan panduan tentang penggunaan perintah atau fungsi di EMT, buka
jendela panduan dengan menekan [F1] dan cari fungsinya. Anda juga dapat
mengklik dua kali pada fungsi yang tertulis di baris perintah atau di teks
untuk membuka jendela panduan.


Coba klik dua kali pada perintah "intrandom" berikut ini!


\>intrandom(10,6)


    [4,  2,  6,  2,  4,  2,  3,  2,  2,  6]

Di jendela panduan, Anda dapat mengklik kata apa saja untuk menemukan
referensi atau fungsi.


Misalnya, coba klik kata "random" di jendela panduan. Kata tersebut
boleh ada dalam teks atau di bagian "See:" pada panduan. Anda akan
menemukan penjelasan fungsi "random", untuk menghasilkan bilangan acak
berdistribusi uniform antara 0,0 dan 1,0. Dari panduan untuk "random"
Anda dapat menampilkan panduan untuk fungsi "normal", dll.


\>random(10)


    [0.270906,  0.704419,  0.217693,  0.445363,  0.308411,  0.914541,
    0.193585,  0.463387,  0.095153,  0.595017]

\>normal(10)


    [-0.495418,  1.6463,  -0.390056,  -1.98151,  3.44132,  0.308178,
    -0.733427,  -0.526167,  1.10018,  0.108453]

# Matriks dan Vektor

EMT merupakan suatu aplikasi matematika yang mengerti "bahasa matriks". Artinya,
EMT menggunakan vektor dan matriks untuk perhitungan-perhitungan tingkat lanjut.
Suatu vektor atau matriks dapat didefinisikan dengan tanda kurung siku.
Elemen-elemennya dituliskan di dalam tanda kurung siku, antar elemen dalam satu
baris dipisahkan oleh koma(,), antar baris dipisahkan oleh titik koma (;).


Vektor dan matriks dapat diberi nama seperti variabel biasa.


\>v=[4,5,6,3,2,1]


    [4,  5,  6,  3,  2,  1]

\>A=[1,2,3;4,5,6;7,8,9]


                1             2             3 
                4             5             6 
                7             8             9 

Karena EMT mengerti bahasa matriks, EMT memiliki kemampuan yang sangat canggih
untuk melakukan perhitungan matematis untuk masalah-masalah aljabar linier,
statistika, dan optimisasi.


Vektor juga dapat didefinisikan dengan menggunakan rentang nilai dengan interval
tertentu menggunakan tanda titik dua (:),seperti contoh berikut ini.


\>c=1:5


    [1,  2,  3,  4,  5]

\>w=0:0.1:1


    [0,  0.1,  0.2,  0.3,  0.4,  0.5,  0.6,  0.7,  0.8,  0.9,  1]

\>mean(w^2)


    0.35

# Bilangan Kompleks

EMT juga dapat menggunakan bilangan kompleks. Tersedia banyak fungsi untuk
bilangan kompleks di EMT. Bilangan imaginer


dituliskan dengan huruf I (huruf besar I), namun akan ditampilkan dengan huruf i
(i kecil).


  re(x) : bagian riil pada bilangan kompleks x.  
  im(x) : bagian imaginer pada bilangan kompleks x.  
  complex(x) : mengubah bilangan riil x menjadi bilangan kompleks.  
  conj(x) : Konjugat untuk bilangan bilangan komplkes x.  
  arg(x) : argumen (sudut dalam radian) bilangan kompleks x.  
  real(x) : mengubah x menjadi bilangan riil.  

Apabila bagian imaginer x terlalu besar, hasilnya akan menampilkan pesan
kesalahan.


  &gt;sqrt(-1) // Error!  
  &gt;sqrt(complex(-1))  

\>z=2+3\*I, re(z), im(z), conj(z), arg(z), deg(arg(z)), deg(arctan(3/2))


    2+3i
    2
    3
    2-3i
    0.982793723247
    56.309932474
    56.309932474

\>deg(arg(I)) // 90°


    90

\>sqrt(-1)


    Floating point error!
    Error in sqrt
    Error in:
    sqrt(-1) ...
            ^

\>sqrt(complex(-1))


    0+1i

EMT selalu menganggap semua hasil perhitungan berupa bilangan riil dan tidak
akan secara otomatis mengubah ke bilangan kompleks.


Jadi akar kuadrat -1 akan menghasilkan kesalahan, tetapi akar kuadrat kompleks
didefinisikan untuk bidang koordinat dengan cara seperti biasa. Untuk mengubah
bilangan riil menjadi kompleks, Anda dapat menambahkan 0i atau menggunakan
fungsi "complex".


\>complex(-1), sqrt(%)


    -1+0i 
    0+1i

# Matematika Simbolik

EMT dapat melakukan perhitungan matematika simbolis (eksak) dengan bantuan
software Maxima. Software Maxima otomatis sudah terpasang di komputer Anda ketika
Anda memasang EMT. Meskipun demikian, Anda dapat juga memasang software Maxima
tersendiri (yang terpisah dengan instalasi Maxima di EMT).


Pengguna Maxima yang sudah mahir harus memperhatikan bahwa terdapat sedikit
perbedaan dalam sintaks antara sintaks asli Maxima dan sintaks ekspresi simbolik
di EMT.


Untuk melakukan perhitungan matematika simbolis di EMT, awali perintah Maxima
dengan tanda "&amp;". Setiap ekspresi yang dimulai dengan "&amp;" adalah ekspresi
simbolis dan dikerjakan oleh Maxima.


\>&(a+b)^2


    
                                          2
                                   (b + a)
    

\>&expand((a+b)^2), &factor(x^2+5\*x+6)


    
                                2            2
                               b  + 2 a b + a
    
    
                               (x + 2) (x + 3)
    

\>&solve(a\*x^2+b\*x+c,x) // rumus abc


    
                         2                         2
                 - sqrt(b  - 4 a c) - b      sqrt(b  - 4 a c) - b
            [x = ----------------------, x = --------------------]
                          2 a                        2 a
    

\>&(a^2-b^2)/(a+b), &ratsimp(%) // ratsimp menyederhanakan bentuk pecahan


    
                                    2    2
                                   a  - b
                                   -------
                                    b + a
    
    
                                    a - b
    

\>10! // nilai faktorial (modus EMT)


    3628800

\>&10! //nilai faktorial (simbolik dengan Maxima)


    
                                   3628800
    

Untuk menggunakan perintah Maxima secara langsung (seperti perintah pada layar
Maxima) awali perintahnya dengan tanda "::" pada baris perintah EMT. Sintaks
Maxima disesuaikan dengan sintaks EMT (disebut "modus kompatibilitas").


\>factor(1000) // mencari semua faktor 1000 (EMT)


    [2,  2,  2,  5,  5,  5]

\>:: factor(1000) // faktorisasi prima 1000 (dengan Maxima) 


    
                                     3  3
                                    2  5
    

\>:: factor(20!)


    
                            18  8  4  2
                           2   3  5  7  11 13 17 19
    

Jika Anda sudah mahir menggunakan Maxima, Anda dapat menggunakan sintaks asli
perintah Maxima dengan menggunakan tanda ":::" untuk mengawali setiap perintah
Maxima di EMT. Perhatikan, harus ada spasi antara ":::" dan perintahnya.


\>::: binomial(5,2); // nilai C(5,2)


    
                                      10
    

\>::: binomial(m,4); // C(m,4)=m!/(4!(m-4)!)


    
                          (m - 3) (m - 2) (m - 1) m
                          -------------------------
                                     24
    

\>::: trigexpand(cos(x+y)); // rumus cos(x+y)=cos(x) cos(y)-sin(x)sin(y) 


    
                        cos(x) cos(y) - sin(x) sin(y)
    

\>::: trigexpand(sin(x+y));


    
                        cos(x) sin(y) + sin(x) cos(y)
    

\>::: trigsimp(((1-sin(x)^2)\*cos(x))/cos(x)^2+tan(x)\*sec(x)^2) //menyederhanakan fungsi trigonometri


    
                                           4
                               sin(x) + cos (x)
                               ----------------
                                      3
                                   cos (x)
    

Untuk menyimpan ekspresi simbolik ke dalam suatu variabel digunakan tanda "&amp;=".


\>p1 &= (x^3+1)/(x+1)


    
                                     3
                                    x  + 1
                                    ------
                                    x + 1
    

\>&ratsimp(p1)


    
                                   2
                                  x  - x + 1
    

Untuk mensubstitusikan suatu nilai ke dalam variabel dapat digunakan perintah
"with".


\>&p1 with x=3 // (3^3+1)/(3+1)


    
                                      7
    

\>&p1 with x=a+b, &ratsimp(%) //substitusi dengan variabel baru


    
                                        3
                                 (b + a)  + 1
                                 ------------
                                  b + a + 1
    
    
                         2                  2
                        b  + (2 a - 1) b + a  - a + 1
    

\>&diff(p1,x) //turunan p1 terhadap x


    
                                  2      3
                               3 x      x  + 1
                               ----- - --------
                               x + 1          2
                                       (x + 1)
    

\>&integrate(p1,x) // integral p1 terhadap x


    
                                 3      2
                              2 x  - 3 x  + 6 x
                              -----------------
                                      6
    

# Tampilan Matematika Simbolik dengan LaTeX

Anda dapat menampilkan hasil perhitunagn simbolik secara lebih bagus
menggunakan LaTeX. Untuk melakukan hal ini, tambahkan tanda dolar ($) di depan
tanda &amp; pada setiap perintah Maxima.


Perhatikan, hal ini hanya dapat menghasilkan tampilan yang diinginkan apabila
komputer Anda sudah terpasang software LaTeX.


\>$&(a+b)^2


$$\left(b+a\right)^2$$\>$&expand((a+b)^2), $&factor(x^2+5\*x+6)


$$b^2+2\,a\,b+a^2$$$$\left(x+2\right)\,\left(x+3\right)$$\>$&solve(a\*x^2+b\*x+c,x) // rumus abc


$$\left[ x=\frac{-\sqrt{b^2-4\,a\,c}-b}{2\,a} , x=\frac{\sqrt{b^2-4\,
 a\,c}-b}{2\,a} \right] $$\>$&(a^2-b^2)/(a+b), $&ratsimp(%)


$$\frac{a^2-b^2}{b+a}$$$$a-b$$# Selamat Belajar dan Berlatih!

Baik, itulah sekilas pengantar penggunaan software EMT. Masih banyak kemampuan
EMT yang akan Anda pelajari dan praktikkan.


Sebagai latihan untuk memperlancar penggunaan perintah-perintah EMT yang sudah
dijelaskan di atas, silakan Anda lakukan hal-hal sebagai berikut.


* 
Carilah soal-soal matematika dari buku-buku Matematika.

* 
Tambahkan beberapa baris perintah EMT pada notebook ini.

* 
Selesaikan soal-soal matematika tersebut dengan menggunakan EMT.
* Pilih soal-soal yang sesuai dengan perintah-perintah yang sudah dijelaskan dan
* dicontohkan di atas.


# Eksplorasi Mandiri: Latihan dan Perintah Tambahan

Bagian ini berisi latihan dari tutorial di atas dan perintah-perintah
tambahan. Letakkan kursor pada baris perintah (yang diawali tanda &gt;) lalu
tekan [Enter] untuk menjalankannya. Hasilnya akan muncul di bawah baris
perintah.


## Latihan 1: Kalkulator dan Variabel

\>a=7.5; b=3.2; a\*b, a/b, a^b


    24
    2.34375
    631.242226296

\>sqrt(2)\*sqrt(8)


    4

\>2^(2^3), (2^2)^3 // pangkat bersusun: tanda kurung menentukan hasil


    256
    64

\>R=10; pi\*R^2, 2\*pi\*R // luas dan keliling lingkaran jari-jari 10


    314.159265359
    62.8318530718

\>t=0.5; (1+t)^2, %-1 // % = hasil sebelumnya


    2.25
    1.25

\>sin(30°), cos(60°), tan(45°)


    0.5
    0.5
    1

\>deg(arctan(1)) // 45 derajat


    45

\>log(E^3), exp(1) // log = logaritma natural


    3
    2.71828182846

\>sqrt(5)\*sqrt(5), 10!, 5!/(3!\*2!)


    5
    3628800
    10

## Latihan 2: Fungsi Matematika

\>abs(-7.25), floor(3.7), ceil(3.2), round(2.5678,2)


    7.25
    3
    4
    2.57

\>max([3,9,2]), min([3,9,2]), sum([3,9,2])


    9
    2
    14

\>sinh(1), cosh(1), tanh(1)


    1.17520119364
    1.54308063482
    Function tanh not found.
    Try list ... to find functions!
    Error in:
    sinh(1), cosh(1), tanh(1) ...
                             ^

\>arcsin(0.5), deg(arcsin(0.5))


    0.523598775598
    30

\>exp(2), 2^10, 10^-3


    7.38905609893
    1024
    0.001

## Latihan 3: Satuan

\>1miles // 1 mil dalam meter


    1609.344

\>5km -\> miles


    3.10685596119

\>26.2miles -\> " km"


    42.1648128 km

\>1ft -\> " cm"


    30.48 cm

\>2hours -\> " minutes"


    120 minutes

\>4inch -\> " mm"


    101.6 mm

\>listvar km$


    km$                 1000

## Latihan 4: Format Tampilan

\>short pi, long pi, longest pi, shortest pi


    3.1416
    3.14159265359
          3.141592653589793 
       3.1 

\>fraction 0.375, fraction 1/3+1/6


    3/8
    1/2

\>longestformat; sqrt(2), defformat; sqrt(2)


    1.414213562373095
    1.41421356237

## Latihan 5: Perintah Multibaris

Menyelesaikan x^2-5x+6=0 secara manual. Tanda ... di akhir baris menyambung
perintah ke baris berikutnya.


\>a=1; b=-5; c=6; ...  
\>   Dis=sqrt(b^2-4\*a\*c); ...  
\>   (-b+Dis)/(2\*a), ...  
\>   (-b-Dis)/(2\*a)


    3
    2

\>listvar


    z                   2+3i
    p1                  (x^3+1)/(x+1)
    A                   Type: Real Matrix (3x3)
    r                   1.25
    v                   Type: Real Matrix (1x6)
    c                   6
    w                   Type: Real Matrix (1x11)
    a                   1
    b                   -5
    R                   10
    t                   0.5
    Dis                 1

\>remvalue a,b,c,Dis


## Latihan 6: Vektor dan Matriks

\>v=[2,4,6,8]; w=1:4; v+w, v\*w, sum(v), mean(v)


    [3,  6,  9,  12]
    [2,  8,  18,  32]
    20
    5

\>x=0:0.25:1; x^2


    [0,  0.0625,  0.25,  0.5625,  1]

\>A=[1,2;3,4]; B=[0,1;1,0];

\>A+B, A.B, A', det(A)


                1             3 
                4             4 
                2             1 
                4             3 
                1             3 
                2             4 
    -2

\>inv(A), fracprint(inv(A));


               -2             1 
              1.5          -0.5 
           -2         1 
          3/2      -1/2 

\>A.inv(A) // hasilnya matriks identitas


                1             0 
                0             1 

\>intrandom(5,10) // 5 bilangan acak bulat antara 1 dan 10


    [5,  7,  7,  10,  2]

\>remvalue x,v,w,A,B // hapus variabel agar tidak mengganggu bagian simbolik


## Latihan 7: Bilangan Kompleks

\>z1=3+4\*I; z2=1-2\*I;

\>z1+z2, z1\*z2, z1/z2


    4+2i
    11-2i
    -1+2i

\>abs(z1), conj(z1), re(z1), im(z1)


    5
    3-4i
    3
    4

\>arg(z1), deg(arg(z1))


    0.927295218002
    53.1301023542

\>sqrt(complex(-4))


    0+2i

\>I^2


    -1+0i 

## Latihan 8: Matematika Simbolik (Maxima)

\>&expand((x+2)^3), &factor(x^3-8)


    
                              3      2
                             x  + 6 x  + 12 x + 8
    
    
                                      2
                            (x - 2) (x  + 2 x + 4)
    

\>&solve(x^2-5\*x+6,x)


    
                                [x = 3, x = 2]
    

\>&solve([x+y=5,x-y=1],[x,y])


    
                               [[x = 3, y = 2]]
    

\>&diff(sin(x)\*x^2,x)


    
                                          2
                            2 x sin(x) + x  cos(x)
    

\>&integrate(x\*exp(x),x)


    
                                           x
                                  (x - 1) E
    

\>&integrate(x^2,x,0,3)


    
                                      9
    

\>&limit(sin(x)/x,x,0)


    
                                      1
    

\>&taylor(exp(x),x,0,4)


    
                              4    3    2
                             x    x    x
                             -- + -- + -- + x + 1
                             24   6    2
    

\>p2 &= (x^2-4)/(x-2); &ratsimp(p2), &p2 with x=5


    
                                    x + 2
    
    
                                      7
    

\>:: factor(360)


    
                                    3  2
                                   2  3  5
    

\>::: binomial(6,3);


    
                                      20
    

\>::: trigexpand(cos(2\*x));


    
                                 2         2
                              cos (x) - sin (x)
    

## Latihan 9: Tampilan LaTeX

Bagian ini hanya tampil bagus jika LaTeX terpasang di komputer Anda.


\>$&expand((x+2)^3)


$$x^3+6\,x^2+12\,x+8$$\>$&integrate(x\*exp(x),x)


$$\left(x-1\right)\,e^{x}$$\>$&solve(x^2-5\*x+6,x)


$$\left[ x=3 , x=2 \right] $$\>$&diff(sin(x)\*x^2,x)


$$2\,x\,\sin x+x^2\,\cos x$$# Eksplorasi Panduan EMT dan Contoh Bawaan

Contoh-contoh berikut dipelajari dari buku panduan Euler Math Toolbox - An
Introduction (R. Grothmann) dan tutorial bawaan EMT.


## Contoh Numerik

\>fracprint(1+1/2+1/3+1/4)


    25/12

\>sum(1/(1:1000)) // jumlah deret harmonik 1000 suku


    7.48547086055

\>&sin(pi/4) // hasil eksak oleh Maxima


    
                                      1
                                   -------
                                   sqrt(2)
    

\>a=12.5°; d=100; (d/2)/tan(a/2) // jarak bola dengan diameter sudut 12.5 derajat


    456.54674095

\>n=1:10


    [1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

\>n^2


    [1,  4,  9,  16,  25,  36,  49,  64,  81,  100]

\>sum(0.5^n/n^2)


    0.582233518878

## Fungsi dan Grafik

\>function map f(x) := sum(x^(1:20)/(1:20)^2)

\>f(0:0.1:1)


    [0,  0.102618,  0.211004,  0.32613,  0.449283,  0.582241,  0.727586,
    0.889374,  1.07472,  1.29823,  1.59616]

\>plot2d("f",-1.5,1.5):


![images/TugasAplikom2Alvina25030630110-011.png](images/TugasAplikom2Alvina25030630110-011.png)

\>integrate("f",0,1)


    0.643782291532

\>solve("f",1,y=1), f(%) // menyelesaikan f(x)=1


    0.761556096695
    1

\>plot2d("x^3-x",-1,1):


![images/TugasAplikom2Alvina25030630110-012.png](images/TugasAplikom2Alvina25030630110-012.png)

\>plot2d("sin(x)",0,2pi); plot2d("cos(x)",\>add):


![images/TugasAplikom2Alvina25030630110-013.png](images/TugasAplikom2Alvina25030630110-013.png)

## Variabel Numerik dan Simbolik

\>a := 2


    2

\>a &= x^2


    
                                       2
                                      x
    

\>remvalue(a)

\>& a^2\*b with [a=4,b=2]


    
                                      32
    

\>&sin(pi/6), &float(sin(pi/6))


    
                                      1
                                      -
                                      2
    
    
                                     0.5
    

## Ekspresi, Turunan, dan Integral

\>solve("cos(x)-x",1) // menyelesaikan cos(x)=x dekat 1


    0.739085133215

\>integrate("exp(-x^2)/sqrt(pi)",0,10)


    0.5

\>&diff(log(x)/x^2,x)


    
                                1    2 log(x)
                                -- - --------
                                 3       3
                                x       x
    

\>&integrate(log(x)/x^2,x,1,E)


    
                                         - 1
                                  1 - 2 E
    

\>expr &= log(x)/x;

\>&solve(diff(expr,x)=0,x) // titik ekstrem


    
                                   [x = E]
    

\>&solve(diff(expr,x,2)=0,x) // titik belok


    
                                        3/2
                                  [x = E   ]
    

\>plot2d(expr,a=0.1,b=10,c=-3,d=3):


![images/TugasAplikom2Alvina25030630110-014.png](images/TugasAplikom2Alvina25030630110-014.png)

## Mendefinisikan Fungsi

\>function g(x) := x^3-x

\>g(2), g(0:0.5:2)


    6
    [0,  -0.375,  0,  1.875,  6]

\>function h(x) &= diff(x^x,x) // fungsi simbolik


    
                                x
                               x  (log(x) + 1)
    

\>h(5)


    8154.49347636

\>&h(a)


    
                                a
                               a  (log(a) + 1)
    

## Sistem Persamaan Linear

\>&solve([a+b=4,a-2\*b=3],[a,b])


    
                                    11      1
                              [[a = --, b = -]]
                                    3       3
    

\>M=[1,2,3;4,5,6;7,8,10]; b=[1;2;3];

\>det(M)


    -3

\>x=M\\b


        -0.333333 
         0.666667 
                0 

\>M.x // memeriksa: harus sama dengan b


                1 
                2 
                3 

\>remvalue x,b,a,d // membersihkan variabel sebelum soal latihan


# Soal Latihan

Setiap soal diselesaikan dengan perintah EMT. Bandingkan hasilnya dengan
perhitungan manual.


Soal 1: Luas dan keliling lingkaran dengan r=7.


\>r=7; pi\*r^2, 2\*pi\*r


    153.938040026
    43.9822971503

Soal 2: Selesaikan 2x^2-3x-5=0.


\>&solve(2\*x^2-3\*x-5,x)


    
                                    5
                               [x = -, x = - 1]
                                    2
    

Soal 3: Faktorkan x^2-9x+20.


\>&factor(x^2-9\*x+20)


    
                               (x - 5) (x - 4)
    

Soal 4: Turunan x^2*sin(x).


\>&diff(x^2\*sin(x),x)


    
                                          2
                            2 x sin(x) + x  cos(x)
    

Soal 5: Integral sin(x) dari 0 sampai pi.


\>&integrate(sin(x),x,0,pi)


    
                                      2
    

Soal 6: Untuk M=[2,1;1,3], hitung determinan, invers, dan solusi M.x=[3;5].


\>M=[2,1;1,3]; det(M), fracprint(inv(M));


    5
          3/5      -1/5 
         -1/5       2/5 

\>fraction M\\[3;5]


          4/5 
          7/5 

Soal 7: Hitung (2+3i)(1-i) dan modulus 2+3i.


\>z=2+3\*I; z\*(1-I), abs(z)


    5+1i
    3.60555127546

Soal 8: 26.2 mil sama dengan berapa km?


\>26.2miles -\> " km"


    42.1648128 km

Soal 9: Limit sin(x)/x untuk x menuju 0.


\>&limit(sin(x)/x,x,0)


    
                                      1
    

Soal 10: Selesaikan x+2y=8 dan 3x-y=3.


\>&solve([x+2\*y=8,3\*x-y=3],[x,y])


    
                               [[x = 2, y = 3]]
    

