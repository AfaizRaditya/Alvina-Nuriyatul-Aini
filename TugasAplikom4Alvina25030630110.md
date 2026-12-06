# TugasAplikom4Alvina25030630110
Nama :Alvina Nuriyatul Aini


NIM : 25030630110


Kelas: Matematika F


# Menggambar Grafik 2D dengan EMT

Notebook ini menjelaskan tentang cara menggambar berbagai kurva dan
grafik 2D dengan software EMT. EMT menyediakan fungsi plot2d() untuk
menggambar berbagai kurva dan grafik dua dimensi (2D).


# Tujuan dan Cara Membaca Catatan Ini

Catatan ini merupakan terjemahan dan pengembangan dari notebook
EMT4Plot2D. Setiap subbab memuat (1) uraian materi atau teori singkat,
(2) perintah EMT beserta hasilnya, dan (3) penjelasan hasil. Bagian
bertanda “Soal” adalah tambahan berupa latihan menggambar kurva dari
materi Aljabar, Kalkulus, Trigonometri, dan Geometri.


* 
Baris yang diawali tanda “&gt;” adalah perintah EMT. Tekan ENTER pada
* baris tersebut untuk menjalankannya. - Baris yang diawali “$” adalah
* isi (badan) fungsi yang ditulis multibaris. - Gambar bertanda “Gambar
* … (EMT)” diambil dari keluaran EMT pada berkas PDF sumber. Gambar
* bertanda “Ilustrasi” untuk soal tambahan digambar ulang dengan
* Python/matplotlib dan dimaksudkan sebagai pembanding; hasil di EMT
* Anda dapat sedikit berbeda dalam tampilan (warna, grid, ukuran huruf).

* 
Rumus pada komentar notebook ditulis dalam format LaTeX (diawali
* “latex:”).


## Dasar-dasar Plot Terdapat fungsi-fungsi dasar untuk menggambar

plot. Ada koordinat layar, yang selalu berkisar dari 0 sampai 1024
pada setiap sumbu, terlepas dari apakah layarnya persegi atau bukan.
Ada pula koordinat plot, yang dapat diatur dengan setplot(). Pemetaan
antara kedua koordinat ini bergantung pada jendela plot yang sedang
aktif. Misalnya, shrinkwindow() bawaan menyisakan ruang untuk label
sumbu dan judul plot.


Pada contoh berikut, kita hanya menggambar beberapa garis acak dengan
berbagai warna. Untuk rincian fungsi-fungsi ini, pelajari
fungsi-fungsi inti EMT.


\>clg; // clear screen

\>window(0,0,1024,1024); // use all of the window

\>setplot(0,1,0,1); // set plot coordinates

\>hold on; // start overwrite mode

\>n=100; X=random(n,2); Y=random(n,2);  // get random points

\>colors=rgb(random(n),random(n),random(n)); // get random colors

\>loop 1 to n; color(colors[#]); plot(X[#],Y[#]); end; // plot

\>hold off; // end overwrite mode

\>insimg; // insert to notebook


![images/TugasAplikom4Alvina25030630110-001.png](images/TugasAplikom4Alvina25030630110-001.png)

\>reset;


Grafik perlu ditahan (hold on), karena perintah plot() akan menghapus jendela plot.


Untuk menghapus semua yang telah kita gambar, gunakan reset().


Untuk menampilkan gambar hasil plot di layar notebook, perintah plot2d() dapat diakhiri
dengan titik dua (:). Cara lain adalah mengakhiri perintah plot2d() dengan titik koma
(;), kemudian menggunakan perintah insimg() untuk menampilkan gambar hasil plot.


Sebagai contoh lain, kita menggambar sebuah plot sebagai sisipan (inset) di dalam plot
lain. Caranya adalah dengan mendefinisikan jendela plot yang lebih kecil. Perhatikan
bahwa jendela ini tidak menyediakan ruang untuk label sumbu di luar jendela plot,
sehingga kita perlu menambahkan margin sesuai kebutuhan. Perhatikan pula bahwa kita
menyimpan dan memulihkan jendela penuh, serta menahan (hold) plot yang sedang aktif
ketika menggambar sisipan.


\>plot2d("x^3-x");

\>xw=200; yw=100; ww=300; hw=300;

\>ow=window();

\>window(xw,yw,xw+ww,yw+hw);

\>hold on;

\>barclear(xw-50,yw-10,ww+60,ww+60);

\>plot2d("x^4-x",grid=6):


![images/TugasAplikom4Alvina25030630110-002.png](images/TugasAplikom4Alvina25030630110-002.png)

\>hold off;

\>window(ow);


Plot dengan beberapa gambar dapat dibuat dengan cara yang sama. Untuk keperluan ini
tersedia fungsi utilitas figure().


## Aspek Plot

Plot bawaan menggunakan jendela plot berbentuk persegi. Bentuk ini dapat diubah dengan
fungsi aspect(). Jangan lupa mengembalikan aspek ke semula setelahnya. Bawaan ini juga
dapat diubah melalui menu “Set Aspect” ke rasio tertentu atau ke ukuran jendela grafik
saat ini.


Perubahan juga dapat dilakukan hanya untuk satu plot. Untuk itu, ukuran area plot diubah
dan jendela diatur sedemikian rupa sehingga label masih memiliki ruang yang cukup.


\>aspect(2); // rasio panjang dan lebar 2:1

\>plot2d(["sin(x)","cos(x)"],0,2pi):


![images/TugasAplikom4Alvina25030630110-003.png](images/TugasAplikom4Alvina25030630110-003.png)

\>aspect();

\>reset;


Fungsi reset() mengembalikan semua pengaturan plot ke bawaan, termasuk rasio aspek.


# Plot 2D di EMT (Euler)

EMT (Euler Math Toolbox) dapat menggambar plot 2D, baik untuk data maupun fungsi. EMT
menggunakan fungsi plot2d, yang dapat menggambar fungsi maupun data.


Plot juga dapat dibuat di Maxima menggunakan Gnuplot, atau di Python menggunakan
Matplotlib.


EMT dapat menggambar plot 2D dari:


* 
ekspresi,

* 
fungsi, variabel, atau kurva parametrik,

* 
vektor nilai x-y,

* 
kumpulan titik pada bidang,

* 
kurva implisit dengan level atau daerah level,

* 
fungsi kompleks.


Gaya plot meliputi berbagai gaya garis dan titik, plot batang (bar), dan plot berarsir.


# Plot Ekspresi atau Variabel

## Teori: Fungsi dan Grafik Fungsi

Fungsi f dari himpunan A ke himpunan B memasangkan setiap x di A dengan tepat satu y di
B. Grafik fungsi f adalah himpunan semua titik (x, f(x)) pada bidang koordinat
Kartesius. Daerah asal (domain) adalah himpunan nilai x yang diperbolehkan, sedangkan
daerah hasil (range) adalah himpunan nilai y yang dihasilkan. Contoh: ln x hanya
terdefinisi untuk x &gt; 0 dan vx hanya untuk x = 0; EMT otomatis melewati titik yang
menghasilkan NAN.


Beberapa fungsi dasar yang sering digambar: fungsi linear y = mx + c (garis lurus dengan
gradien m), fungsi kuadrat y = ax² + bx + c (parabola dengan titik puncak di x = -b/2a),
fungsi kubik, fungsi eksponen y = a?, fungsi logaritma y = log_a x (invers dari
eksponen), serta fungsi trigonometri y = A sin(Bx + C) + D dengan amplitudo |A|, periode
2p/|B|, pergeseran fase -C/B, dan pergeseran vertikal D. Turunan f'(x0) adalah gradien
garis singgung grafik di titik x0; garis singgungnya y = f(x0) + f'(x0)(x - x0).


Pada EMT, grafik fungsi satu variabel digambar dengan plot2d("ekspresi", a, b), dengan
ekspresi ditulis dalam variabel x.


Satu ekspresi dalam “x” (misalnya “4*x^2”) atau nama sebuah fungsi (misalnya “f”)
menghasilkan grafik fungsi tersebut. Berikut contoh paling dasar, yang memakai rentang
bawaan dan mengatur rentang y secara otomatis agar sesuai dengan grafik fungsi.


Catatan: jika baris perintah diakhiri dengan titik dua “:”, plot akan disisipkan ke
jendela teks. Jika tidak, tekan TAB untuk melihat plot bila jendela plot tertutup.


\>plot2d("x^2"):


![images/TugasAplikom4Alvina25030630110-004.png](images/TugasAplikom4Alvina25030630110-004.png)

\>aspect(1.5); plot2d("x^3-x"):


![images/TugasAplikom4Alvina25030630110-005.png](images/TugasAplikom4Alvina25030630110-005.png)

\>a:=5.6; plot2d("exp(-a\*x^2)/a"); insimg(30); // menampilkan gambar hasil plot setinggi 30 baris


![images/TugasAplikom4Alvina25030630110-006.png](images/TugasAplikom4Alvina25030630110-006.png)

Dari beberapa contoh sebelumnya Anda dapat melihat bahwa aslinya gambar plot menggunakan
sumbu X dengan rentang nilai dari -2 sampai dengan 2. Untuk mengubah rentang nilai X dan
Y, Anda dapat menambahkan nilai-nilai batas X (dan Y) di belakang ekspresi yang
digambar.


Rentang plot diatur dengan parameter-parameter bernilai berikut:


* 
a,b: rentang x (bawaan -2,2)

* 
c,d: rentang y (bawaan: menyesuaikan nilai fungsi)

* 
r: alternatif berupa jari-jari (radius) di sekitar pusat plot

* 
cx,cy: koordinat pusat plot (bawaan 0,0)


\>plot2d("x^3-x",-1,2):


![images/TugasAplikom4Alvina25030630110-007.png](images/TugasAplikom4Alvina25030630110-007.png)

\>plot2d("sin(x)",-2\*pi,2\*pi): // plot sin(x) pada interval [-2pi, 2pi]


![images/TugasAplikom4Alvina25030630110-008.png](images/TugasAplikom4Alvina25030630110-008.png)

\>plot2d("cos(x)","sin(3\*x)",xmin=0,xmax=2pi):


![images/TugasAplikom4Alvina25030630110-009.png](images/TugasAplikom4Alvina25030630110-009.png)

Alternatif untuk titik dua adalah perintah insimg(lines), yang menyisipkan plot dengan
tinggi sejumlah baris teks tertentu. Pada pengaturan (options), plot dapat ditampilkan:


* 
di jendela terpisah yang ukurannya dapat diubah,

* 
di dalam jendela notebook.


Gaya yang lebih beragam dapat diperoleh dengan perintah-perintah plot khusus.


Bagaimanapun, tekan tombol Tab untuk melihat plot jika plot tersembunyi.


Untuk membagi jendela menjadi beberapa plot, gunakan perintah figure(). Pada contoh
berikut, kita menggambar x^1 sampai x^4 pada 4 bagian jendela. Perintah figure(0)
mengembalikan jendela ke bawaan.


\>reset;

\>figure(2,2); ...  
\>   for n=1 to 4; figure(n); plot2d("x^"+n); end; ...  
\>   figure(0):


![images/TugasAplikom4Alvina25030630110-010.png](images/TugasAplikom4Alvina25030630110-010.png)

Pada plot2d() tersedia berbagai gaya grid melalui grid=x. Sebagai gambaran, berbagai
gaya grid ditampilkan dalam satu gambar (lihat perintah figure() di atas). Gaya grid=0
tidak disertakan; gaya ini tidak menampilkan grid maupun bingkai.


\>figure(3,3); ...  
\>   for k=1:9; figure(k); plot2d("x^3-x",-2,1,grid=k); end; ...  
\>   figure(0):


![images/TugasAplikom4Alvina25030630110-011.png](images/TugasAplikom4Alvina25030630110-011.png)

Jika argumen plot2d() berupa sebuah ekspresi diikuti empat bilangan, keempat bilangan
itu adalah rentang x dan y untuk plot.


Sebagai alternatif, a, b, c, d dapat ditulis sebagai parameter bernilai, yaitu a=... dan
seterusnya.


Pada contoh berikut, kita mengubah gaya grid, menambahkan label, dan memakai label
vertikal untuk sumbu y.


\>aspect(1.5); plot2d("sin(x)",0,2pi,-1.2,1.2,grid=3,xl="x",yl="sin(x)"):


![images/TugasAplikom4Alvina25030630110-012.png](images/TugasAplikom4Alvina25030630110-012.png)

\>plot2d("sin(x)+cos(2\*x)",0,4pi):


![images/TugasAplikom4Alvina25030630110-013.png](images/TugasAplikom4Alvina25030630110-013.png)

Gambar yang dihasilkan dengan menyisipkan plot ke jendela teks disimpan di direktori
yang sama dengan notebook, secara bawaan pada subdirektori bernama “images”. Gambar-
gambar ini juga dipakai pada ekspor HTML.


Anda dapat menandai gambar mana pun dan menyalinnya ke clipboard dengan Ctrl-C. Anda
juga dapat mengekspor grafik saat ini melalui fungsi-fungsi pada menu File.


Fungsi atau ekspresi pada plot2d dievaluasi secara adaptif. Agar lebih cepat, matikan
plot adaptif dengan &lt;adaptive dan tentukan banyaknya subinterval dengan n=... Hal ini
hanya diperlukan pada kasus yang jarang.


\>plot2d("sign(x)\*exp(-x^2)",-1,1,<adaptive,n=10000):


![images/TugasAplikom4Alvina25030630110-014.png](images/TugasAplikom4Alvina25030630110-014.png)

\>plot2d("x^x",r=1.2,cx=1,cy=1):


![images/TugasAplikom4Alvina25030630110-015.png](images/TugasAplikom4Alvina25030630110-015.png)

Perhatikan bahwa x^x tidak terdefinisi untuk x&lt;=0. Fungsi plot2d menangkap kesalahan ini
dan mulai menggambar begitu fungsi terdefinisi. Hal ini berlaku untuk semua fungsi yang
mengembalikan NAN di luar daerah definisinya.


\>plot2d("log(x)",-0.1,2):


![images/TugasAplikom4Alvina25030630110-016.png](images/TugasAplikom4Alvina25030630110-016.png)

Parameter square=true (atau &gt;square) memilih rentang y secara otomatis sehingga jendela
plot berbentuk persegi. Perhatikan bahwa secara bawaan EMT memakai ruang persegi di
dalam jendela plot.


\>plot2d("x^3-x",\>square):


![images/TugasAplikom4Alvina25030630110-017.png](images/TugasAplikom4Alvina25030630110-017.png)

\>plot2d(''integrate("sin(x)\*exp(-x^2)",0,x)'',0,2): // plot integral


![images/TugasAplikom4Alvina25030630110-018.png](images/TugasAplikom4Alvina25030630110-018.png)

Jika memerlukan ruang lebih untuk label sumbu y, panggil shrinkwindow() dengan parameter
smaller, atau tetapkan nilai positif untuk “smaller” pada plot2d().


\>plot2d("gamma(x)",1,10,yl="y-values",smaller=6,<vertical):


![images/TugasAplikom4Alvina25030630110-019.png](images/TugasAplikom4Alvina25030630110-019.png)

Ekspresi simbolik juga dapat digunakan, karena disimpan sebagai ekspresi string biasa.


\>x=linspace(0,2pi,1000); plot2d(sin(5x),cos(7x)):


![images/TugasAplikom4Alvina25030630110-020.png](images/TugasAplikom4Alvina25030630110-020.png)

\>a:=5.6; expr &= exp(-a\*x^2)/a; // define expression

\>plot2d(expr,-2,2): // plot from -2 to 2


![images/TugasAplikom4Alvina25030630110-021.png](images/TugasAplikom4Alvina25030630110-021.png)

\>plot2d(expr,r=1,thickness=2): // plot in a square around (0,0)


![images/TugasAplikom4Alvina25030630110-022.png](images/TugasAplikom4Alvina25030630110-022.png)

\>plot2d(&diff(expr,x),\>add,style="--",color=red): // add another plot


![images/TugasAplikom4Alvina25030630110-023.png](images/TugasAplikom4Alvina25030630110-023.png)

\>plot2d(&diff(expr,x,2),a=-2,b=2,c=-2,d=1): // plot in rectangle


![images/TugasAplikom4Alvina25030630110-024.png](images/TugasAplikom4Alvina25030630110-024.png)

\>plot2d(&diff(expr,x),a=-2,b=2,\>square): // keep plot square


![images/TugasAplikom4Alvina25030630110-025.png](images/TugasAplikom4Alvina25030630110-025.png)

\>plot2d("x^2",0,1,steps=1,color=red,n=10):


![images/TugasAplikom4Alvina25030630110-026.png](images/TugasAplikom4Alvina25030630110-026.png)

\>plot2d("x^2",\>add,steps=2,color=blue,n=10):


![images/TugasAplikom4Alvina25030630110-027.png](images/TugasAplikom4Alvina25030630110-027.png)

## Latihan dan Penyelesaian: Grafik Fungsi

## Soal 1: Fungsi kuadrat

Soal: Gambarlah grafik f(x) = x² - 4x + 3 pada [-1, 5]. Tentukan titik potong dengan
sumbu dan titik puncaknya.


Penyelesaian: Faktorkan: x² - 4x + 3 = (x - 1)(x - 3), sehingga memotong sumbu x di
(1,0) dan (3,0). Titik potong sumbu y: f(0) = 3. Sumbu simetri x = -b/2a = 2, f(2) = -1,
sehingga puncak (2, -1) (minimum karena a &gt; 0).


\>plot2d("x^2-4\*x+3",-1,5,title="y=x^2-4x+3",xl="x",yl="y"); ...  
\>    plot2d([1,3,2,0],[0,0,-1,3],\>points,\>add); ...  
\>    label("(1,0)",1,0,pos="ll"); label("(3,0)",3,0,pos="lc"); ...  
\>    label("Puncak (2,-1)",2,-1,pos="lc"); label("(0,3)",0,3,pos="cl"):


![images/TugasAplikom4Alvina25030630110-028.png](images/TugasAplikom4Alvina25030630110-028.png)

Penjelasan hasil: Kurva berbentuk parabola terbuka ke atas. Empat titik yang ditandai
(dua akar, puncak, dan titik potong sumbu y) sesuai dengan hasil perhitungan. Puncak
adalah titik terendah grafik.


## Soal 2: Garis singgung

Soal: Gambarlah grafik f(x) = x³ - 3x beserta garis singgungnya di titik x = 2.


Penyelesaian: f(2) = 8 - 6 = 2 dan f'(2) = 12 - 3 = 9, sehingga garis singgung y - 2 =
9(x - 2) atau y = 9x - 16.


\>plot2d("x^3-3\*x",-2.5,2.5); ...  
\>    plot2d("9\*x-16",\>add,color=red,style="--"); ...  
\>    plot2d(2,2,\>points,\>add); ...  
\>    labelbox(["f(x)","garis singgung"],["-","--"],[black,red]):


![images/TugasAplikom4Alvina25030630110-029.png](images/TugasAplikom4Alvina25030630110-029.png)

Penjelasan hasil: Garis putus-putus merah menyentuh kurva hanya di titik (2,2) dan
kemiringannya sama dengan kemiringan kurva di titik itu (9). Bagian garis yang keluar
dari rentang y otomatis terpotong.


## Soal 3: Amplitudo, periode, dan pergeseran fase

Soal: Bandingkan grafik y = 2 sin 3x dengan y = sin x pada [0, 2p]. Kemudian bandingkan
y = sin x, y = sin(x - p/3), dan y = sin x + 1.


Penyelesaian: y = 2 sin 3x memiliki amplitudo 2 dan periode 2p/3 sehingga terdapat tiga
gelombang pada [0, 2p]. y = sin(x - p/3) adalah sin x yang bergeser p/3 ke kanan; y =
sin x + 1 bergeser 1 satuan ke atas.


\>aspect(1.5); ...  
\>    plot2d(["2\*sin(3\*x)","sin(x)"],0,2pi,color=[red,blue],style=["-","--"]); ...  
\>    labelbox(["2sin(3x)","sin(x)"],styles=["-","--"],colors=[red,blue]):


![images/TugasAplikom4Alvina25030630110-030.png](images/TugasAplikom4Alvina25030630110-030.png)

\>plot2d(["sin(x)","sin(x-pi/3)","sin(x)+1"],0,2pi,color=[black,red,blue]):


![images/TugasAplikom4Alvina25030630110-031.png](images/TugasAplikom4Alvina25030630110-031.png)

\>aspect();


Penjelasan hasil: Pada gambar pertama kurva merah naik-turun tiga kali lebih cepat dan
dua kali lebih tinggi daripada kurva biru. Pada gambar kedua, kurva merah identik dengan
hitam tetapi tergeser ke kanan, sedangkan kurva biru identik dengan hitam tetapi
tergeser ke atas.


## Soal 4: Fungsi eksponen dan logaritma (invers)

Soal: Gambarlah y = 2? dan inversnya y = ²log x bersama garis y = x.


Penyelesaian: Karena EMT hanya menyediakan log(x) (logaritma natural), digunakan log2 x
= ln x / ln 2. Grafik fungsi dan inversnya simetris terhadap garis y = x.


\>plot2d(["2^x","log(x)/log(2)","x"],a=-3,b=5,c=-3,d=5, ...  
\>     color=[blue,red,black],style=["-","-","--"]);

\>labelbox(["2^x","log2(x)","y=x"],styles=["-","-","--"],colors=[blue,red,black]):


![images/TugasAplikom4Alvina25030630110-032.png](images/TugasAplikom4Alvina25030630110-032.png)

Penjelasan hasil: Kurva biru dan merah merupakan cerminan satu sama lain terhadap garis
putus-putus y = x. Eksponen melalui (0,1) dan logaritma melalui (1,0); logaritma tidak
terdefinisi untuk x = 0 sehingga kurva merah mulai dari x &gt; 0.


# Fungsi dengan Satu Parameter

Fungsi plot terpenting untuk plot bidang adalah plot2d(). Fungsi ini diimplementasikan
dalam bahasa Euler pada berkas “plot.e”, yang dimuat saat program dimulai.


Berikut beberapa contoh dengan fungsi. Seperti biasa di EMT, untuk fungsi yang bekerja
pada fungsi atau ekspresi lain, Anda dapat memberikan parameter tambahan (selain x) yang
bukan variabel global kepada fungsi tersebut melalui parameter titik koma atau koleksi
pemanggilan (call collection).


\>function f(x,a) := x^2/a+a\*x^2-x; // define a function

\>a=0.3; plot2d("f",0,1;a): // plot with a=0.3


![images/TugasAplikom4Alvina25030630110-033.png](images/TugasAplikom4Alvina25030630110-033.png)

\>plot2d("f",0,1;0.4): // plot with a=0.4


![images/TugasAplikom4Alvina25030630110-034.png](images/TugasAplikom4Alvina25030630110-034.png)

\>plot2d({{"f",0.2}},0,1): // plot with a=0.2


![images/TugasAplikom4Alvina25030630110-035.png](images/TugasAplikom4Alvina25030630110-035.png)

\>plot2d({{"f(x,b)",b=0.1}},0,1): // plot with 0.1


![images/TugasAplikom4Alvina25030630110-036.png](images/TugasAplikom4Alvina25030630110-036.png)

\>function f(x) := x^3-x; ...  
\>   plot2d("f",r=1):


![images/TugasAplikom4Alvina25030630110-037.png](images/TugasAplikom4Alvina25030630110-037.png)

Berikut ringkasan jenis fungsi yang diterima oleh plot2d():


* 
ekspresi atau ekspresi simbolik dalam x

* 
fungsi atau fungsi simbolik dengan nama berupa string “f”

* 
fungsi simbolik cukup dengan nama f


Fungsi plot2d() juga menerima fungsi simbolik. Untuk fungsi simbolik, cukup menuliskan
namanya.


\>function f(x) &= diff(x^x,x)


    
                                x
                               x  (log(x) + 1)
    

\>plot2d(f,0,2):


![images/TugasAplikom4Alvina25030630110-038.png](images/TugasAplikom4Alvina25030630110-038.png)

Tentu saja, untuk ekspresi atau ekspresi simbolik, nama variabelnya saja sudah cukup
untuk menggambarnya.


\>expr &= sin(x)\*exp(-x)


    
                                  - x
                                 E    sin(x)
    

\>plot2d(expr,0,3pi):


![images/TugasAplikom4Alvina25030630110-039.png](images/TugasAplikom4Alvina25030630110-039.png)

\>function f(x) &= x^x;

\>plot2d(f,r=1,cx=1,cy=1,color=blue,thickness=2);

\>plot2d(&diff(f(x),x),\>add,color=red,style="-.-"):


![images/TugasAplikom4Alvina25030630110-040.png](images/TugasAplikom4Alvina25030630110-040.png)

Untuk gaya garis tersedia berbagai pilihan:


* 
style="...": pilih dari "-", "--", "-.", ".", ".-.", "-.-".

* 
color: lihat penjelasan warna di bawah.

* 
thickness: ketebalan garis, bawaan 1.


Warna dapat dipilih dari warna bawaan atau sebagai warna RGB:


* 
0..15: indeks warna bawaan.

* 
konstanta warna: white, black, red, green, blue, cyan, olive, lightgray, gray, darkgray, orange, lightgreen, turquoise, lightblue, lightorange, yellow

* 
rgb(red,green,blue): parameter berupa bilangan real pada [0,1].


\>plot2d("exp(-x^2)",r=2,color=red,thickness=3,style="--"):


![images/TugasAplikom4Alvina25030630110-041.png](images/TugasAplikom4Alvina25030630110-041.png)

Berikut tampilan warna-warna bawaan EMT.


\>aspect(2); columnsplot(ones(1,16),lab=0:15,grid=0,color=0:15):


![images/TugasAplikom4Alvina25030630110-042.png](images/TugasAplikom4Alvina25030630110-042.png)

Namun Anda dapat menggunakan warna apa saja.


\>columnsplot(ones(1,16),grid=0,color=rgb(0,0,linspace(0,1,15))):


![images/TugasAplikom4Alvina25030630110-043.png](images/TugasAplikom4Alvina25030630110-043.png)

# Menggambar Beberapa Kurva pada bidang koordinat yang sama

Menggambar lebih dari satu fungsi (beberapa fungsi) dalam satu jendela dapat dilakukan
dengan beberapa cara. Salah satunya adalah memakai &gt;add pada beberapa pemanggilan
plot2d, kecuali pemanggilan pertama. Fitur ini sudah kita gunakan pada contoh-contoh di
atas.


\>aspect(); plot2d("cos(x)",r=2,grid=6); plot2d("x",style=".",\>add):


![images/TugasAplikom4Alvina25030630110-044.png](images/TugasAplikom4Alvina25030630110-044.png)

\>aspect(1.5); plot2d("sin(x)",0,2pi); plot2d("cos(x)",color=blue,style="--",\>add):


![images/TugasAplikom4Alvina25030630110-045.png](images/TugasAplikom4Alvina25030630110-045.png)

Salah satu kegunaan &gt;add adalah untuk menambahkan titik pada kurva.


\>plot2d("sin(x)",0,pi); plot2d(2,sin(2),\>points,\>add):


![images/TugasAplikom4Alvina25030630110-046.png](images/TugasAplikom4Alvina25030630110-046.png)

Kita menambahkan titik potong dengan sebuah label (pada posisi “cl”, yaitu center
left/tengah-kiri), lalu menyisipkan hasilnya ke notebook. Kita juga menambahkan judul
pada plot.


\>plot2d(["cos(x)","x"],r=1.1,cx=0.5,cy=0.5, ...  
\>     color=[black,blue],style=["-","."], ...  
\>     grid=1);

\>x0=solve("cos(x)-x",1);  ...  
\>     plot2d(x0,x0,\>points,\>add,title="Intersection Demo");  ...  
\>     label("cos(x) = x",x0,x0,pos="cl",offset=20):


![images/TugasAplikom4Alvina25030630110-047.png](images/TugasAplikom4Alvina25030630110-047.png)

Pada demo berikut, kita menggambar fungsi sinc(x)=sin(x)/x beserta ekspansi Taylor ke-8
dan ke-16. Ekspansi ini dihitung dengan Maxima melalui ekspresi simbolik. Plot dibuat
dengan perintah multi-baris yang berisi tiga pemanggilan plot2d(). Pemanggilan kedua dan
ketiga memakai flag &gt;add, sehingga plot memakai rentang sebelumnya. Kita juga
menambahkan kotak label yang menjelaskan fungsi-fungsi tersebut.


\>$taylor(sin(x)/x,x,0,4)


$$\frac{x^4}{120}-\frac{x^2}{6}+1$$\>plot2d("sinc(x)",0,4pi,color=green,thickness=2); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,8),\>add,color=blue,style="--"); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,16),\>add,color=red,style="-.-"); ...  
\>     labelbox(["sinc","T8","T16"],styles=["-","--","-.-"], ...  
\>       colors=[black,blue,red]):


![images/TugasAplikom4Alvina25030630110-049.png](images/TugasAplikom4Alvina25030630110-049.png)

Pada contoh berikut, kita membangkitkan polinomial Bernstein.


\>plot2d("(1-x)^10",0,1); // plot first function

\>for i=1 to 10; plot2d("bin(10,i)\*x^i\*(1-x)^(10-i)",\>add); end;

\>insimg;


![images/TugasAplikom4Alvina25030630110-050.png](images/TugasAplikom4Alvina25030630110-050.png)

Metode kedua adalah memakai pasangan matriks nilai-x dan matriks nilai-y yang berukuran
sama. Kita membangkitkan matriks nilai dengan satu polinomial Bernstein pada setiap
barisnya, dengan memakai vektor kolom k. Lihat pengantar bahasa matriks untuk rincian
lebih lanjut.


\>x=linspace(0,1,500);

\>n=10; k=(0:n)'; // n is row vector, k is column vector

\>y=bin(n,k)\*x^k\*(1-x)^(n-k); // y is a matrix then

\>plot2d(x,y):


![images/TugasAplikom4Alvina25030630110-051.png](images/TugasAplikom4Alvina25030630110-051.png)

Perhatikan bahwa parameter warna dapat berupa vektor. Setiap warna kemudian dipakai
untuk setiap baris matriks.


\>x=linspace(0,1,200); y=x^(1:10)'; plot2d(x,y,color=1:10):


![images/TugasAplikom4Alvina25030630110-052.png](images/TugasAplikom4Alvina25030630110-052.png)

Metode lain adalah memakai vektor ekspresi (string). Anda dapat memakai larik warna,
larik gaya, dan larik ketebalan dengan panjang yang sama.


\>plot2d(["sin(x)","cos(x)"],0,2pi,color=4:5): 


![images/TugasAplikom4Alvina25030630110-053.png](images/TugasAplikom4Alvina25030630110-053.png)

\>plot2d(["sin(x)","cos(x)"],0,2pi): // plot vector of expressions


![images/TugasAplikom4Alvina25030630110-054.png](images/TugasAplikom4Alvina25030630110-054.png)

Vektor semacam itu dapat diperoleh dari Maxima dengan makelist() dan mxm2str().


\>v &= makelist(binomial(10,i)\*x^i\*(1-x)^(10-i),i,0,10) // make list


    
                   10            9              8  2             7  3
           [(1 - x)  , 10 (1 - x)  x, 45 (1 - x)  x , 120 (1 - x)  x , 
               6  4             5  5             4  6             3  7
    210 (1 - x)  x , 252 (1 - x)  x , 210 (1 - x)  x , 120 (1 - x)  x , 
              2  8              9   10
    45 (1 - x)  x , 10 (1 - x) x , x  ]
    

\>mxm2str(v) // get a vector of strings from the symbolic vector


    (1-x)^10
    10*(1-x)^9*x
    45*(1-x)^8*x^2
    120*(1-x)^7*x^3
    210*(1-x)^6*x^4
    252*(1-x)^5*x^5
    210*(1-x)^4*x^6
    120*(1-x)^3*x^7
    45*(1-x)^2*x^8
    10*(1-x)*x^9
    x^10

\>plot2d(mxm2str(v),0,1): // plot functions


![images/TugasAplikom4Alvina25030630110-055.png](images/TugasAplikom4Alvina25030630110-055.png)

Alternatif lain adalah memakai bahasa matriks EMT. Jika sebuah ekspresi menghasilkan
matriks fungsi, dengan satu fungsi pada setiap baris, semua fungsi tersebut akan
digambar dalam satu plot. Untuk itu, gunakan vektor parameter berbentuk vektor kolom.
Jika larik warna ditambahkan, warna itu dipakai untuk setiap baris plot.


\>n=(1:10)'; plot2d("x^n",0,1,color=1:10):


![images/TugasAplikom4Alvina25030630110-056.png](images/TugasAplikom4Alvina25030630110-056.png)

Ekspresi dan fungsi satu baris dapat “melihat” variabel global. Jika variabel global
tidak dapat dipakai, gunakan fungsi dengan parameter tambahan dan teruskan parameter itu
sebagai parameter titik koma. Perhatikan: letakkan semua parameter bernilai di bagian
akhir perintah plot2d. Pada contoh berikut kita meneruskan a=5 ke fungsi f, yang kita
gambar dari -10 sampai 10.


\>function f(x,a) := 1/a\*exp(-x^2/a); ...  
\>   plot2d("f",-10,10;5,thickness=2,title="a=5"):


![images/TugasAplikom4Alvina25030630110-057.png](images/TugasAplikom4Alvina25030630110-057.png)

Alternatif lain, gunakan koleksi (collection) berisi nama fungsi dan semua parameter
tambahan. Daftar khusus ini disebut call collection, dan itulah cara yang dianjurkan
untuk meneruskan argumen ke sebuah fungsi yang sendiri dipakai sebagai argumen fungsi
lain. Pada contoh berikut, kita memakai loop untuk menggambar beberapa fungsi (lihat
tutorial pemrograman tentang loop).


\>plot2d({{"f",1}},-10,10); ...  
\>   for a=2:10; plot2d({{"f",a}},\>add); end:


![images/TugasAplikom4Alvina25030630110-058.png](images/TugasAplikom4Alvina25030630110-058.png)

Hasil yang sama dapat dicapai dengan bahasa matriks EMT. Setiap baris matriks f(x,a)
adalah satu fungsi. Kita juga dapat menetapkan warna untuk setiap baris matriks. Klik
dua kali fungsi getspectral() untuk melihat penjelasannya.


\>x=-10:0.01:10; a=(1:10)'; plot2d(x,f(x,a),color=getspectral(a/10)):


![images/TugasAplikom4Alvina25030630110-059.png](images/TugasAplikom4Alvina25030630110-059.png)

## Label Teks

Dekorasi sederhana dapat berupa:


* 
judul dengan title="..."

* 
label sumbu x dan y dengan xl="...", yl="..."

* 
label teks lain dengan label("...",x,y)


Perintah label menuliskan teks pada plot yang sedang aktif di koordinat plot (x,y).
Perintah ini dapat menerima argumen posisi.


\>plot2d("x^3-x",-1,2,title="y=x^3-x",yl="y",xl="x"):


![images/TugasAplikom4Alvina25030630110-060.png](images/TugasAplikom4Alvina25030630110-060.png)

\>expr := "log(x)/x"; ...  
\>     plot2d(expr,0.5,5,title="y="+expr,xl="x",yl="y"); ...  
\>     label("(1,0)",1,0); label("Max",E,expr(E),pos="lc"):


![images/TugasAplikom4Alvina25030630110-061.png](images/TugasAplikom4Alvina25030630110-061.png)

Tersedia juga fungsi labelbox(), yang dapat menampilkan fungsi-fungsi beserta teks
keterangannya. Fungsi ini menerima vektor string dan warna, satu elemen untuk setiap
fungsi.


\>function f(x) &= x^2\*exp(-x^2);  ...  
\>   plot2d(&f(x),a=-3,b=3,c=-1,d=1);  ...  
\>   plot2d(&diff(f(x),x),\>add,color=blue,style="--"); ...  
\>   labelbox(["function","derivative"],styles=["-","--"], ...  
\>      colors=[black,blue],w=0.4):


![images/TugasAplikom4Alvina25030630110-062.png](images/TugasAplikom4Alvina25030630110-062.png)

Secara bawaan kotak ditempatkan di kanan atas, tetapi &gt;left menempatkannya di kiri atas.
Kotak dapat dipindahkan ke posisi mana pun. Posisi jangkar adalah sudut kanan atas
kotak, dan angka-angkanya merupakan pecahan dari ukuran jendela grafik. Lebarnya
ditentukan otomatis. Untuk plot titik, kotak label juga dapat dipakai: tambahkan
parameter &gt;points, atau vektor flag, satu untuk setiap label. Pada contoh berikut hanya
ada satu fungsi, sehingga kita dapat memakai string biasa sebagai pengganti vektor
string. Warna teks diatur ke hitam.


\>n=10; plot2d(0:n,bin(n,0:n),\>addpoints); ...  
\>   labelbox("Binomials",styles="[]",\>points,x=0.1,y=0.1, ...  
\>   tcolor=black,\>left):


![images/TugasAplikom4Alvina25030630110-063.png](images/TugasAplikom4Alvina25030630110-063.png)

Gaya plot ini juga tersedia pada statplot(). Seperti pada plot2d(), warna dapat
ditetapkan untuk setiap baris plot. Ada lebih banyak plot khusus untuk keperluan
statistik (lihat tutorial statistik).


\>statplot(1:10,random(2,10),color=[red,blue]):


![images/TugasAplikom4Alvina25030630110-064.png](images/TugasAplikom4Alvina25030630110-064.png)

Fitur serupa adalah fungsi textbox().


Lebar kotak secara bawaan adalah lebar maksimum baris teks, tetapi dapat diatur sendiri
oleh pengguna.


\>function f(x) &= exp(-x)\*sin(2\*pi\*x); ...  
\>   plot2d("f(x)",0,2pi); ...  
\>   textbox(latex("\\text{Example of a damped oscillation}\\ f(x)=e^{-x}sin(2\\pi x)"),w=0.85):


![images/TugasAplikom4Alvina25030630110-065.png](images/TugasAplikom4Alvina25030630110-065.png)

Label teks, judul, kotak label, dan teks lainnya dapat memuat string Unicode (lihat
sintaks EMT untuk informasi lebih lanjut tentang string Unicode).


\>plot2d("x^3-x",title=u"x &rarr; x&sup3; - x"):


![images/TugasAplikom4Alvina25030630110-066.png](images/TugasAplikom4Alvina25030630110-066.png)

Label pada sumbu x dan y dapat dibuat vertikal, demikian pula sumbunya.


\>plot2d("sinc(x)",0,2pi,xl="x",yl=u"x &rarr; sinc(x)",\>vertical):


![images/TugasAplikom4Alvina25030630110-067.png](images/TugasAplikom4Alvina25030630110-067.png)

## LaTeX

Anda juga dapat menggambar rumus LaTeX jika sistem LaTeX telah terpasang (MiKTeX
direkomendasikan). Lokasi program “latex” dan “dvipng” harus ada pada path sistem, atau
LaTeX harus diatur pada menu options.


Perhatikan bahwa pemrosesan LaTeX lambat. Jika ingin memakai LaTeX pada plot beranimasi,
panggil latex() satu kali sebelum loop dan gunakan hasilnya (sebuah gambar dalam matriks
RGB).


Pada plot berikut, LaTeX dipakai untuk label sumbu x dan y, sebuah label, kotak label,
dan judul plot.


\>plot2d("exp(-x)\*sin(x)/x",a=0,b=2pi,c=0,d=1,grid=6,color=blue, ...  
\>     title=latex("\\text{Function $\\Phi$}"), ...  
\>     xl=latex("\\phi"),yl=latex("\\Phi(\\phi)")); ...  
\>   textbox( ...  
\>     latex("\\Phi(\\phi) = e^{-\\phi} \\frac{\\sin(\\phi)}{\\phi}"),x=0.8,y=0.5); ...  
\>   label(latex("\\Phi",color=blue),1,0.4):


![images/TugasAplikom4Alvina25030630110-068.png](images/TugasAplikom4Alvina25030630110-068.png)

Sering kali kita menginginkan jarak yang tidak seragam dan label teks pada sumbu x. Kita
dapat memakai xaxis() dan yaxis() seperti yang akan ditunjukkan nanti. Cara termudah
adalah membuat plot kosong dengan bingkai memakai grid=4, lalu menambahkan grid dengan
ygrid() dan xgrid(). Pada contoh berikut, tiga string LaTeX dipakai sebagai label sumbu
x dengan xtick().


\>plot2d("sinc(x)",0,2pi,grid=4,<ticks); ...  
\>   ygrid(-2:0.5:2,grid=6); ...  
\>   xgrid([0:2]\*pi,<ticks,grid=6);  ...  
\>   xtick([0,pi,2pi],["0","\\pi","2\\pi"],\>latex):


![images/TugasAplikom4Alvina25030630110-069.png](images/TugasAplikom4Alvina25030630110-069.png)

Tentu saja, fungsi juga dapat dipakai.


\>function map f(x) ...


    if x>0 then return x^4
    else return x^2
    endif
    endfunction
</pre>
Parameter “map” membantu agar fungsi dapat dipakai untuk vektor. Untuk plot, hal ini
sebenarnya tidak diperlukan, tetapi untuk menunjukkan manfaat vektorisasi, kita
menambahkan beberapa titik kunci pada plot di x=-1, x=0, dan x=1. Pada plot berikut kita
juga memasukkan kode LaTeX untuk dua label dan sebuah kotak teks. Tentu saja LaTeX hanya
dapat dipakai jika sudah terpasang dengan benar.


\>plot2d("f",-1,1,xl="x",yl="f(x)",grid=6);  ...  
\>   plot2d([-1,0,1],f([-1,0,1]),\>points,\>add); ...  
\>   label(latex("x^3"),0.72,f(0.72)); ...  
\>   label(latex("x^2"),-0.52,f(-0.52),pos="ll"); ...  
\>   textbox( ...  
\>     latex("f(x)=\\begin{cases} x^3 & x\>0 \\\\ x^2 & x \\le 0\\end{cases}"), ...  
\>     x=0.7,y=0.2):


![images/TugasAplikom4Alvina25030630110-070.png](images/TugasAplikom4Alvina25030630110-070.png)

## Interaksi Pengguna

Saat menggambar fungsi atau ekspresi, parameter &gt;user memungkinkan pengguna
memperbesar/memperkecil dan menggeser plot dengan tombol panah atau mouse. Pengguna
dapat:


* 
memperbesar/memperkecil dengan + atau -

* 
menggeser plot dengan tombol panah

* 
memilih jendela plot dengan mouse

* 
mengembalikan tampilan dengan spasi

* 
keluar dengan Enter (return)


Tombol spasi mengembalikan plot ke jendela plot semula. Saat menggambar data, flag &gt;user
hanya menunggu penekanan tombol.


\>plot2d({{"x^3-a\*x",a=1}},\>user,title="Press any key!"):


![images/TugasAplikom4Alvina25030630110-071.png](images/TugasAplikom4Alvina25030630110-071.png)

\>plot2d("exp(x)\*sin(x)",user=true, ...  
\>     title="+/- or cursor keys (return to exit)"):


![images/TugasAplikom4Alvina25030630110-072.png](images/TugasAplikom4Alvina25030630110-072.png)

Berikut memperagakan cara interaksi pengguna yang lebih lanjut (lihat tutorial
pemrograman untuk rinciannya).


Fungsi bawaan mousedrag() menunggu peristiwa mouse atau papan ketik. Fungsi ini
melaporkan mouse ditekan, mouse bergerak, atau mouse dilepas, serta penekanan tombol.
Fungsi dragpoints() memanfaatkannya dan memungkinkan pengguna menyeret titik mana pun
pada plot. Pertama kita memerlukan fungsi plot. Sebagai contoh, kita melakukan
interpolasi pada 5 titik dengan sebuah polinomial. Fungsi ini harus menggambar pada area
plot yang tetap.


\>function plotf(xp,yp,select) ...


      d=interp(xp,yp);
      plot2d("interpval(xp,d,x)";d,xp,r=2);
      plot2d(xp,yp,>points,>add);
      if select>0 then
        plot2d(xp[select],yp[select],color=red,>points,>add);
      endif;
      title("Drag one point, or press space or return!");
    endfunction
</pre>
Perhatikan parameter titik koma pada plot2d (d dan xp), yang diteruskan ke evaluasi
fungsi interp(). Tanpa ini, kita harus menulis fungsi plotinterp() terlebih dahulu yang
mengakses nilai-nilai tersebut secara global.


Sekarang kita bangkitkan beberapa nilai acak dan membiarkan pengguna menyeret titik-
titiknya.


\>t=-1:0.5:1; dragpoints("plotf",t,random(size(t))-0.5):


![images/TugasAplikom4Alvina25030630110-073.png](images/TugasAplikom4Alvina25030630110-073.png)

Ada juga fungsi yang menggambar fungsi lain bergantung pada vektor parameter, dan
memungkinkan pengguna menyesuaikan parameter tersebut. Pertama kita memerlukan fungsi
plotnya.


\>function plotf([a,b]) := plot2d("exp(a\*x)\*cos(2pi\*b\*x)",0,2pi;a,b);


Selanjutnya kita memerlukan nama parameter, nilai awal, dan matriks rentang berukuran
nx2, serta (opsional) baris judul. Terdapat penggeser (slider) interaktif yang nilainya
dapat diatur pengguna; fungsi dragvalues() menyediakan hal ini.


\>dragvalues("plotf",["a","b"],[-1,2],[[-2,2];[1,10]], ...  
\>     heading="Drag these values:",hcolor=black):


![images/TugasAplikom4Alvina25030630110-074.png](images/TugasAplikom4Alvina25030630110-074.png)

Nilai yang diseret dapat dibatasi pada bilangan bulat. Sebagai contoh, kita menulis
fungsi plot yang menggambar polinomial Taylor berderajat n untuk fungsi kosinus.


\>function plotf(n) ...


    plot2d("cos(x)",0,2pi,>square,grid=6);
    plot2d(&"taylor(cos(x),x,0,@n)",color=blue,>add);
    textbox("Taylor polynomial of degree "+n,0.1,0.02,style="t",>left);
    endfunction
</pre>
Sekarang derajat n kita biarkan bervariasi dari 0 sampai 20 dalam 20 langkah. Hasil
dragvalues() dipakai untuk menggambar sketsa dengan n tersebut dan menyisipkan plotnya
ke notebook.


\>nd=dragvalues("plotf","degree",2,[0,20],20,y=0.8, ...  
\>      heading="Drag the value:"); ...  
\>   plotf(nd):


![images/TugasAplikom4Alvina25030630110-075.png](images/TugasAplikom4Alvina25030630110-075.png)

Berikut demonstrasi sederhana fungsi tersebut. Pengguna dapat menggambar di atas jendela
plot sehingga meninggalkan jejak titik-titik.


\>function dragtest ...


      plot2d(none,r=1,title="Drag with the mouse, or press any key!");
      start=0;
      repeat
        {flag,m,time}=mousedrag();
        if flag==0 then return; endif;
        if flag==2 then
          hold on; mark(m[1],m[2]); hold off;
        endif;
      end
    endfunction
</pre>
\>dragtest // lihat hasilnya dan cobalah lakukan!


## Gaya Plot 2D

Secara bawaan, EMT menghitung tanda sumbu (tick) secara otomatis dan menambahkan label
pada setiap tick. Hal ini dapat diubah dengan parameter grid. Gaya bawaan sumbu dan
label dapat dimodifikasi. Selain itu, label dan judul dapat ditambahkan secara manual.
Untuk mengembalikan ke gaya bawaan, gunakan reset().


\>aspect();

\>figure(3,4); ...  
\>    figure(1); plot2d("x^3-x",grid=0); ... // no grid, frame or axis

\> figure(2); plot2d("x^3-x",grid=1); ... // x-y-axis

\> figure(3); plot2d("x^3-x",grid=2); ... // default ticks

\> figure(4); plot2d("x^3-x",grid=3); ... // x-y- axis with labels inside

\> figure(5); plot2d("x^3-x",grid=4); ... // no ticks, only labels

\> figure(6); plot2d("x^3-x",grid=5); ... // default, but no margin

\> figure(7); plot2d("x^3-x",grid=6); ... // axes only

\> figure(8); plot2d("x^3-x",grid=7); ... // axes only, ticks at axis

\> figure(9); plot2d("x^3-x",grid=8); ... // axes only, finer ticks at axis

\> figure(10); plot2d("x^3-x",grid=9); ... // default, small ticks inside

\> figure(11); plot2d("x^3-x",grid=10); ...// no ticks, axes only

\> figure(0):


![images/TugasAplikom4Alvina25030630110-076.png](images/TugasAplikom4Alvina25030630110-076.png)

Parameter &lt;frame mematikan bingkai, dan framecolor=blue mewarnai bingkai dengan biru.


Jika ingin tick sendiri, gunakan style=0 lalu tambahkan semuanya kemudian.


\>aspect(1.5); 

\>plot2d("x^3-x",grid=0); // plot

\>frame; xgrid([-1,0,1]); ygrid(0): // add frame and grid


![images/TugasAplikom4Alvina25030630110-077.png](images/TugasAplikom4Alvina25030630110-077.png)

Untuk judul plot dan label sumbu, lihat contoh berikut.


\>plot2d("exp(x)",-1,1);

\>textcolor(black); // set the text color to black

\>title(latex("y=e^x")); // title above the plot

\>xlabel(latex("x")); // "x" for x-axis

\>ylabel(latex("y"),\>vertical); // vertical "y" for y-axis

\>label(latex("(0,1)"),0,1,color=blue): // label a point


![images/TugasAplikom4Alvina25030630110-078.png](images/TugasAplikom4Alvina25030630110-078.png)

Sumbu dapat digambar secara terpisah dengan xaxis() dan yaxis().


\>plot2d("x^3-x",<grid,<frame);

\>xaxis(0,xx=-2:1,style="-\>"); yaxis(0,yy=-5:5,style="-\>"):


![images/TugasAplikom4Alvina25030630110-079.png](images/TugasAplikom4Alvina25030630110-079.png)

Teks pada plot dapat ditempatkan dengan label(). Pada contoh berikut, “lc” berarti lower
center (bawah-tengah), yaitu posisi label relatif terhadap koordinat plot.


\>function f(x) &= x^3-x


    
                                     3
                                    x  - x
    

\>plot2d(f,-1,1,\>square);

\>x0=fmin(f,0,1); // compute point of minimum

\>label("Rel. Min.",x0,f(x0),pos="lc"): // add a label there


![images/TugasAplikom4Alvina25030630110-080.png](images/TugasAplikom4Alvina25030630110-080.png)

Ada juga kotak teks.


\>plot2d(&f(x),-1,1,-2,2); // function

\>plot2d(&diff(f(x),x),\>add,style="--",color=red); // derivative

\>labelbox(["f","f'"],["-","--"],[black,red]): // label box


![images/TugasAplikom4Alvina25030630110-081.png](images/TugasAplikom4Alvina25030630110-081.png)

\>plot2d(["exp(x)","1+x"],color=[black,blue],style=["-","-.-"]):


![images/TugasAplikom4Alvina25030630110-082.png](images/TugasAplikom4Alvina25030630110-082.png)

\>gridstyle("-\>",color=gray,textcolor=gray,framecolor=gray);  ...  
\>    plot2d("x^3-x",grid=1);   ...  
\>    settitle("y=x^3-x",color=black); ...  
\>    label("x",2,0,pos="bc",color=gray);  ...  
\>    label("y",0,6,pos="cl",color=gray); ...  
\>    reset():


![images/TugasAplikom4Alvina25030630110-083.png](images/TugasAplikom4Alvina25030630110-083.png)

Untuk kendali yang lebih besar, sumbu x dan sumbu y dapat dibuat secara manual. Perintah
fullwindow() memperluas jendela plot karena kita tidak lagi memerlukan ruang untuk label
di luar jendela plot. Gunakan shrinkwindow() atau reset() untuk mengembalikan ke bawaan.


\>fullwindow; ...  
\>    gridstyle(color=darkgray,textcolor=darkgray); ...  
\>    plot2d(["2^x","1","2^(-x)"],a=-2,b=2,c=0,d=4,<grid,color=4:6,<frame); ...  
\>    xaxis(0,-2:1,style="-\>"); xaxis(0,2,"x",<axis); ...  
\>    yaxis(0,4,"y",style="-\>"); ...  
\>    yaxis(-2,1:4,\>left); ...  
\>    yaxis(2,2^(-2:2),style=".",<left); ...  
\>    labelbox(["2^x","1","2^-x"],colors=4:6,x=0.8,y=0.2); ...  
\>    reset:


![images/TugasAplikom4Alvina25030630110-084.png](images/TugasAplikom4Alvina25030630110-084.png)

Berikut contoh lain, yang memakai string Unicode dan sumbu di luar area plot.


\>aspect(1.5); 

\>plot2d(["sin(x)","cos(x)"],0,2pi,color=[red,green],<grid,<frame); ...  
\>    xaxis(-1.1,(0:2)\*pi,xt=["0",u"&pi;",u"2&pi;"],style="-",\>ticks,\>zero);  ...  
\>    xgrid((0:0.5:2)\*pi,<ticks); ...  
\>    yaxis(-0.1\*pi,-1:0.2:1,style="-",\>zero,\>grid); ...  
\>    labelbox(["sin","cos"],colors=[red,green],x=0.5,y=0.2,\>left); ...  
\>    xlabel(u"&phi;"); ylabel(u"f(&phi;)"):


![images/TugasAplikom4Alvina25030630110-085.png](images/TugasAplikom4Alvina25030630110-085.png)

## Teori dan Latihan: Titik Potong Dua Kurva

Titik potong kurva y = f(x) dan y = g(x) diperoleh dari penyelesaian persamaan f(x) =
g(x). Setelah akar-akarnya diperoleh, nilai y didapat dengan menyulihkan ke salah satu
fungsi. Pada EMT, akar persamaan dapat dicari numerik dengan solve("ekspresi",
nilai_awal), dan titiknya ditandai dengan plot2d(x0,y0,&gt;points,&gt;add).


## Soal 5: Titik potong parabola dan garis

Soal: Gambarlah y = x² dan y = x + 2, lalu tentukan titik potongnya.


Penyelesaian: x² - x - 2 = (x - 2)(x + 1) = 0 sehingga x = -1 atau x = 2. Titik
potongnya (-1, 1) dan (2, 4).


\>plot2d(["x^2","x+2"],r=3,cx=0.5,cy=2,color=[black,blue]); ...  
\>    x1=solve("x^2-x-2",-2); x2=solve("x^2-x-2",3); ...  
\>    plot2d([x1,x2],[x1^2,x2^2],\>points,\>add):


![images/TugasAplikom4Alvina25030630110-086.png](images/TugasAplikom4Alvina25030630110-086.png)

\>x1, x2


    -1
    2

Penjelasan hasil: Dua titik bertanda berada tepat pada perpotongan kurva hitam
(parabola) dan biru (garis). Nilai numerik yang diberikan solve mendekati -1 dan 2,
sesuai hasil aljabar.


# Menggambar Data 2D

## Teori: Regresi Linear

Diberikan data (x?, y?), garis regresi linear y = a + bx adalah garis yang meminimumkan
jumlah kuadrat galat S(y? - a - bx?)². Kemiringannya b = S(x? - x¯)(y? - ?) / S(x? -
x¯)² dan a = ? - b·x¯. Di EMT, polyfit(x,y,1) menghasilkan koefisien polinom derajat 1
dan polyval(p,x) menghitung nilainya.


Jika x dan y adalah vektor data, data tersebut dipakai sebagai koordinat x dan y sebuah
kurva. Dalam hal ini a, b, c, d, atau jari-jari r dapat ditentukan, atau jendela plot
akan menyesuaikan secara otomatis dengan data. Alternatifnya, &gt;square dapat diset untuk
mempertahankan rasio persegi.


Menggambar ekspresi hanyalah singkatan dari plot data. Untuk plot data, diperlukan satu
atau lebih baris nilai-x dan satu atau lebih baris nilai-y. Dari rentang dan nilai-x,
plot2d menghitung data yang digambar, secara bawaan dengan evaluasi adaptif. Untuk plot
titik gunakan “&gt;points”, dan untuk garis bercampur titik gunakan “&gt;addpoints”.


Namun Anda dapat memasukkan data secara langsung:


* 
gunakan vektor baris untuk x dan y untuk satu fungsi;

* 
matriks x dan y digambar baris demi baris.


Berikut contoh dengan satu baris untuk x dan y.


\>x=-10:0.1:10; y=exp(-x^2)\*x; plot2d(x,y):


![images/TugasAplikom4Alvina25030630110-087.png](images/TugasAplikom4Alvina25030630110-087.png)

Data juga dapat digambar sebagai titik. Gunakan points=true untuk ini. Plot bekerja
seperti poligon, tetapi hanya menggambar titik sudutnya.


* 
style="...": pilih dari "[]", "&lt;&gt;", "o", ".", "..", "+", "*", "[]#", "&lt;&gt;#", "o#", "..#", "#", "|".


Untuk menggambar himpunan titik gunakan &gt;points. Jika warna berupa vektor warna, setiap
titik mendapat warna berbeda. Untuk matriks koordinat dan vektor kolom, warna berlaku
untuk baris-baris matriks. Parameter &gt;addpoints menambahkan titik pada ruas garis untuk
plot data.


\>xdata=[1,1.5,2.5,3,4]; ydata=[3,3.1,2.8,2.9,2.7]; // data

\>plot2d(xdata,ydata,a=0.5,b=4.5,c=2.5,d=3.5,style="."); // lines

\>plot2d(xdata,ydata,\>points,\>add,style="o"): // add points


![images/TugasAplikom4Alvina25030630110-088.png](images/TugasAplikom4Alvina25030630110-088.png)

\>p=polyfit(xdata,ydata,1); // get regression line

\>plot2d("polyval(p,x)",\>add,color=red): // add plot of line


![images/TugasAplikom4Alvina25030630110-089.png](images/TugasAplikom4Alvina25030630110-089.png)

## Soal 6: Regresi linear

Soal: Data pengamatan: (1; 2,1), (2; 3,9), (3; 6,2), (4; 7,8), (5; 10,1). Tentukan garis
regresinya dan perkirakan nilai y saat x = 6.


Penyelesaian: Dengan rumus kuadrat terkecil diperoleh b = 1,99 dan a = 0,05 sehingga y ˜
1,99x + 0,05 (dihitung ulang dengan numpy). Untuk x = 6, y ˜ 11,99.


\>xd=[1,2,3,4,5]; yd=[2.1,3.9,6.2,7.8,10.1];

\>plot2d(xd,yd,\>points,a=0,b=6,c=0,d=12,style="o");

\>p=polyfit(xd,yd,1)


    [0.05,  1.99]

\>plot2d("polyval(p,x)",\>add,color=red):


![images/TugasAplikom4Alvina25030630110-090.png](images/TugasAplikom4Alvina25030630110-090.png)

\>polyval(p,6)


    11.99

Penjelasan hasil: Titik-titik data hampir segaris. Garis merah melewati dekat semua
titik dengan kemiringan sekitar 2 (setiap kenaikan x sebesar 1 menaikkan y sekitar
1,99).


# Geometri Koordinat dengan plot2d

Geometri analitik memadukan aljabar dan geometri dengan sistem koordinat Kartesius.
Uraian berikut mengacu pada buku Alexander &amp; Koeberlein, Elementary Geometry for College
Students, Bab 10 (subbab 10.1 Sistem Koordinat Persegi Panjang, 10.2 Grafik Persamaan
Linear dan Kemiringan, 10.5 Persamaan Garis) dan Bab 7 (Lokus, termasuk parabola).


* 
Rumus jarak (Teorema 10.1.1): jarak titik A(x1,y1) dan B(x2,y2) adalah d = v((x2-x1)² + (y2-y1)²).

* 
Titik tengah ruas AB: M = ((x1+x2)/2, (y1+y2)/2).

* 
Kemiringan (gradien) garis melalui A dan B: m = (y2-y1)/(x2-x1), x2 ? x1.

* 
Bentuk kemiringan-perpotongan: y = mx + b. Bentuk titik-kemiringan (Teorema 10.5.2): y - y1 = m(x - x1).

* 
Garis sejajar memiliki kemiringan sama; garis tegak lurus memiliki hasil kali kemiringan -1.


## Soal 7: Jarak, titik tengah, dan persamaan garis

Soal: Diberikan A(-2, 1) dan B(4, 5). Tentukan jarak AB, titik tengah M, kemiringan, dan
persamaan garis AB, lalu gambarkan.


Penyelesaian: d = v(6² + 4²) = v52 ˜ 7,211; M = (1, 3); m = 4/6 = 2/3; y - 1 = (2/3)(x +
2) sehingga y = (2/3)x + 7/3. Titik M memenuhi persamaan garis: (2/3)(1) + 7/3 = 3.


\>xa=-2; ya=1; xb=4; yb=5;

\>d=sqrt((xb-xa)^2+(yb-ya)^2)


    7.21110255093

\>xm=(xa+xb)/2; ym=(ya+yb)/2


    3

\>m=(yb-ya)/(xb-xa)


    0.666666666667

\>plot2d("m\*(x-xa)+ya",-4,6); ...  
\>    plot2d([xa,xb],[ya,yb],\>points,\>add); ...  
\>    plot2d(xm,ym,\>points,\>add,style="<\>"); ...  
\>    label("A",xa,ya,pos="ll"); label("B",xb,yb,pos="lc"); label("M",xm,ym,pos="cl"):


![images/TugasAplikom4Alvina25030630110-091.png](images/TugasAplikom4Alvina25030630110-091.png)

Penjelasan hasil: Garis lurus melewati A dan B, dan titik tengah M terletak di antara
keduanya pada garis tersebut. EMT menampilkan d = 7,2111 dan m = 0,66667, sesuai
perhitungan.


## Soal 8: Segitiga, garis berat, dan titik berat

Soal: Segitiga ABC dengan A(0,0), B(6,0), C(2,4). Gambarlah ketiga garis berat dan
tentukan titik beratnya.


Penyelesaian: Titik tengah BC = (4,2), AC = (1,2), AB = (3,0). Ketiga garis berat
berpotongan di titik berat G = (8/3, 4/3) ˜ (2,667; 1,333). Luas segitiga = ½·6·4 = 12.


\>plot2d([0,6,2,0],[0,0,4,0],a=-1,b=7,c=-1,d=5); ...  
\>    plot2d([0,4],[0,2],\>add,style="--",color=red); ...  
\>    plot2d([6,1],[0,2],\>add,style="--",color=red); ...  
\>    plot2d([2,3],[4,0],\>add,style="--",color=red); ...  
\>    plot2d(8/3,4/3,\>points,\>add):


![images/TugasAplikom4Alvina25030630110-092.png](images/TugasAplikom4Alvina25030630110-092.png)

Penjelasan hasil: Tiga garis putus-putus merah (garis berat) bertemu di satu titik,
yaitu titik berat G. Titik berat membagi setiap garis berat dengan perbandingan 2 : 1
dari titik sudut.


## Soal 9: Poligon beraturan mendekati lingkaran

Soal: Luas segi-n beraturan dalam lingkaran satuan adalah L(n) = (n/2)·sin(2p/n).
Gambarkan L(n) untuk n = 3 … 60 dan bandingkan dengan p.


Penyelesaian: L(6) = 3v3/2 ˜ 2,598 (heksagon pada contoh sebelumnya), L(7) ˜ 2,736, dan
L(60) ˜ 3,136. Nilainya naik mendekati p ˜ 3,1416.


\>n=3:60; A=n/2\*sin(2\*pi/n);

\>plot2d(n,A,\>points,a=0,b=60,c=2,d=3.3); ...  
\>    plot2d("pi",\>add,color=red,style="--"):


![images/TugasAplikom4Alvina25030630110-093.png](images/TugasAplikom4Alvina25030630110-093.png)

Penjelasan hasil: Titik-titik naik dengan cepat lalu melandai mendekati garis merah y =
p. Semakin banyak sisi poligon, semakin mirip poligon itu dengan lingkaran.


# Menggambar Daerah Yang Dibatasi Kurva

## Teori: Luas Daerah di Antara Dua Kurva

Jika f(x) = g(x) pada [a, b], luas daerah yang dibatasi y = f(x), y = g(x), x = a, dan x
= b adalah integral tentu dari selisihnya. Untuk menggambar daerah tersebut di EMT,
bentuklah poligon tertutup: telusuri kurva atas dari kiri ke kanan, lalu kurva bawah
dari kanan ke kiri, kemudian gambar dengan &gt;filled.


Plot data sebenarnya adalah poligon. Kita juga dapat menggambar kurva atau kurva berisi
(terarsir):


* 
filled=true mengisi/mengarsir plot;

* 
style="...": pilih dari "#", "/", "\", "\/";

* 
fillcolor: lihat warna yang tersedia di atas.


Warna isian ditentukan oleh argumen “fillcolor”, dan &lt;outline (opsional) mencegah
penggambaran batas untuk semua gaya kecuali gaya bawaan.


\>t=linspace(0,2pi,1000); // parameter for curve

\>x=sin(t)\*exp(t/pi); y=cos(t)\*exp(t/pi); // x(t) and y(t)

\>figure(1,2); aspect(16/9)

\>figure(1); plot2d(x,y,r=10); // plot curve

\>figure(2); plot2d(x,y,r=10,\>filled,style="/",fillcolor=red); // fill curve

\>figure(0):


![images/TugasAplikom4Alvina25030630110-094.png](images/TugasAplikom4Alvina25030630110-094.png)

Pada contoh berikut kita menggambar sebuah elips berarsir dan dua segi enam (heksagon)
berarsir memakai kurva tertutup dengan 6 titik, dengan gaya arsiran berbeda.


\>x=linspace(0,2pi,1000); plot2d(sin(x),cos(x)\*0.5,r=1,\>filled,style="/"):


![images/TugasAplikom4Alvina25030630110-095.png](images/TugasAplikom4Alvina25030630110-095.png)

\>t=linspace(0,2pi,6); ...  
\>   plot2d(cos(t),sin(t),\>filled,style="/",fillcolor=red,r=1.2):


![images/TugasAplikom4Alvina25030630110-096.png](images/TugasAplikom4Alvina25030630110-096.png)

\>t=linspace(0,2pi,6); plot2d(cos(t),sin(t),\>filled,style="#"):


![images/TugasAplikom4Alvina25030630110-097.png](images/TugasAplikom4Alvina25030630110-097.png)

Contoh lain adalah segi tujuh (heptagon), yang dibuat dengan 7 titik pada lingkaran
satuan.


\>t=linspace(0,2pi,7);  ...  
\>    plot2d(cos(t),sin(t),r=1,\>filled,style="/",fillcolor=red):


![images/TugasAplikom4Alvina25030630110-098.png](images/TugasAplikom4Alvina25030630110-098.png)

Berikut adalah himpunan nilai maksimum dari empat kondisi linear yang kurang dari atau
sama dengan 3, yaitu A[k].v&lt;=3 untuk semua baris A. Agar sudut-sudutnya tampak rapi,
kita memakai n yang relatif besar.


\>A=[2,1;1,2;-1,0;0,-1];

\>function f(x,y) := max([x,y].A');

\>plot2d("f",r=4,level=[0;3],color=green,n=111):


![images/TugasAplikom4Alvina25030630110-099.png](images/TugasAplikom4Alvina25030630110-099.png)

Inti dari bahasa matriks adalah kemudahan membangkitkan tabel fungsi.


\>t=linspace(0,2pi,1000); x=cos(3\*t); y=sin(4\*t);


Kita kini memiliki vektor nilai x dan y. plot2d() dapat menggambar nilai-nilai ini
sebagai kurva yang menghubungkan titik-titik. Plot dapat diarsir. Dalam kasus ini
hasilnya bagus karena adanya aturan lilitan (winding rule) yang dipakai untuk pengisian.


\>plot2d(x,y,<grid,<frame,\>filled):


![images/TugasAplikom4Alvina25030630110-100.png](images/TugasAplikom4Alvina25030630110-100.png)

Vektor interval digambar terhadap nilai x sebagai daerah terisi di antara batas bawah
dan batas atas interval. Ini berguna untuk menggambar galat (error) perhitungan, dan
dapat pula dipakai untuk menggambar galat statistik.


\>t=0:0.1:1; ...  
\>    plot2d(t,interval(t-random(size(t)),t+random(size(t))),style="|");  ...  
\>    plot2d(t,t,add=true):


![images/TugasAplikom4Alvina25030630110-101.png](images/TugasAplikom4Alvina25030630110-101.png)

Jika x adalah vektor terurut dan y adalah vektor interval, plot2d akan menggambar
rentang interval yang terisi pada bidang. Gaya isian sama dengan gaya poligon.


\>t=-1:0.01:1; x=~t-0.01,t+0.01~; y=x^3-x;

\>plot2d(t,y):


![images/TugasAplikom4Alvina25030630110-102.png](images/TugasAplikom4Alvina25030630110-102.png)

Daerah nilai untuk suatu fungsi tertentu dapat diarsir. Untuk itu, level harus berupa
matriks 2xn. Baris pertama berisi batas bawah dan baris kedua berisi batas atas.


\>expr := "2\*x^2+x\*y+3\*y^4+y"; // define an expression f(x,y)

\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1


![images/TugasAplikom4Alvina25030630110-103.png](images/TugasAplikom4Alvina25030630110-103.png)

Kita juga dapat mengarsir rentang nilai seperti


\>plot2d("(x^2+y^2)^2-x^2+y^2",r=1.2,level=[-1;0],style="/"):


![images/TugasAplikom4Alvina25030630110-104.png](images/TugasAplikom4Alvina25030630110-104.png)

\>plot2d("cos(x)","sin(x)^3",xmin=0,xmax=2pi,\>filled,style="/"):


![images/TugasAplikom4Alvina25030630110-105.png](images/TugasAplikom4Alvina25030630110-105.png)

## Soal 10: Luas daerah antara parabola dan garis

Soal: Gambarlah daerah yang dibatasi y = x² dan y = x + 2, lalu hitung luasnya.


Penyelesaian: Batas integrasi adalah titik potong x = -1 dan x = 2. L = [x²/2 + 2x -
x³/3] dari -1 sampai 2 = 10/3 - (-7/6) = 9/2 = 4,5 satuan luas.


\>x1=-1:0.01:2; x2=2:-0.01:-1;

\>X=x1|x2; Y=(x1+2)|(x2^2);

\>plot2d(X,Y,\>filled,style="/",fillcolor=blue,a=-1.5,b=2.5,c=-0.5,d=4.5); ...  
\>    plot2d("x^2",\>add,color=black); plot2d("x+2",\>add,color=red):


![images/TugasAplikom4Alvina25030630110-106.png](images/TugasAplikom4Alvina25030630110-106.png)

\>integrate("x+2-x^2",-1,2)


    4.5

Penjelasan hasil: Daerah berarsir terletak di antara parabola (bawah) dan garis (atas).
Perintah integrate memberikan 4,5, sama dengan perhitungan manual.


# Grafik Fungsi Parametrik

## Teori: Kurva Parametrik dan Koordinat Kutub

Kurva parametrik dinyatakan dengan x = x(t) dan y = y(t) untuk t di suatu interval.
Lingkaran berjari-jari r: x = r cos t, y = r sin t; elips: x = a cos t, y = b sin t;
sikloid (lintasan titik pada tepi roda yang menggelinding): x = t - sin t, y = 1 - cos
t. Pada koordinat kutub, titik ditentukan oleh jarak r dan sudut ? dengan x = r cos ?
dan y = r sin ?. Contoh: kardioid r = 1 + cos ? dan mawar tiga kelopak r = cos 3?. Pada
EMT, kurva kutub digambar dengan membentuk vektor x dan y seperti di bawah.


Nilai-x tidak perlu terurut. (x,y) cukup menggambarkan sebuah kurva. Jika x terurut,
kurvanya adalah grafik sebuah fungsi. Pada contoh berikut kita menggambar spiral


Kita perlu memakai sangat banyak titik agar tampak mulus, atau memakai fungsi adaptive()
untuk mengevaluasi ekspresi (lihat fungsi adaptive() untuk rinciannya).


\>t=linspace(0,1,1000); ...  
\>   plot2d(t\*cos(2\*pi\*t),t\*sin(2\*pi\*t),r=1):


![images/TugasAplikom4Alvina25030630110-107.png](images/TugasAplikom4Alvina25030630110-107.png)

Alternatifnya, dua ekspresi dapat dipakai untuk kurva. Berikut menggambar kurva yang
sama seperti di atas.


\>plot2d("x\*cos(2\*pi\*x)","x\*sin(2\*pi\*x)",xmin=0,xmax=1,r=1):


![images/TugasAplikom4Alvina25030630110-108.png](images/TugasAplikom4Alvina25030630110-108.png)

\>t=linspace(0,1,1000); r=exp(-t); x=r\*cos(2pi\*t); y=r\*sin(2pi\*t);

\>plot2d(x,y,r=1):


![images/TugasAplikom4Alvina25030630110-109.png](images/TugasAplikom4Alvina25030630110-109.png)

Pada contoh berikut kita menggambar kurva


dengan


\>t=linspace(0,2pi,1000); r=1+sin(3\*t)/2; x=r\*cos(t); y=r\*sin(t); ...  
\>   plot2d(x,y,\>filled,fillcolor=red,style="/",r=1.5):


![images/TugasAplikom4Alvina25030630110-110.png](images/TugasAplikom4Alvina25030630110-110.png)

## Soal 11: Sikloid

Soal: Gambarlah sikloid x = t - sin t, y = 1 - cos t untuk 0 = t = 4p.


Penyelesaian: Setiap satu putaran roda (t bertambah 2p), titik bergeser sejauh 2p ke
kanan dan kembali menyentuh sumbu x (y = 0) di t = 0, 2p, 4p. Tinggi maksimum 2
(diameter roda).


\>aspect(3); t=linspace(0,4pi,1000); x=t-sin(t); y=1-cos(t); ...  
\>   plot2d(x,y,a=0,b=13,c=-0.5,d=2.5);

\>aspect();


Penjelasan hasil: Kurva berupa dua busur identik dengan titik lancip (cusp) di sumbu x
pada x = 0, 2p, dan 4p.


## Soal 12: Kardioid dan mawar

Soal: Gambarlah kardioid r = 1 + cos ? (berarsir) dan mawar tiga kelopak r = cos 3?.


Penyelesaian: Untuk kardioid, luas = ½?0^{2p}(1+cos ?)² d? = 3p/2 ˜ 4,712. Mawar r = cos
3? berkelopak 3 karena 3 ganjil, dengan luas p/4 (satu kali lintasan).


\>t=linspace(0,2pi,1000); r=1+cos(t); x=r\*cos(t); y=r\*sin(t); ...  
\>   plot2d(x,y,\>filled,style="/",fillcolor=red,r=1.6,cx=0.5):


![images/TugasAplikom4Alvina25030630110-111.png](images/TugasAplikom4Alvina25030630110-111.png)

\>r=cos(3\*t); x=r\*cos(t); y=r\*sin(t); plot2d(x,y,r=1.2):


![images/TugasAplikom4Alvina25030630110-112.png](images/TugasAplikom4Alvina25030630110-112.png)

Penjelasan hasil: Kardioid berbentuk hati dengan lekukan di titik asal. Mawar memiliki
tiga kelopak simetris yang bertemu di titik asal.


# Menggambar Grafik Bilangan Kompleks

## Teori: Bidang Kompleks dan Akar Satuan

Bilangan kompleks z = a + bi digambar sebagai titik (a, b) pada bidang kompleks. Bentuk
kutubnya z = r(cos ? + i sin ?) = r·e^(i?). Akar ke-n dari 1 adalah ?? = e^(2pik/n), k =
0, 1, …, n-1; kelimanya terletak pada lingkaran satuan dan menjadi titik sudut segi-n
beraturan. Jumlah semua akar ke-n dari 1 sama dengan 0.


Larik bilangan kompleks juga dapat digambar; titik-titik grid akan dihubungkan. Jika
banyaknya garis grid ditentukan (atau vektor 1x2 garis grid) pada argumen cgrid, hanya
garis grid tersebut yang terlihat.


Matriks bilangan kompleks otomatis digambar sebagai grid pada bidang kompleks.


Pada contoh berikut kita menggambar bayangan lingkaran satuan di bawah fungsi
eksponensial. Parameter cgrid menyembunyikan sebagian kurva grid.


\>aspect(); r=linspace(0,1,50); a=linspace(0,2pi,80)'; z=r\*exp(I\*a);...  
\>   plot2d(z,a=-1.25,b=1.25,c=-1.25,d=1.25,cgrid=10):


![images/TugasAplikom4Alvina25030630110-113.png](images/TugasAplikom4Alvina25030630110-113.png)

\>aspect(1.25); r=linspace(0,1,50); a=linspace(0,2pi,200)'; z=r\*exp(I\*a);

\>plot2d(exp(z),cgrid=[40,10]):


![images/TugasAplikom4Alvina25030630110-114.png](images/TugasAplikom4Alvina25030630110-114.png)

\>r=linspace(0,1,10); a=linspace(0,2pi,40)'; z=r\*exp(I\*a);

\>plot2d(exp(z),\>points,\>add):


![images/TugasAplikom4Alvina25030630110-115.png](images/TugasAplikom4Alvina25030630110-115.png)

Vektor bilangan kompleks otomatis digambar sebagai kurva pada bidang kompleks dengan
bagian real dan imajiner. Pada contoh berikut, kita menggambar kurva


Catatan: teks asli menyebut lingkaran satuan ?(t)=e??, tetapi perintah di bawah
menggambar ?(t)=e??+e4?? (jumlah dua gerak melingkar).


\>t=linspace(0,2pi,1000); ...  
\>   plot2d(exp(I\*t)+exp(4\*I\*t),r=2):


![images/TugasAplikom4Alvina25030630110-116.png](images/TugasAplikom4Alvina25030630110-116.png)

## Soal 13: Akar kelima dari satu

Soal: Gambarlah semua akar penyelesaian z5 = 1 pada bidang kompleks.


Penyelesaian: Kelima akar adalah titik-titik pada lingkaran satuan dengan sudut 0°, 72°,
144°, 216°, dan 288°; titik-titik itu membentuk segi lima beraturan.


\>k=0:5; z=exp(2\*I\*pi\*k/5);

\>plot2d(z,r=1.3,\>filled,style="/",fillcolor=red); ...  
\>    plot2d(z,\>points,\>add):


![images/TugasAplikom4Alvina25030630110-117.png](images/TugasAplikom4Alvina25030630110-117.png)

\>sum(z[1:5])


    0+0i 

Penjelasan hasil: Segi lima beraturan terbentuk dengan satu titik sudut di (1,0). Jumlah
kelima akar mendekati 0 (sisa galat pembulatan sekitar 10?¹6).


# Plot Statistik

Ada banyak fungsi yang khusus untuk plot statistik. Salah satu yang sering dipakai
adalah plot kolom (column plot).


Jumlah kumulatif nilai-nilai berdistribusi normal 0-1 (normal baku) menghasilkan jalan
acak (random walk).


\>plot2d(cumsum(randnormal(1,1000))):


![images/TugasAplikom4Alvina25030630110-118.png](images/TugasAplikom4Alvina25030630110-118.png)

Memakai dua baris menghasilkan jalan acak dalam dua dimensi.


\>X=cumsum(randnormal(2,1000)); plot2d(X[1],X[2]):


![images/TugasAplikom4Alvina25030630110-119.png](images/TugasAplikom4Alvina25030630110-119.png)

\>columnsplot(cumsum(random(10)),style="/",color=blue):


![images/TugasAplikom4Alvina25030630110-120.png](images/TugasAplikom4Alvina25030630110-120.png)

Plot kolom juga dapat menampilkan string sebagai label.


\>months=["Jan","Feb","Mar","Apr","May","Jun", ...  
\>     "Jul","Aug","Sep","Oct","Nov","Dec"];

\>values=[10,12,12,18,22,28,30,26,22,18,12,8];

\>columnsplot(values,lab=months,color=red,style="-");

\>title("Temperature"):


![images/TugasAplikom4Alvina25030630110-121.png](images/TugasAplikom4Alvina25030630110-121.png)

\>k=0:10;

\>plot2d(k,bin(10,k),\>bar):


![images/TugasAplikom4Alvina25030630110-122.png](images/TugasAplikom4Alvina25030630110-122.png)

\>plot2d(k,bin(10,k)); plot2d(k,bin(10,k),\>points,\>add):


![images/TugasAplikom4Alvina25030630110-123.png](images/TugasAplikom4Alvina25030630110-123.png)

\>plot2d(normal(1000),normal(1000),\>points,grid=6,style=".."):


![images/TugasAplikom4Alvina25030630110-124.png](images/TugasAplikom4Alvina25030630110-124.png)

\>plot2d(normal(1,1000),\>distribution,style="O"):


![images/TugasAplikom4Alvina25030630110-125.png](images/TugasAplikom4Alvina25030630110-125.png)

\>plot2d("qnormal",0,5;2.5,0.5,\>filled):


![images/TugasAplikom4Alvina25030630110-126.png](images/TugasAplikom4Alvina25030630110-126.png)

Untuk menggambar distribusi statistik hasil percobaan, gunakan distribution=n pada
plot2d.


\>w=randexponential(1,1000); // exponential distribution

\>plot2d(w,\>distribution): // or distribution=n with n intervals


![images/TugasAplikom4Alvina25030630110-127.png](images/TugasAplikom4Alvina25030630110-127.png)

Atau Anda dapat menghitung distribusi dari data dan menggambar hasilnya dengan &gt;bar pada
plot3d, atau dengan plot kolom.


\>w=normal(1000); // 0-1-normal distribution

\>{x,y}=histo(w,10,v=[-6,-4,-2,-1,0,1,2,4,6]); // interval bounds v

\>plot2d(x,y,\>bar):


![images/TugasAplikom4Alvina25030630110-128.png](images/TugasAplikom4Alvina25030630110-128.png)

Fungsi statplot() mengatur gaya dengan sebuah string sederhana.


\>statplot(1:10,cumsum(random(10)),"b"):


![images/TugasAplikom4Alvina25030630110-129.png](images/TugasAplikom4Alvina25030630110-129.png)

\>n=10; i=0:n; ...  
\>   plot2d(i,bin(n,i)/2^n,a=0,b=10,c=0,d=0.3); ...  
\>   plot2d(i,bin(n,i)/2^n,points=true,style="ow",add=true,color=blue):


![images/TugasAplikom4Alvina25030630110-130.png](images/TugasAplikom4Alvina25030630110-130.png)

Selain itu, data dapat digambar sebagai batang. Dalam hal ini x harus terurut dan satu
elemen lebih panjang daripada y. Batang membentang dari x[i] ke x[i+1] dengan nilai
y[i]. Jika x berukuran sama dengan y, x diperpanjang satu elemen dengan jarak terakhir.


Gaya isian dapat dipakai seperti di atas.


\>n=10; k=bin(n,0:n); ...  
\>   plot2d(-0.5:n+0.5,k,bar=true,fillcolor=lightgray):


![images/TugasAplikom4Alvina25030630110-131.png](images/TugasAplikom4Alvina25030630110-131.png)

Data untuk plot batang (bar=1) dan histogram (histogram=1) dapat diberikan secara
eksplisit pada xv dan yv, atau dihitung dari distribusi empiris pada xv dengan
&gt;distribution (atau distribution=n). Histogram nilai xv dihitung otomatis dengan
&gt;histogram. Jika &gt;even ditentukan, nilai xv dihitung pada interval bilangan bulat.


\>plot2d(normal(10000),distribution=50):


![images/TugasAplikom4Alvina25030630110-132.png](images/TugasAplikom4Alvina25030630110-132.png)

\>k=0:10; m=bin(10,k); x=(0:11)-0.5; plot2d(x,m,\>bar):


![images/TugasAplikom4Alvina25030630110-133.png](images/TugasAplikom4Alvina25030630110-133.png)

\>columnsplot(m,k):


![images/TugasAplikom4Alvina25030630110-134.png](images/TugasAplikom4Alvina25030630110-134.png)

\>plot2d(random(600)\*6,histogram=6):


![images/TugasAplikom4Alvina25030630110-135.png](images/TugasAplikom4Alvina25030630110-135.png)

Untuk distribusi, ada parameter distribution=n, yang menghitung nilai secara otomatis
dan menggambar distribusi relatif dengan n subinterval.


\>plot2d(normal(1,1000),distribution=10,style="\\/"):


![images/TugasAplikom4Alvina25030630110-136.png](images/TugasAplikom4Alvina25030630110-136.png)

Dengan parameter even=true, interval bilangan bulat dipakai.


\>plot2d(intrandom(1,1000,10),distribution=10,even=true):


![images/TugasAplikom4Alvina25030630110-137.png](images/TugasAplikom4Alvina25030630110-137.png)

Perhatikan bahwa ada banyak plot statistik yang mungkin berguna. Lihat tutorial tentang
statistik.


\>columnsplot(getmultiplicities(1:6,intrandom(1,6000,6))):


![images/TugasAplikom4Alvina25030630110-138.png](images/TugasAplikom4Alvina25030630110-138.png)

\>plot2d(normal(1,1000),\>distribution); ...  
\>     plot2d("qnormal(x)",color=red,thickness=2,\>add):


![images/TugasAplikom4Alvina25030630110-139.png](images/TugasAplikom4Alvina25030630110-139.png)

Ada pula banyak plot khusus statistik. Boxplot menampilkan kuartil distribusi beserta
banyak pencilan (outlier). Menurut definisi, pencilan pada boxplot adalah data yang
melebihi 1,5 kali rentang 50% data tengah.


\>M=normal(5,1000); boxplot(quartiles(M)):


![images/TugasAplikom4Alvina25030630110-140.png](images/TugasAplikom4Alvina25030630110-140.png)

## Teori dan Latihan: Distribusi Binomial

Jika percobaan Bernoulli dengan peluang sukses p diulang n kali, peubah acak X (banyak
sukses) berdistribusi binomial: P(X = k) = C(n,k)·p?(1-p)n?? dengan rata-rata np dan
simpangan baku v(np(1-p)). Untuk n besar, distribusi ini mendekati distribusi normal.


## Soal 14: Pelemparan koin 10 kali

Soal: Misalkan X banyak sisi angka pada 10 kali lemparan koin seimbang. Gambarlah P(X =
k) dan bandingkan dengan pendekatan normal.


Penyelesaian: P(X = 5) = 252/1024 ˜ 0,246; rata-rata 5; simpangan baku v2,5 ˜ 1,581;
jumlah seluruh peluang = 1. Kurva normal pendekatan: f(x) = e^(-(x-5)²/5) / v(5p).


\>n=10; k=bin(n,0:n)/2^n;

\>plot2d(-0.5:n+0.5,k,bar=true,fillcolor=lightgray); ...  
\>    plot2d("exp(-(x-5)^2/(2\*2.5))/sqrt(2\*pi\*2.5)",\>add,color=red,thickness=2):


![images/TugasAplikom4Alvina25030630110-141.png](images/TugasAplikom4Alvina25030630110-141.png)

\>sum(k), k[6]


    1
    0.24609375

Penjelasan hasil: Batang tertinggi di k = 5 (˜0,246) dan simetris. Kurva merah hampir
menempel pada puncak batang, menunjukkan bahwa binomial dengan n = 10 sudah dekat ke
distribusi normal.


# Fungsi Implisit

## Teori: Irisan Kerucut

Kurva implisit dinyatakan sebagai himpunan titik yang memenuhi F(x,y) = c. Irisan
kerucut berikut adalah contoh paling penting.


* 
Lingkaran berpusat (h,k) berjari-jari r: (x-h)² + (y-k)² = r².

* 
Elips berpusat di titik asal: x²/a² + y²/b² = 1 (a &gt; b), jarak fokus c = v(a²-b²), luas pab.

* 
Hiperbola: x²/a² - y²/b² = 1 dengan asimtot y = ±(b/a)x dan c = v(a²+b²).

* 
Parabola sebagai lokus (buku geometri, Bab 7): himpunan titik yang berjarak sama terhadap sebuah titik tetap (fokus) dan sebuah garis tetap (direktriks). Untuk fokus (0,p) dan direktriks y = -p diperoleh x² = 4py.


Plot implisit menampilkan garis level yang memenuhi f(x,y)=level, dengan “level” berupa
satu nilai atau vektor nilai. Jika level="auto", akan ada nc garis level yang tersebar
merata antara nilai minimum dan maksimum fungsi. Warna lebih gelap atau lebih terang
dapat ditambahkan dengan &gt;hue untuk menunjukkan nilai fungsi. Untuk fungsi implisit, xv
harus berupa fungsi atau ekspresi dalam parameter x dan y, atau berupa matriks nilai.


EMT dapat menandai garis level


dari fungsi apa pun.


Untuk menggambar himpunan f(x,y)=c untuk satu atau lebih konstanta c, gunakan plot2d()
dengan plot implisitnya pada bidang. Parameter untuk c adalah level=c, dengan c dapat
berupa vektor garis level. Selain itu, skema warna dapat digambar di latar belakang
untuk menunjukkan nilai fungsi di setiap titik. Parameter “n” menentukan kehalusan plot.


\>aspect(1.5); 

\>plot2d("x^2+y^2-x\*y-x",r=1.5,level=0,contourcolor=red):


![images/TugasAplikom4Alvina25030630110-142.png](images/TugasAplikom4Alvina25030630110-142.png)

\>expr := "2\*x^2+x\*y+3\*y^4+y"; // define an expression f(x,y)

\>plot2d(expr,level=0): // Solutions of f(x,y)=0


![images/TugasAplikom4Alvina25030630110-143.png](images/TugasAplikom4Alvina25030630110-143.png)

\>plot2d(expr,level=0:0.5:20,\>hue,contourcolor=white,n=200): // nice


![images/TugasAplikom4Alvina25030630110-144.png](images/TugasAplikom4Alvina25030630110-144.png)

\>plot2d(expr,level=0:0.5:20,\>hue,\>spectral,n=200,grid=4): // nicer


![images/TugasAplikom4Alvina25030630110-145.png](images/TugasAplikom4Alvina25030630110-145.png)

Hal ini juga berlaku untuk plot data, tetapi Anda harus menentukan rentang untuk label
sumbu.


\>x=-2:0.05:1; y=x'; z=expr(x,y);

\>plot2d(z,level=0,a=-1,b=2,c=-2,d=1,\>hue):


![images/TugasAplikom4Alvina25030630110-146.png](images/TugasAplikom4Alvina25030630110-146.png)

\>plot2d("x^3-y^2",\>contour,\>hue,\>spectral):


![images/TugasAplikom4Alvina25030630110-147.png](images/TugasAplikom4Alvina25030630110-147.png)

\>plot2d("x^3-y^2",level=0,contourwidth=3,\>add,contourcolor=red):


![images/TugasAplikom4Alvina25030630110-148.png](images/TugasAplikom4Alvina25030630110-148.png)

\>z=z+normal(size(z))\*0.2;

\>plot2d(z,level=0.5,a=-1,b=2,c=-2,d=1):


![images/TugasAplikom4Alvina25030630110-149.png](images/TugasAplikom4Alvina25030630110-149.png)

\>plot2d(expr,level=[0:0.2:5;0.05:0.2:5.05],color=lightgray):


![images/TugasAplikom4Alvina25030630110-150.png](images/TugasAplikom4Alvina25030630110-150.png)

\>plot2d("x^2+y^3+x\*y",level=1,r=4,n=100):


![images/TugasAplikom4Alvina25030630110-151.png](images/TugasAplikom4Alvina25030630110-151.png)

\>plot2d("x^2+2\*y^2-x\*y",level=0:0.1:10,n=100,contourcolor=white,\>hue):


![images/TugasAplikom4Alvina25030630110-152.png](images/TugasAplikom4Alvina25030630110-152.png)

Himpunan berikut juga dapat diarsir


dengan


Daerah nilai untuk suatu fungsi tertentu dapat diarsir. Untuk itu, level harus berupa
matriks 2xn. Baris pertama berisi batas bawah dan baris kedua berisi batas atas.


\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1


![images/TugasAplikom4Alvina25030630110-153.png](images/TugasAplikom4Alvina25030630110-153.png)

Plot implisit juga dapat menampilkan rentang level. Dalam hal ini level harus berupa
matriks 2xn berisi interval level, dengan baris pertama memuat awal dan baris kedua
memuat akhir setiap interval. Alternatifnya, vektor baris sederhana dapat dipakai untuk
level, dan parameter dl memperluas nilai level menjadi interval.


\>plot2d("x^4+y^4",r=1.5,level=[0;1],color=blue,style="/"):


![images/TugasAplikom4Alvina25030630110-154.png](images/TugasAplikom4Alvina25030630110-154.png)

\>plot2d("x^2+y^3+x\*y",level=[0,2,4;1,3,5],style="/",r=2,n=100):


![images/TugasAplikom4Alvina25030630110-155.png](images/TugasAplikom4Alvina25030630110-155.png)

\>plot2d("x^2+y^3+x\*y",level=-10:20,r=2,style="-",dl=0.1,n=100):


![images/TugasAplikom4Alvina25030630110-156.png](images/TugasAplikom4Alvina25030630110-156.png)

\>plot2d("sin(x)\*cos(y)",r=pi,\>hue,\>levels,n=100):


![images/TugasAplikom4Alvina25030630110-157.png](images/TugasAplikom4Alvina25030630110-157.png)

Daerah juga dapat ditandai


Caranya dengan menambahkan level dengan dua baris.


\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>     style="#",color=red,<outline, ...  
\>     level=[-2;0],n=100):


![images/TugasAplikom4Alvina25030630110-158.png](images/TugasAplikom4Alvina25030630110-158.png)

Level tertentu juga dapat ditetapkan. Misalnya, kita dapat menggambar penyelesaian
persamaan


\>plot2d("x^3-x\*y+x^2\*y^2",r=6,level=1,n=100):


![images/TugasAplikom4Alvina25030630110-159.png](images/TugasAplikom4Alvina25030630110-159.png)

\>function starplot1 (v, style="/", color=green, lab=none) ...


      if !holding() then clg; endif;
      w=window(); window(0,0,1024,1024);
      h=holding(1);
      r=max(abs(v))*1.2;
      setplot(-r,r,-r,r);
      n=cols(v); t=linspace(0,2pi,n);
      v=v|v[1]; c=v*cos(t); s=v*sin(t);
      cl=barcolor(color); st=barstyle(style);
      loop 1 to n
        polygon([0,c[#],c[#+1]],[0,s[#],s[#+1]],1);
        if lab!=none then
          rlab=v[#]+r*0.1;
          {col,row}=toscreen(cos(t[#])*rlab,sin(t[#])*rlab);
          ctext(""+lab[#],col,row-textheight()/2);
        endif;
      end;
      barcolor(cl); barstyle(st);
      holding(h);
      window(w);
    endfunction
</pre>
Di sini tidak ada grid maupun tick sumbu. Selain itu, kita memakai seluruh jendela untuk
plot.


Kita memanggil reset sebelum menguji plot ini untuk mengembalikan pengaturan grafik ke
bawaan. Hal ini tidak perlu jika Anda yakin plot Anda berjalan baik.


\>reset; starplot1(normal(1,10)+5,color=red,lab=1:10):


![images/TugasAplikom4Alvina25030630110-160.png](images/TugasAplikom4Alvina25030630110-160.png)

Kadang-kadang Anda ingin menggambar sesuatu yang hampir, tetapi tidak dapat, dilakukan
plot2d. Pada fungsi berikut, kita membuat plot impuls logaritmik. plot2d dapat membuat
plot logaritmik, tetapi tidak untuk batang impuls.


Pada fungsi berikut, kita membuat plot impuls logaritmik. plot2d dapat membuat plot
logaritmik, tetapi tidak untuk batang impuls.


\>function logimpulseplot1 (x,y) ...


      {x0,y0}=makeimpulse(x,log(y)/log(10));
      plot2d(x0,y0,>bar,grid=0);
      h=holding(1);
      frame();
      xgrid(ticks(x));
      p=plot();
      for i=-10 to 10;
        if i<=p[4] and i>=p[3] then
           ygrid(i,yt="10^"+i);
        endif;
      end;
      holding(h);
    endfunction
</pre>
Mari kita uji dengan nilai berdistribusi eksponensial.


\>aspect(1.5); x=1:10; y=-log(random(size(x)))\*200; ...  
\>   logimpulseplot1(x,y):


![images/TugasAplikom4Alvina25030630110-161.png](images/TugasAplikom4Alvina25030630110-161.png)

Mari kita menganimasikan kurva 2D dengan plot langsung. Perintah plot(x,y) cukup
menggambar kurva pada jendela plot, dan setplot(a,b,c,d) mengatur jendela ini. Fungsi
wait(0) memaksa plot muncul pada jendela grafik; jika tidak, penggambaran ulang terjadi
pada selang waktu yang jarang.


\>function animliss (n,m) ...


    t=linspace(0,2pi,500);
    f=0;
    c=framecolor(0);
    l=linewidth(2);
    setplot(-1,1,-1,1);
    repeat
      clg;
      plot(sin(n*t),cos(m*t+f));
      wait(0);
      if testkey() then break; endif;
      f=f+0.02;
    end;
    framecolor(c);
    linewidth(l);
    endfunction
</pre>
Tekan sembarang tombol untuk menghentikan animasi ini.


\>animliss(2,3); // lihat hasilnya, jika sudah puas, tekan ENTER


## Soal 15: Lingkaran

Soal: Tentukan pusat dan jari-jari lingkaran x² + y² - 4x + 6y - 12 = 0, lalu gambarkan.


Penyelesaian: Lengkapkan kuadrat: (x-2)² + (y+3)² = 12 + 4 + 9 = 25. Pusat (2, -3) dan
jari-jari 5.


\>plot2d("x^2+y^2-4\*x+6\*y-12",r=8,cx=2,cy=-3,level=0); ...  
\>    plot2d(2,-3,\>points,\>add); label("P(2,-3)",2,-3,pos="cl"):


![images/TugasAplikom4Alvina25030630110-162.png](images/TugasAplikom4Alvina25030630110-162.png)

Penjelasan hasil: Kurva level nol berupa lingkaran sempurna; titik pusatnya (2,-3)
ditandai dan jarak pusat ke tepi mendekati 5.


## Soal 16: Elips

Soal: Gambarlah elips 4x² + 9y² = 36, tentukan fokus dan luasnya.


Penyelesaian: Bagi dengan 36: x²/9 + y²/4 = 1 sehingga a = 3, b = 2, c = v5 ˜ 2,236.
Fokus (±v5, 0), luas pab = 6p ˜ 18,85.


\>plot2d("4\*x^2+9\*y^2",r=4,level=36); ...  
\>    plot2d([sqrt(5),-sqrt(5)],[0,0],\>points,\>add):


![images/TugasAplikom4Alvina25030630110-163.png](images/TugasAplikom4Alvina25030630110-163.png)

Penjelasan hasil: Elips memanjang sepanjang sumbu x (semi-sumbu 3) dan lebih pendek pada
sumbu y (semi-sumbu 2). Dua titik pada sumbu x adalah fokusnya.


## Soal 17: Hiperbola

Soal: Gambarlah hiperbola x²/4 - y²/9 = 1 beserta asimtotnya.


Penyelesaian: a = 2, b = 3, puncak (±2, 0), asimtot y = ±(3/2)x, dan c = v13 ˜ 3,606.


\>plot2d("x^2/4-y^2/9",r=8,level=1,n=200); ...  
\>    plot2d(["3/2\*x","-3/2\*x"],\>add,style="--",color=red):


![images/TugasAplikom4Alvina25030630110-164.png](images/TugasAplikom4Alvina25030630110-164.png)

Penjelasan hasil: Hiperbola terdiri atas dua cabang yang membuka ke kiri dan kanan serta
mendekati dua garis putus-putus merah (asimtot) untuk |x| besar.


## Soal 18: Parabola sebagai lokus

Soal: Tentukan persamaan himpunan titik yang berjarak sama terhadap fokus F(0,1) dan
garis y = -1, lalu gambarkan.


Penyelesaian: Kuadratkan: x² + (y-1)² = (y+1)² sehingga x² = 4y atau y = x²/4. Titik
P(2,1) memenuhi: PF = 2 dan jarak ke direktriks = |1+1| = 2.


\>plot2d("x^2/4",a=-4,b=4,c=-2,d=5); ...  
\>    plot2d("-1",\>add,style="--",color=red); ...  
\>    plot2d([0,2],[1,1],\>points,\>add); ...  
\>    label("F(0,1)",0,1,pos="cl"); label("P(2,1)",2,1,pos="cl"):


![images/TugasAplikom4Alvina25030630110-165.png](images/TugasAplikom4Alvina25030630110-165.png)

Penjelasan hasil: Parabola membuka ke atas dengan puncak di (0,0), tepat di tengah
antara fokus dan direktriks (garis merah putus-putus). Sifat ini dipakai pada antena
parabola: sinar yang datang sejajar sumbu dipantulkan menuju fokus.


## Soal 19: Daerah penyelesaian sistem pertidaksamaan linear

Soal: Gambarlah daerah x = 0, y = 0, x + y = 4, 2x + y = 6 dan tentukan nilai maksimum z
= 3x + 2y pada daerah tersebut.


Penyelesaian: Titik sudut daerah: (0,0), (3,0), (2,2), (0,4). Nilai z berturut-turut 0,
9, 10, 8 sehingga maksimum z = 10 di (2,2).


\>AA=[-1,0;0,-1;1,1;2,1]; bb=[0,0,4,6];

\>function fr(x,y) := max([x,y].AA'-bb);

\>plot2d("fr",r=5,cx=2,cy=2,level=[-10;0],color=green,n=111); ...  
\>    plot2d([0,3,2,0],[0,0,2,4],\>points,\>add):


![images/TugasAplikom4Alvina25030630110-166.png](images/TugasAplikom4Alvina25030630110-166.png)

Penjelasan hasil: Daerah hijau berbentuk segi empat dengan empat titik sudut yang
ditandai. Nilai optimum fungsi linear selalu dicapai di salah satu titik sudut, sehingga
cukup membandingkan nilai z di keempat titik.


# Plot Logaritmik

EMT memakai parameter “logplot” untuk skala logaritmik. Plot logaritmik dapat dibuat
dengan skala logaritmik pada y memakai logplot=1, skala logaritmik pada x dan y memakai
logplot=2, atau pada x memakai logplot=3.


* 
logplot=1: y logaritmik

* 
logplot=2: x dan y logaritmik

* 
logplot=3: x logaritmik


\>plot2d("exp(x^3-x)\*x^2",1,5,logplot=1):


![images/TugasAplikom4Alvina25030630110-167.png](images/TugasAplikom4Alvina25030630110-167.png)

\>plot2d("exp(x+sin(x))",0,100,logplot=1):


![images/TugasAplikom4Alvina25030630110-168.png](images/TugasAplikom4Alvina25030630110-168.png)

\>plot2d("exp(x+sin(x))",10,100,logplot=2):


![images/TugasAplikom4Alvina25030630110-169.png](images/TugasAplikom4Alvina25030630110-169.png)

\>plot2d("gamma(x)",1,10,logplot=1):


![images/TugasAplikom4Alvina25030630110-170.png](images/TugasAplikom4Alvina25030630110-170.png)

\>plot2d("log(x\*(2+sin(x/100)))",10,1000,logplot=3):


![images/TugasAplikom4Alvina25030630110-171.png](images/TugasAplikom4Alvina25030630110-171.png)

Hal ini juga berlaku untuk plot data.


\>x=10^(1:20); y=x^2-x;

\>plot2d(x,y,logplot=2):


![images/TugasAplikom4Alvina25030630110-172.png](images/TugasAplikom4Alvina25030630110-172.png)

## Teori dan Latihan: Skala Logaritmik

Pada skala logaritmik, jarak antar-tick sebanding dengan perbandingan nilai, bukan
selisihnya. Fungsi eksponen y = C·a? menjadi garis lurus pada skala-y logaritmik
(logplot=1) karena log y = log C + x·log a. Fungsi pangkat y = Cx? menjadi garis lurus
pada skala log-log (logplot=2) dengan kemiringan p.


## Soal 20: Pertumbuhan majemuk dan fungsi pangkat

Soal: Modal 1000 dengan bunga majemuk 5% per tahun: M(x) = 1000·1,05?. Gambarlah pada
skala log-y, lalu gambarkan y = x³ pada skala log-log.


Penyelesaian: Waktu penggandaan: 1,05? = 2 ? x = ln 2 / ln 1,05 ˜ 14,21 tahun. Pada
skala log-log, y = x³ berupa garis lurus berkemiringan 3.


\>plot2d("1000\*1.05^x",0,100,logplot=1):


![images/TugasAplikom4Alvina25030630110-173.png](images/TugasAplikom4Alvina25030630110-173.png)

\>plot2d("x^3",1,100,logplot=2):


![images/TugasAplikom4Alvina25030630110-174.png](images/TugasAplikom4Alvina25030630110-174.png)

Penjelasan hasil: Gambar pertama berupa garis lurus walaupun modal tumbuh sangat cepat,
karena sumbu y logaritmik. Gambar kedua juga lurus; kemiringannya sama dengan pangkat 3.


# Rujukan Lengkap Fungsi plot2d()

Fungsi serbaguna untuk plot pada bidang (plot 2D). Fungsi ini dapat menggambar fungsi
satu variabel, plot data, kurva pada bidang, plot batang, grid bilangan kompleks, dan
plot implisit fungsi dua variabel.




xv, yv                    : Ekspresi, fungsi, atau vektor data (nilai x dan nilai y).


a, b, c, d                : Area plot (bawaan a=-2, b=2). c dan d menentukan rentang y; jika tidak diberikan, dihitung otomatis.


r                         : Jika r diberikan, maka a=cx-r, b=cx+r, c=cy-r, d=cy+r. r dapat berupa vektor [rx,ry] atau [rx1,rx2,ry1,ry2].


cx, cy                    : Koordinat pusat plot bila r dipakai (bawaan 0,0).


xmin, xmax                : Rentang parameter untuk kurva parametrik.


auto                      : Menentukan rentang y secara otomatis (bawaan).


square                    : Jika benar, rentang x-y dijaga berbentuk persegi.


n                         : Banyaknya interval (bawaan: adaptif).


grid                      : 0 = tanpa grid dan label; 1 = hanya sumbu; 2 = grid normal; 3 = sumbu di dalam; 4 = tanpa grid; 5 = grid penuh termasuk margin; 6 = tick pada bingkai; 7 = hanya sumbu; 8 = hanya sumbu dengan sub-tick.


frame                     : 0 = tanpa bingkai.


framecolor                : Warna bingkai dan grid.


margin                    : Bilangan antara 0 dan 0,4 untuk margin di sekitar plot.


color                     : Warna kurva. Jika berupa vektor warna, dipakai untuk setiap baris matriks plot. Pada plot titik sebaiknya berupa vektor kolom.


thickness                 : Ketebalan garis kurva; boleh kurang dari 1 untuk garis sangat tipis.


style                     : Gaya plot. Titik: "[]", "&lt;&gt;", ".", "..", "...", "*", "+", "|", "-", "o"; bentuk terisi: "[]#", "&lt;&gt;#", "o#"; tidak transparan: "[]w", "&lt;&gt;w", "ow". Garis: "-", "--", "-.", ".", ".-.", "-.-", "-&gt;". Poligon/batang terisi: "#", "#O", "O", "/", "\", "\/", "+", "|", "-", "t".


points                    : Menggambar titik tunggal, bukan ruas garis.


addpoints                 : Jika benar, menggambar ruas garis sekaligus titik.


add                       : Menambahkan plot ke plot yang sudah ada.


user                      : Mengaktifkan interaksi pengguna untuk fungsi.


delta                     : Ukuran langkah untuk interaksi pengguna.


bar                       : Plot batang (x adalah batas interval, y nilai interval).


histogram                 : Menggambar frekuensi x pada n subinterval.


distribution=n            : Menggambar distribusi x dengan n subinterval.


even                      : Memakai nilai bilangan bulat untuk histogram otomatis.


steps                     : Menggambar fungsi sebagai fungsi tangga (steps=1,2).


adaptive                  : Memakai plot adaptif (n adalah banyak langkah minimal).


level                     : Menggambar garis level fungsi implisit dua variabel. Jika berupa matriks 2xn, rentang level diarsir dengan gaya isian yang diberikan.


outline                   : Menggambar batas rentang level atau poligon terisi.


hue                       : Menambahkan warna latar yang menunjukkan nilai fungsi pada plot level.


contour                   : Memakai plot level dengan level otomatis.


nc                        : Banyaknya garis level otomatis.


title                     : Judul plot (bawaan kosong); dapat berupa string Unicode atau gambar rumus LaTeX.


xl, yl                    : Label sumbu x dan y.


smaller                   : Jika &gt;0, tersedia ruang lebih di sebelah kiri untuk label.


vertical                  : Menyalakan/mematikan label vertikal. Nilai 1: hanya teks vertikal; nilai 2: label numerik sumbu y juga vertikal.


filled                    : Mengarsir plot kurva.


fillcolor                 : Warna isian untuk batang dan kurva terisi.


logplot                   : 1 = log pada y; 2 = log pada x dan y; 3 = log pada x.


own                       : String yang menunjuk rutin plot buatan sendiri (dapat dipakai dengan &gt;user).


maps                      : Memetakan ekspresi (0 lebih cepat); fungsi selalu dipetakan.


contourcolor, contourwidth: Warna dan lebar garis kontur.


clipping                  : Menyalakan/mematikan pemotongan (bawaan aktif).


cgrid                     : Banyaknya garis grid untuk plot grid kompleks; sebaiknya pembagi dari ukuran matriks dikurangi 1. Dapat berupa vektor [cx,cy].


Gambaran umum: plot2d() dapat menggambar ekspresi/call collection/fungsi satu variabel,
kurva parametrik, data x terhadap y, fungsi implisit, plot batang, grid kompleks, dan
poligon.


Jika fungsi atau ekspresi diberikan untuk xv, plot2d() menghitung nilai pada rentang
yang diberikan. Ekspresi harus dalam variabel x, dan rentang ditentukan pada a dan b
(jika tidak, dipakai [-2,2]). Rentang y dihitung otomatis kecuali c dan d atau r
diberikan. Untuk plot fungsi, plot2d memakai evaluasi adaptif; untuk mempercepat fungsi
rumit, matikan dengan &lt;adaptive dan kurangi n. Secara bawaan plot2d memakai mapping
(menghitung elemen demi elemen); jika ekspresi dapat menangani vektor x, matikan dengan
&lt;maps agar lebih cepat.


Jika fungsi atau ekspresi diberikan untuk xv dan yv sekaligus, plot2d() menghitung kurva
dengan xv sebagai koordinat x dan yv sebagai koordinat y; rentang parameter ditentukan
dengan xmin dan xmax. Ekspresi dalam string selalu berupa ekspresi dalam variabel
parameter x.


# Ringkasan dan Kesimpulan

* 
plot2d() adalah fungsi utama untuk menggambar fungsi, data, kurva parametrik, daerah terarsir, bilangan kompleks, histogram, dan kurva implisit.

* 
Gunakan &gt;add untuk menumpuk beberapa kurva, label()/labelbox()/textbox() untuk keterangan, dan parameter a,b,c,d atau r untuk mengatur rentang.

* 
Kurva parametrik, kutub, dan implisit memperluas kemampuan EMT di luar grafik fungsi y = f(x), sehingga dapat dipakai untuk menggambar lingkaran, elips, hiperbola, parabola, sikloid, kardioid, dan daerah pertidaksamaan.

* 
Skala logaritmik (logplot) berguna untuk data yang tumbuh sangat cepat: fungsi eksponen tampak lurus pada log-y dan fungsi pangkat tampak lurus pada log-log.


# Daftar Pustaka

* 
Grothmann, R. Euler Math Toolbox (EMT) dan dokumentasi/notebook EMT4Plot2D (berkas PDF dan .en yang diberikan).

* 
Alexander, D. C. &amp; Koeberlein, G. M. Elementary Geometry for College Students. Cengage (berkas PDF yang diberikan): Bab 7 (Lokus) dan Bab 10 (Geometri Koordinat).


