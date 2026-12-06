# Menggambar Plot 3D dengan EMT
Grafik 3D diperlukan untuk memvisualisasikan fungsi dua variabel. Fungsi dua variabel f memasangkan setiap titik
(x,y) di daerah asal D dengan tepat satu bilangan real z. Grafiknya adalah himpunan titik berikut, yang umumnya
berupa permukaan di ruang.


Ruang dimensi tiga memakai sumbu x, y, dan z yang saling tegak lurus dengan orientasi kaidah tangan kanan. Jarak
dua titik di ruang dirumuskan sebagai berikut.


Ada tiga cara umum menyatakan permukaan.


* 
Eksplisit: z = f(x,y).

* 
Implisit: F(x,y,z) = 0.

* 
Parametrik: r(u,v) = (x(u,v), y(u,v), z(u,v)).


Layar komputer hanya dua dimensi, sehingga objek 3D harus diproyeksikan. EMT menggambar dengan proyeksi sentral
(perspektif) dan memakai algoritma pengurutan untuk menyembunyikan bagian yang berada di belakang. Arah pandang
bawaan berasal dari kuadran x-y positif menuju titik asal. Nilai angle=0 berarti memandang searah sumbu y. Sudut
putar dan ketinggian pandang dapat diubah.


EMT dapat menggambar:


* 
permukaan dengan bayangan serta garis atau pita ketinggian,

* 
awan titik,

* 
kurva parametrik,

* 
permukaan implisit.


Perintah utamanya adalah plot3d. Cara termudah ialah menggambar ekspresi dalam x dan y. Parameter r menentukan
rentang simetris di sekitar (0,0). Rentang juga dapat ditulis berurutan: plot3d("ekspresi",a,b,c,d) dengan a
sampai b untuk x dan c sampai d untuk y. Tanda titik dua di akhir perintah menyisipkan gambar ke notebook.


\>aspect(1.5); plot3d("x^2+sin(y)",-5,5,0,6\*pi):


Permukaan z = x^2 + sin(y) berbentuk talang. Penampang arah x berupa parabola, sedangkan arah y bergelombang
mengikuti sinus. Karena y dari 0 sampai 6pi, terlihat tiga periode gelombang. Perintah aspect(1.5) membuat
perbandingan lebar dan tinggi gambar menjadi 1,5 : 1.


Perintah tersebut dapat diubah menjadi:


\>aspect(1.5); plot3d("x^2+sin(y)",r=pi):


Dengan r=pi, x dan y sama-sama berada pada [-pi, pi]. Hanya satu periode sinus yang terlihat. Nilai z berada
antara -1 dan sekitar 10,87.


\>plot3d("x^2+x\*sin(y)",-5,5,0,6\*pi):


Suku sin(y) dikalikan x. Akibatnya, pengaruh gelombang membesar saat |x| membesar dan hilang di garis x = 0.
Pada x = 0 nilai z selalu 0, sedangkan di tepi talang gelombangnya paling kuat.


## Talang Bergelombang yang Melengkung

Talang bergelombang di atas dapat dibuat melengkung atau melingkar, baik secara mendatar maupun turun dan naik,
seperti peluncur di kolam renang. Rumusnya adalah sebagai berikut.


## Gagasan dan Rumus Umum

Talang lurus dapat dipandang sebagai penampang parabola yang digeser sepanjang garis lurus. Variabel u
menyatakan posisi melintang dan t posisi sepanjang talang.


Agar talang melengkung, garis lurus itu diganti dengan kurva pusat C(t). Penampangnya diletakkan pada arah
vektor normal mendatar N(t) dan arah tegak k.


## Melingkar Mendatar

Kurva pusat berupa lingkaran berjari-jari R dengan normal radial N(t) = (cos t, sin t, 0). Syarat R &gt; max|u|
menjaga agar sisi dalam talang tidak melipat melewati pusat.


\>u=linspace(-2,2,20); t=linspace(0,3pi/2,150)'; R=6; a=0.4; b=0.4; n=8; ...  
\>   X=(R+u)\*cos(t); Y=(R+u)\*sin(t); Z=a\*u^2+b\*sin(n\*t); ...  
\>   plot3d(X,Y,Z,\>hue,color=blue,grid=10,zoom=3.5,height=35°):


![images/TugasAplikom5Alvina25030630110-001.png](images/TugasAplikom5Alvina25030630110-001.png)

Talang akan membelok sepanjang busur 270 derajat. Penampangnya tetap parabola dan dasarnya naik turun sebanyak
enam gelombang penuh (n=8 pada t sepanjang 3pi/2).


## Melingkar Turun seperti Peluncur Kolam Renang

Suku -ct menambahkan penurunan yang tetap, sehingga kurva pusatnya menjadi heliks. Satu putaran turun sejauh 2
pi c. Kedalaman total penampang adalah 4a + 2b = 2,4. Dengan c = 1, jarak antarlapisan sekitar 6,28, sehingga
dua putaran tidak saling bertumpuk.


\>t=linspace(0,4pi,300)'; c=1; ...  
\>   X=(R+u)\*cos(t); Y=(R+u)\*sin(t); Z=a\*u^2+b\*sin(n\*t)-c\*t; ...  
\>   plot3d(X,Y,Z,\>hue,color=orange,grid=10,zoom=3.2,height=25°):


![images/TugasAplikom5Alvina25030630110-002.png](images/TugasAplikom5Alvina25030630110-002.png)

Terbentuk peluncur spiral dua putaran yang menurun, dengan dasar bergelombang.


## Melingkar Naik

\>Z=a\*u^2+b\*sin(n\*t)+c\*t; ...  
\>   plot3d(X,Y,Z,\>hue,color=green,grid=10,zoom=3.2,height=25°):


![images/TugasAplikom5Alvina25030630110-003.png](images/TugasAplikom5Alvina25030630110-003.png)

Bentuk spiralnya sama, tetapi tingginya bertambah saat t membesar.


## Berkelok Huruf S sambil Menurun

Kurva pusatnya C(t) = (A sin(t/k), t, -ct). Turunan komponen x adalah m(t) = (A/k) cos(t/k), sehingga normal
satuan mendatarnya adalah sebagai berikut.


Jari-jari kelengkungan terkecil kurva pusat adalah k^2/A. Untuk A = 3 dan k = 3, nilainya 3. Nilai ini lebih
besar daripada setengah lebar talang (2), sehingga sisi talang tidak melipat.


\>t=linspace(0,6pi,250)'; A=3; k=3; n=2; c=0.4; ...  
\>   m=(A/k)\*cos(t/k); q=sqrt(1+m^2); ...  
\>   X=A\*sin(t/k)+u/q; Y=t-u\*m/q; Z=a\*u^2+b\*sin(n\*t)-c\*t; ...  
\>   plot3d(X,Y,Z,\>hue,color=cyan,grid=10,zoom=3.2,height=35°):


![images/TugasAplikom5Alvina25030630110-004.png](images/TugasAplikom5Alvina25030630110-004.png)

Talang berkelok satu kali ke kanan dan satu kali ke kiri sambil menurun.


# Fungsi Dua Variabel

Irisan grafik z = f(x,y) dengan bidang x = k atau y = k disebut jejak (trace). Jejak membantu mengenali bentuk
permukaan. Contohnya, setiap jejak tegak pada z = x^2 + y^2 berupa parabola, dan jejak mendatarnya berupa
lingkaran. Permukaan ini disebut paraboloida putar.


Untuk menggambar grafik fungsi, plot3d dapat menerima:


* 
ekspresi sederhana dalam x dan y,

* 
nama fungsi dua variabel,

* 
matriks data.


Tampilan bawaan adalah kisi terisi dengan warna berbeda pada kedua sisi. Banyaknya garis kisi bawaan adalah 10,
sedangkan permukaannya disusun dari 40x40 persegi panjang kecil. Keduanya dapat diubah.


* 
n=40 atau n=[40,40]: banyaknya subinterval pembentuk permukaan pada tiap arah.

* 
grid=10 atau grid=[10,10]: banyaknya garis kisi yang ditampilkan pada tiap arah.


\>plot3d("x^2+y^2"):


![images/TugasAplikom5Alvina25030630110-005.png](images/TugasAplikom5Alvina25030630110-005.png)

Terbentuk paraboloida putar pada [-1,1] x [-1,1]. Titik terendahnya (0,0,0) dan nilai tertingginya 2 di keempat
sudut.


Perintah tersebut dapat diubah menjadi:


\>plot3d("x^2+y^2",n=20,grid=5):


![images/TugasAplikom5Alvina25030630110-006.png](images/TugasAplikom5Alvina25030630110-006.png)

Dengan n dan grid yang lebih kecil, permukaan akan tampak lebih bersudut dan garis kisinya lebih jarang. Bentuk
matematisnya tetap sama.


## Interaksi Pengguna

Parameter &gt;user memungkinkan gambar diputar langsung dengan tombol berikut.


* 
Panah kiri, kanan, atas, bawah: memutar arah pandang.

* 
Tombol + dan -: memperbesar atau memperkecil.

* 
a: membuat anaglif.

* 
l: mengaktifkan pengaturan arah sumber cahaya.

* 
Spasi: kembali ke tampilan awal.

* 
Return (Enter): mengakhiri interaksi.


\>plot3d("exp(-x^2+y^2)",\>user, ...  
\>     title="Turn with the vector keys (press return to finish)"):


![images/TugasAplikom5Alvina25030630110-007.png](images/TugasAplikom5Alvina25030630110-007.png)

Permukaan z = exp(-x^2+y^2) naik ke arah |y| dan turun ke arah |x|, sehingga berbentuk pelana di sekitar titik
asal. Nilainya berkisar dari 0,37 (e^-1) sampai 2,72 (e). Teks judul boleh diganti ke bahasa Indonesia, misalnya
"Putar dengan tombol panah (Enter untuk selesai)".


## Rentang dan Penskalaan

Rentang plot dan tampilannya diatur dengan parameter berikut.


* 
a,b: rentang x.

* 
c,d: rentang y.

* 
r: persegi simetris di sekitar (0,0).

* 
n: banyaknya subinterval.

* 
fscale: penskalaan nilai fungsi.

* 
scale: bilangan atau vektor untuk menskalakan arah gambar.

* 
frame: jenis bingkai (bawaan 1).


\>plot3d("exp(-(x^2+y^2)/5)",r=10,n=80,fscale=4,scale=1.2,frame=3,\>user):


![images/TugasAplikom5Alvina25030630110-008.png](images/TugasAplikom5Alvina25030630110-008.png)

Terlihat satu puncak berbentuk lonceng di tengah bidang luas [-10,10] x [-10,10]. Nilai n=80 membuat puncaknya
halus, fscale=4 mengatur skala tinggi, dan frame=3 hanya menampilkan sebagian sumbu.


Perintah tersebut dapat diubah menjadi:


\>plot3d("exp(-(x^2+y^2)/5)",r=10,n=80,fscale=4,scale=1.2,frame=3):


![images/TugasAplikom5Alvina25030630110-009.png](images/TugasAplikom5Alvina25030630110-009.png)

Tanpa &gt;user, gambar langsung disisipkan tanpa menunggu interaksi.


## Mengatur Arah Pandang

Arah pandang diatur dengan parameter berikut.


* 
distance: jarak pengamat ke gambar.

* 
zoom: tingkat pembesaran.

* 
angle: sudut putar terhadap sumbu y negatif, dalam radian.

* 
height: sudut ketinggian pandang, dalam radian.


Fungsi view menampilkan atau mengubah nilai bawaan dengan urutan di atas.


\>view


    [5,  2.6,  2,  0.4]

Nilai bawaan: distance=5, zoom=2,6, angle=2 radian, dan height=0,4 radian.


Jarak yang lebih dekat memerlukan zoom lebih kecil. Efeknya mirip lensa sudut lebar. Nilai angle=0 dan height=0
memandang dari arah sumbu y negatif, sehingga label sumbu y tersembunyi. Perintah berikut memakai angle=pi/2,
yaitu pandangan yang diputar 90 derajat dari posisi tersebut.


\>plot3d("x^2+y",distance=3,zoom=1,angle=pi/2,height=0):


![images/TugasAplikom5Alvina25030630110-010.png](images/TugasAplikom5Alvina25030630110-010.png)

Karena angle=pi/2, arah pandang berputar 90 derajat dibanding angle=0. Sumbu yang tampak mendatar bergantian
dari x menjadi y, sehingga profil linear suku y yang terlihat dominan.


Perintah tersebut dapat diubah menjadi:


\>plot3d("x^2+y",distance=3,zoom=2,angle=0,height=0):


![images/TugasAplikom5Alvina25030630110-011.png](images/TugasAplikom5Alvina25030630110-011.png)

Pandangan lurus dari sumbu y negatif. Sumbu x mendatar dan lengkung parabola x^2 terlihat jelas.


Gambar selalu mengarah ke pusat kubus plot. Pusat pandang dapat dipindahkan dengan parameter center.


\>plot3d("x^4+y^2",a=0,b=1,c=-1,d=1,angle=-20°,height=20°, ...  
\>     center=[0.4,0,0],zoom=5):


![images/TugasAplikom5Alvina25030630110-012.png](images/TugasAplikom5Alvina25030630110-012.png)

Daerah asalnya [0,1] x [-1,1]. Pusat pandang digeser ke arah x sehingga posisi gambar di bidang tampilan ikut
bergeser, sedangkan zoom=5 memperbesarnya.


Secara bawaan, gambar diskalakan agar masuk ke kubus satuan. Jarak dan zoom tidak perlu disesuaikan dengan
ukuran fungsi, dan label tetap menunjukkan ukuran asli. Jika penskalaan dimatikan dengan &lt;scale, jarak, zoom,
dan pusat harus diatur sendiri agar gambar muat di jendela.


\>plot3d("5\*exp(-x^2-y^2)",r=2,<fscale,<scale,distance=13,height=50°, ...  
\>     center=[0,0,-2],frame=3):


![images/TugasAplikom5Alvina25030630110-013.png](images/TugasAplikom5Alvina25030630110-013.png)

Fungsi z = 5 exp(-x^2-y^2) digambar dengan ukuran asli. Puncaknya setinggi 5, sehingga tampak jauh lebih
menjulang daripada versi yang diskalakan.


## Plot Polar

Parameter &gt;polar menggambar fungsi pada daerah berbentuk cakram. Fungsinya tetap ditulis dalam x dan y. Hubungan
koordinat polar dengan koordinat Cartesius adalah sebagai berikut.


Parameter fscale memberi fungsi skala tersendiri.


\>plot3d("1/(x^2+y^2+1)",r=5,\>polar, ...  
\>   fscale=2,\>hue,n=100,zoom=4,\>contour,color=blue):


![images/TugasAplikom5Alvina25030630110-014.png](images/TugasAplikom5Alvina25030630110-014.png)

Terbentuk permukaan simetris putar dengan puncak 1 di pusat dan nilai terkecil 1/26 (sekitar 0,04) di tepi.
Garis ketinggiannya berupa lingkaran berwarna biru.


Perintah tersebut dapat diubah menjadi:


\>plot3d("1/(x^2+y^2+1)",r=5,\>polar, ...  
\>   fscale=2,\>hue,n=100,zoom=4,\>contour,color=gray):


![images/TugasAplikom5Alvina25030630110-015.png](images/TugasAplikom5Alvina25030630110-015.png)

Bentuknya sama, hanya warna permukaannya menjadi abu-abu.


\>function f(r) := exp(-r/2)\*cos(r); ...  
\>   plot3d("f(x^2+y^2)",\>polar,scale=[1,1,0.4],r=pi,frame=3,zoom=4):


![images/TugasAplikom5Alvina25030630110-016.png](images/TugasAplikom5Alvina25030630110-016.png)

Fungsi yang digambar adalah f(s) = exp(-s/2) cos(s) dengan s = x^2+y^2. Hasilnya puncak di pusat yang
dikelilingi riak melingkar yang cepat meredam. Daerahnya cakram berjari-jari pi.


Perintah tersebut dapat diubah menjadi:


\>function f(r) := exp(-r/2)\*cos(r); ...  
\>   plot3d("f(x^2+y^2)",\>polar,scale=[1,1,0.4],r=2pi,frame=3,zoom=4):


![images/TugasAplikom5Alvina25030630110-017.png](images/TugasAplikom5Alvina25030630110-017.png)

Jari-jari cakram menjadi 2pi, sehingga bagian tepi yang hampir datar menjadi lebih luas.


## Benda Putar dengan Parameter rotate

Parameter rotate memutar grafik fungsi satu variabel sehingga terbentuk permukaan putar.


* 
rotate=1 atau rotate=true: diputar mengelilingi sumbu x.

* 
rotate=2: diputar mengelilingi sumbu z.


\>plot3d("x^2+1",a=-1,b=1,rotate=true,grid=5):


![images/TugasAplikom5Alvina25030630110-018.png](images/TugasAplikom5Alvina25030630110-018.png)

Kurva y = x^2+1 pada [-1,1] diputar mengelilingi sumbu x. Jari-jari terkecil 1 di x = 0 dan terbesar 2 di kedua
ujung, sehingga bentuknya mirip cincin atau gelendong berlubang.


\>plot3d("x^2+1",a=-1,b=1,rotate=2,grid=5):


![images/TugasAplikom5Alvina25030630110-019.png](images/TugasAplikom5Alvina25030630110-019.png)

Kurva yang sama diputar mengelilingi sumbu z (tegak). Titik pada jarak |x| dari sumbu mendapat tinggi x^2+1,
sehingga terbentuk mangkuk z = r^2+1.


\>plot3d("sqrt(25-x^2)",a=0,b=5,rotate=1):


![images/TugasAplikom5Alvina25030630110-020.png](images/TugasAplikom5Alvina25030630110-020.png)

Seperempat lingkaran y = sqrt(25-x^2) pada [0,5] diputar mengelilingi sumbu x. Hasilnya setengah bola
berjari-jari 5.


\>plot3d("x\*sin(x)",a=0,b=6pi,rotate=2):


![images/TugasAplikom5Alvina25030630110-021.png](images/TugasAplikom5Alvina25030630110-021.png)

Grafik x sin(x) pada [0, 6pi] diputar mengelilingi sumbu z. Terbentuk riak melingkar yang amplitudonya membesar
sebanding dengan jarak dari sumbu.


Berikut contoh plot dengan tiga ekspresi sekaligus, yaitu komponen x(x,y), y(x,y), dan z(x,y).


\>plot3d("x","x^2+y^2","y",r=2,zoom=3.5,frame=3):


![images/TugasAplikom5Alvina25030630110-022.png](images/TugasAplikom5Alvina25030630110-022.png)

Titik yang digambar adalah (x, x^2+y^2, y). Ini paraboloida yang direbahkan sehingga sumbu simetrinya sejajar
sumbu y.


# Plot Kontur

Kurva ketinggian (level curve) dari f adalah himpunan titik di bidang-xy yang bernilai sama, yaitu f(x,y) = k.
Garis yang rapat menandakan permukaan curam. Vektor gradien tegak lurus terhadap kurva ketinggian dan menunjuk
ke arah kenaikan tercepat.


Selain garis kisi, EMT dapat memakai garis ketinggian dan pewarnaan satu warna atau spektral. Semua plot 3D juga
dapat dibuat sebagai anaglif merah/sian.


* 
&gt;hue: memakai bayangan cahaya sebagai pengganti kisi.

* 
&gt;contour: menambahkan garis ketinggian otomatis.

* 
level=... : vektor nilai garis ketinggian.


Nilai bawaannya level="auto". Pada gambar, ketinggian otomatis tampak berupa pita (rentang nilai). Contoh
berikut memakai 100x100 titik, mengatur skala, dan mengubah arah pandang.


\>plot3d("exp(-x^2-y^2)",r=2,n=100,level="thin", ...  
\>    \>contour,\>spectral,fscale=1,scale=1.1,angle=45°,height=20°):


![images/TugasAplikom5Alvina25030630110-023.png](images/TugasAplikom5Alvina25030630110-023.png)

Permukaan lonceng Gauss berwarna spektral. Merah berarti tinggi (mendekati 1) dan biru berarti rendah (mendekati
0). Garis ketinggiannya berupa lingkaran tipis.


\>plot3d("exp(x\*y)",angle=100°,\>contour,color=green):


![images/TugasAplikom5Alvina25030630110-024.png](images/TugasAplikom5Alvina25030630110-024.png)

Pada z = exp(xy), kurva ketinggian memenuhi xy = ln k, sehingga berbentuk hiperbola. Nilainya berkisar 0,37
sampai 2,72.


Bayangan bawaan berwarna abu-abu. Warna spektral juga tersedia.


* 
&gt;spectral: skema spektral bawaan.

* 
color=... : warna khusus atau skema spektral tertentu.


\>plot3d("x^2+y^2",\>spectral,\>contour,n=100):


![images/TugasAplikom5Alvina25030630110-025.png](images/TugasAplikom5Alvina25030630110-025.png)

Paraboloida tampak sangat halus. Warna berubah dari biru di dasar ke merah di sudut, dan kontur dekat pusat
berbentuk lingkaran.


Nilai garis ketinggian dapat ditentukan sendiri. Hasilnya berupa garis tipis, bukan pita.


\>plot3d("x^2-y^2",0,5,0,5,level=-1:0.1:1,color=redgreen):


![images/TugasAplikom5Alvina25030630110-026.png](images/TugasAplikom5Alvina25030630110-026.png)

Pada [0,5] x [0,5], nilai x^2-y^2 berkisar -25 sampai 25. Garis hanya digambar untuk nilai -1 sampai 1, sehingga
semuanya berkumpul di sekitar diagonal y = x.


Perintah tersebut dapat diubah menjadi:


\>plot3d("x^2-y^2",0,1,0,1,angle=220°,level=-1:0.2:1,color=redgreen):


![images/TugasAplikom5Alvina25030630110-027.png](images/TugasAplikom5Alvina25030630110-027.png)

Pada daerah [0,1] x [0,1], seluruh rentang nilai fungsi adalah [-1,1], sehingga garis ketinggian tersebar di
seluruh permukaan.


Pita ketinggian ditulis sebagai matriks. Setiap kolom berisi batas bawah dan batas atas. Perintah berikut
membuat dua pita, yaitu [-0,1 ; 0] dan [0,9 ; 1]. Selain itu ditambahkan kisi 10 interval pada tiap arah.


\>plot3d("x^2+y^3",level=[-0.1,0.9;0,1], ...  
\>     \>spectral,angle=30°,grid=10,contourcolor=gray):


![images/TugasAplikom5Alvina25030630110-028.png](images/TugasAplikom5Alvina25030630110-028.png)

Dua pita abu-abu menandai daerah dengan nilai z di sekitar 0 dan di sekitar 1 pada permukaan z = x^2+y^3.


Contoh berikut menggambar himpunan titik yang memenuhi persamaan ini, memakai satu garis ketinggian tipis.


\>plot3d("x^y-y^x",level=0,a=0,b=6,c=0,d=6,contourcolor=red,n=100):


![images/TugasAplikom5Alvina25030630110-029.png](images/TugasAplikom5Alvina25030630110-029.png)

Garis merah terdiri atas garis y = x dan satu lengkung lain. Lengkung itu memuat pasangan (2,4) dan (4,2) karena
2^4 = 4^2. Kedua cabang berpotongan di (e,e).


## Bidang Kontur di Bawah Permukaan

Bidang kontur dapat ditampilkan di bawah grafik. Warna dan jaraknya dapat diatur.


\>plot3d("x^2+y^4",\>cp,cpcolor=green,cpdelta=0.2):


![images/TugasAplikom5Alvina25030630110-030.png](images/TugasAplikom5Alvina25030630110-030.png)

Di bawah z = x^2+y^4 tampak peta kontur hijau. Kurvanya lonjong dan agak mendatar karena suku y^4 tumbuh lambat
saat |y| &lt; 1.


Berikut beberapa gaya lain tanpa bingkai dengan skema warna berbeda. Perintah figure(2,2) membagi jendela
menjadi empat panel.


\>figure(2,2); ...  
\>   expr="y^3-x^2"; ...  
\>   figure(1);  ...  
\>     plot3d(expr,<frame,\>cp,cpcolor=spectral); ...  
\>   figure(2);  ...  
\>     plot3d(expr,<frame,\>spectral,grid=10,cp=2); ...  
\>   figure(3);  ...  
\>     plot3d(expr,<frame,\>contour,color=gray,nc=5,cp=3,cpcolor=greenred); ...  
\>   figure(4);  ...  
\>     plot3d(expr,<frame,\>hue,grid=10,\>transparent,\>cp,cpcolor=gray); ...  
\>   figure(0):


![images/TugasAplikom5Alvina25030630110-031.png](images/TugasAplikom5Alvina25030630110-031.png)

Empat tampilan dari z = y^3-x^2: bidang kontur spektral, permukaan spektral berkisi, kontur abu-abu dengan
bidang greenred, dan permukaan transparan.


Tersedia sembilan skema spektral bernomor 1 sampai 9. Nilai color=... juga dapat dipakai, antara lain spectral
(biru ke merah), white (lebih pudar), yellowblue, purplegreen, blueyellow, greenred, greenpurple, dan redgreen.


\>figure(3,3); ...  
\>   for i=1:9;  ...  
\>     figure(i); plot3d("x^2+y^2",spectral=i,\>contour,\>cp,<frame,zoom=4);  ...  
\>   end; ...  
\>   figure(0):


![images/TugasAplikom5Alvina25030630110-032.png](images/TugasAplikom5Alvina25030630110-032.png)

Sembilan panel menampilkan paraboloida yang sama dengan skema warna 1 sampai 9. Perulangan for dipakai agar
perintah tidak ditulis berulang.


## Pencahayaan, Warna, dan Transparansi

Sumber cahaya dapat diubah dengan tombol l dan tombol panah saat interaksi, atau lewat parameter.


* 
light: arah cahaya.

* 
amb: cahaya lingkungan, bernilai 0 sampai 1.


EMT tidak membedakan sisi permukaan dalam pencahayaan ini dan tidak membuat bayangan jatuh. Untuk bayangan jatuh
diperlukan POV-Ray.


\>plot3d("-x^2-y^2", ...  
\>     hue=true,light=[0,1,1],amb=0,user=true, ...  
\>     title="Press l and cursor keys (return to exit)"):


![images/TugasAplikom5Alvina25030630110-033.png](images/TugasAplikom5Alvina25030630110-033.png)

Paraboloida terbuka ke bawah dengan puncak di (0,0,0). Karena amb=0, kontras antara sisi terang dan gelap lebih
kuat.


Parameter color mengubah warna permukaan, dan contourcolor mengubah warna garis ketinggian.


\>plot3d("-x^2-y^2",color=rgb(0.2,0.2,0),hue=true,frame=false, ...  
\>     zoom=3,contourcolor=red,level=-2:0.1:1,dl=0.01):


![images/TugasAplikom5Alvina25030630110-034.png](images/TugasAplikom5Alvina25030630110-034.png)

Garis merah melingkar muncul pada ketinggian berselang 0,1. Parameter dl mengatur ketebalan garis.


Nilai color=0 menghasilkan efek pelangi.


\>plot3d("x^2/(x^2+y^2+1)",color=0,hue=true,grid=10):


![images/TugasAplikom5Alvina25030630110-035.png](images/TugasAplikom5Alvina25030630110-035.png)

Permukaan z = x^2/(x^2+y^2+1) berwarna pelangi. Nilainya 0 di sepanjang x = 0 dan membesar ke arah |x|.


Permukaan juga dapat dibuat transparan.


\>plot3d("x^2+y^2",\>transparent,grid=10,wirecolor=red):


![images/TugasAplikom5Alvina25030630110-036.png](images/TugasAplikom5Alvina25030630110-036.png)

Hanya rangka kawat merah yang terlihat, sehingga bagian belakang paraboloida ikut tampak.


# Plot Implisit

Permukaan implisit adalah himpunan solusi F(x,y,z) = 0. Contohnya bola x^2+y^2+z^2-1 = 0, yang tidak dapat
ditulis sebagai satu fungsi z = f(x,y). Jika gradien F tidak nol di suatu titik, gradien tersebut menjadi vektor
normal permukaan di titik itu.


EMT menampilkan permukaan implisit sebagai irisan-irisan yang sejajar dengan bidang koordinat.


* 
implicit=1: irisan sejajar bidang yz.

* 
implicit=2: irisan sejajar bidang xz.

* 
implicit=4: irisan sejajar bidang xy.


Nilai-nilai tersebut dapat dijumlahkan. Contoh pertama menggambar himpunan berikut.


\>plot3d("x^2+y^3+z\*y-1",r=5,implicit=3):


![images/TugasAplikom5Alvina25030630110-037.png](images/TugasAplikom5Alvina25030630110-037.png)

Nilai implicit=3 (1+2) menggabungkan irisan sejajar bidang yz dan xz. Kumpulan garis irisan membentuk gambaran
permukaan.


\>c=1; d=1;

\>plot3d("((x^2+y^2-c^2)^2+(z^2-1)^2)\*((y^2+z^2-c^2)^2+(x^2-1)^2)\*((z^2+x^2-c^2)^2+(y^2-1)^2)-d",r=2,<frame,\>implicit,\>user): 


![images/TugasAplikom5Alvina25030630110-038.png](images/TugasAplikom5Alvina25030630110-038.png)

Persamaan ini simetris terhadap pergiliran x, y, z. Setiap faktor bernilai nol pada sepasang lingkaran (misalnya
x^2+y^2=1 pada z = 1 dan z = -1), sehingga permukaannya akan berupa selubung di sekitar enam lingkaran yang
menyatu. Gunakan tombol panah untuk memutarnya lalu tekan Enter.


\>plot3d("x^2+y^2+4\*x\*z+z^3",\>implicit,r=2,zoom=2.5):


![images/TugasAplikom5Alvina25030630110-039.png](images/TugasAplikom5Alvina25030630110-039.png)

Terlihat dua lembar permukaan yang bertemu di titik asal, mirip kerucut yang terpelintir akibat suku 4xz dan
z^3.


# Plot Data 3D

Seperti plot2d, plot3d menerima data. Objek 3D memerlukan tiga matriks koordinat x, y, z, atau tiga fungsi fx,
fy, fz.


Parameter (t,s) menjelajahi kisi persegi panjang, sehingga hasilnya adalah bayangan persegi panjang itu di
ruang. Bahasa matriks Euler memudahkan pembuatan koordinat: vektor baris untuk t dan vektor kolom untuk s.
Vektor normal permukaan parametrik adalah hasil kali silang kedua turunan parsialnya.


Contoh berikut memparameterkan permukaan bola satuan dan menandai daerah kutub.


\>t=linspace(0,2pi,180); s=linspace(-pi/2,pi/2,90)'; ...  
\>   x=cos(s)\*cos(t); y=cos(s)\*sin(t); z=sin(s); ...  
\>   plot3d(x,y,z,\>hue, ...  
\>   color=blue,<frame,grid=[10,20], ...  
\>   values=s,contourcolor=red,level=[90°-24°;90°-22°], ...  
\>   scale=1.4,height=50°):


![images/TugasAplikom5Alvina25030630110-040.png](images/TugasAplikom5Alvina25030630110-040.png)

Bola biru dengan garis lintang dan bujur. Cincin merah berada pada nilai s antara 66 dan 68 derajat, yaitu dekat
kutub utara.


Cara data juga dapat dipakai untuk grafik fungsi z = ts.


\>t=-1:0.1:1; s=(-1:0.1:1)'; plot3d(t,s,t\*s,grid=10):


![images/TugasAplikom5Alvina25030630110-041.png](images/TugasAplikom5Alvina25030630110-041.png)

Terbentuk permukaan pelana z = xy. Permukaan ini tergolong permukaan bergaris karena disusun oleh garis-garis
lurus.


Permukaan yang sama dapat diposisikan sebagai x = yz.


\>plot3d(t\*s,t,s,angle=180°,grid=10):


![images/TugasAplikom5Alvina25030630110-042.png](images/TugasAplikom5Alvina25030630110-042.png)

Pelana yang sama dengan peran sumbu ditukar.


Berikut bola yang didistorsi dengan faktor d(t,s).


\>t=linspace(0,2pi,320); s=linspace(-pi/2,pi/2,160)'; ...  
\>   d=1+0.2\*(cos(4\*t)+cos(8\*s)); ...  
\>   plot3d(cos(t)\*cos(s)\*d,sin(t)\*cos(s)\*d,sin(s)\*d,hue=1, ...  
\>     light=[1,0,1],frame=0,zoom=5):


![images/TugasAplikom5Alvina25030630110-043.png](images/TugasAplikom5Alvina25030630110-043.png)

Bola berubah menjadi benda berlekuk. Jari-jari d berkisar antara 0,6 dan 1,4. Suku cos 4t memberi empat lekukan
keliling.


## Awan Titik

Awan titik memerlukan tiga vektor koordinat. Gaya titiknya sama seperti pada plot2d dengan points=true.


\>n=500;  ...  
\>     plot3d(normal(1,n),normal(1,n),normal(1,n),points=true,style="."):


![images/TugasAplikom5Alvina25030630110-044.png](images/TugasAplikom5Alvina25030630110-044.png)

Sebanyak 500 titik berdistribusi normal baku menggerombol di sekitar titik asal dan makin jarang ke luar. Karena
datanya acak, setiap eksekusi menghasilkan gambar berbeda.


## Kurva Ruang

Kurva ruang dinyatakan dengan r(t) = (x(t), y(t), z(t)). Titik-titiknya dihitung terlebih dahulu, lalu digambar
dengan &gt;wire. Panjang busurnya dihitung dengan rumus berikut.


\>t=linspace(0,8pi,500); ...  
\>   plot3d(sin(t),cos(t),t/10,\>wire,zoom=3):


![images/TugasAplikom5Alvina25030630110-045.png](images/TugasAplikom5Alvina25030630110-045.png)

Heliks berjari-jari 1 dengan empat lilitan. Tingginya mencapai 8pi/10, sekitar 2,51.


\>t=linspace(0,4pi,1000); plot3d(cos(t),sin(t),t/2pi,\>wire, ...  
\>   linewidth=3,wirecolor=blue):


![images/TugasAplikom5Alvina25030630110-046.png](images/TugasAplikom5Alvina25030630110-046.png)

Heliks biru tebal dengan dua lilitan. Tiap lilitan naik 1 satuan.


\>X=cumsum(normal(3,100)); ...  
\>    plot3d(X[1],X[2],X[3],\>anaglyph,\>wire):


![images/TugasAplikom5Alvina25030630110-047.png](images/TugasAplikom5Alvina25030630110-047.png)

Jumlah kumulatif bilangan acak menghasilkan jalan acak (random walk) 3D dalam mode anaglif. Gambar akan berbeda
pada setiap eksekusi.


Anaglif dilihat dengan kacamata merah/sian untuk memperoleh kesan kedalaman.


\> plot3d("x^2+y^3",\>anaglyph,\>contour,angle=30°):


![images/TugasAplikom5Alvina25030630110-048.png](images/TugasAplikom5Alvina25030630110-048.png)

Permukaan z = x^2+y^3 dalam mode anaglif dengan garis kontur.


Warna spektral sering dipakai untuk menonjolkan perbedaan ketinggian.


\>plot3d("x^2\*y^3-y",\>spectral,\>contour,zoom=3.2):


![images/TugasAplikom5Alvina25030630110-049.png](images/TugasAplikom5Alvina25030630110-049.png)

Warna dan kontur memperjelas daerah tinggi dan rendah pada z = x^2 y^3 - y.


## Permukaan Parametrik Lanjutan

Parameter u dan v berikut membentuk pita Mobius, yaitu permukaan yang hanya memiliki satu sisi.


\>u=linspace(-1,1,10); v=linspace(0,2\*pi,50)'; ...  
\>   X=(3+u\*cos(v/2))\*cos(v); Y=(3+u\*cos(v/2))\*sin(v); Z=u\*sin(v/2); ...  
\>   plot3d(X,Y,Z,\>anaglyph,<frame,\>wire,scale=2.3):


![images/TugasAplikom5Alvina25030630110-050.png](images/TugasAplikom5Alvina25030630110-050.png)

Pita terpelintir setengah putaran sebelum kedua ujungnya tersambung.


Contoh yang lebih rumit berikut tampak sangat menarik dengan kacamata merah/sian.


\>u:=linspace(-pi,pi,160); v:=linspace(-pi,pi,400)';  ...  
\>   x:=(4\*(1+.25\*sin(3\*v))+cos(u))\*cos(2\*v); ...  
\>   y:=(4\*(1+.25\*sin(3\*v))+cos(u))\*sin(2\*v); ...  
\>    z=sin(u)+2\*cos(3\*v); ...  
\>   plot3d(x,y,z,frame=0,scale=1.5,hue=1,light=[1,0,-1],zoom=2.8,\>anaglyph):


![images/TugasAplikom5Alvina25030630110-051.png](images/TugasAplikom5Alvina25030630110-051.png)

Terbentuk tabung yang saling menjalin menyerupai simpul. Parameter &gt;hue dan light memberi kesan volume.


# Plot Statistik

Diagram batang 3D memerlukan:


* 
x: vektor baris dengan n+1 elemen,

* 
y: vektor kolom dengan n+1 elemen,

* 
z: matriks nilai berukuran n x n (jika lebih besar, hanya n x n nilai yang dipakai).


Nilai x dan y digeser setengah lebar batang agar setiap batang berpusat pada titik data. Volume batang-batang
ini berkaitan dengan jumlah Riemann pada integral lipat dua.


\>x=-1:0.1:1; y=x'; z=x^2+y^2; ...  
\>   xa=(x|1.1)-0.05; ya=(y\_1.1)-0.05; ...  
\>   plot3d(xa,ya,z,bar=true):


![images/TugasAplikom5Alvina25030630110-052.png](images/TugasAplikom5Alvina25030630110-052.png)

Batang-batang mengikuti bentuk paraboloida: rendah di tengah dan tinggi di sudut.


Permukaan dapat dipisah menjadi beberapa bagian.


\>x=-1:0.1:1; y=x'; z=x+y; d=zeros(size(x)); ...  
\>   plot3d(x,y,z,disconnect=2:2:20):


![images/TugasAplikom5Alvina25030630110-053.png](images/TugasAplikom5Alvina25030630110-053.png)

Bidang z = x+y terpotong menjadi jalur-jalur terpisah menurut parameter disconnect. Variabel d pada perintah ini
tidak digunakan.


Matriks data dari berkas atau hasil pembangkitan dapat diskalakan ke [-1,1] dengan scale(M) atau dengan &gt;zscale.
Faktor skala tambahan tetap dapat diberikan.


\>i=1:20; j=i'; ...  
\>   plot3d(i\*j^2+100\*normal(20,20),\>zscale,scale=[1,1,1.5],angle=-40°,zoom=1.8):


![images/TugasAplikom5Alvina25030630110-054.png](images/TugasAplikom5Alvina25030630110-054.png)

Permukaan data i j^2 dengan gangguan acak. Tren naiknya tetap jelas meskipun permukaannya bergerigi.


\>Z=intrandom(5,100,6); v=zeros(5,6); ...  
\>   loop 1 to 5; v[#]=getmultiplicities(1:6,Z[#]); end; ...  
\>   columnsplot3d(v',scols=1:5,ccols=[1:5]):


![images/TugasAplikom5Alvina25030630110-055.png](images/TugasAplikom5Alvina25030630110-055.png)

Lima baris data berisi 100 bilangan acak dari 1 sampai 6, mirip lemparan dadu. Diagram menampilkan frekuensi
tiap mata untuk lima percobaan.


# Permukaan Benda Putar

Jika suatu kurva diputar mengelilingi sebuah sumbu, terbentuk permukaan putar. Bagian ini memutar kurva
berbentuk hati.


\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>   style="#",color=red,<outline, ...  
\>   level=[-2;0],n=100):


![images/TugasAplikom5Alvina25030630110-056.png](images/TugasAplikom5Alvina25030630110-056.png)

Daerah dengan f(x,y) di antara -2 dan 0 diarsir merah dan membentuk hati.


\>ekspresi &= (x^2+y^2-1)^3-x^2\*y^3; $ekspresi


$$\left(y^2+x^2-1\right)^3-x^2\,y^3$$Ekspresi disimpan secara simbolik melalui Maxima dan ditampilkan dalam notasi matematika.


Kurva hati akan diputar mengelilingi sumbu tegaknya (sumbu y pada bidang gambar 2D). Persamaannya adalah sebagai
berikut.


Selanjutnya dipakai substitusi koordinat polar.


\>function fr(r,a) &= ekspresi with [x=r\*cos(a),y=r\*sin(a)] | trigreduce; $fr(r,a)


$$\left(r^2-1\right)^3+\frac{\left(\sin \left(5\,a\right)-\sin \left(
 3\,a\right)-2\,\sin a\right)\,r^5}{16}$$Perintah trigreduce menyederhanakan ekspresi menjadi bentuk berikut.


Untuk setiap sudut a, nilai r dicari secara numerik dengan metode bagi dua (bisect). Dengan fungsi ini, hati
putar dapat digambar sebagai permukaan parametrik.


\>function map f(a) := bisect("fr",0,2;a); ...  
\>   t=linspace(-pi/2,pi/2,100); r=f(t);  ...  
\>   s=linspace(pi,2pi,100)'; ...  
\>   plot3d(r\*cos(t)\*sin(s),r\*cos(t)\*cos(s),r\*sin(t), ...  
\>   \>hue,<frame,color=red,zoom=4,amb=0,max=0.7,grid=12,height=50°):


![images/TugasAplikom5Alvina25030630110-059.png](images/TugasAplikom5Alvina25030630110-059.png)

Parameter s hanya dari pi sampai 2pi, yaitu setengah putaran, sehingga permukaannya terbelah dan bagian dalamnya
terlihat.


Bentuk yang sama dapat dinyatakan secara implisit dengan mengganti x^2 pada kurva hati menjadi x^2+y^2,
sedangkan z menjadi sumbu putar.


\>function f(x,y,z) ...


    r=x^2+y^2;
    return (r+z^2-1)^3-r*z^3;
     endfunction
</pre>
\>plot3d("f(x,y,z)", ...  
\>   xmin=0,xmax=1.2,ymin=-1.2,ymax=1.2,zmin=-1.2,zmax=1.4, ...  
\>   implicit=1,angle=-30°,zoom=2.5,n=[10,100,60],\>anaglyph):


![images/TugasAplikom5Alvina25030630110-060.png](images/TugasAplikom5Alvina25030630110-060.png)

Plot implisit anaglif untuk x dari 0 sampai 1,2, sehingga hanya setengah benda yang digambar.


Perintah tersebut dapat diubah menjadi:


\>plot3d("f(x,y,z)", ...  
\>   xmin=0,xmax=1.2,ymin=-1.2,ymax=1.2,zmin=-1.2,zmax=1.4, ...  
\>   implicit=1,angle=-30°,zoom=2.5,n=[10,60,60],\>anaglyph):


![images/TugasAplikom5Alvina25030630110-061.png](images/TugasAplikom5Alvina25030630110-061.png)

Irisan-irisan membentuk setengah benda hati. Nilai n pada arah y diperkecil menjadi 60.


# Plot 3D Khusus

Jika plot3d belum mencukupi, tersedia rutin yang lebih dasar. Objek apa pun dapat diberi bingkai plot. Beberapa
objek dasar juga dapat digabungkan, misalnya paraboloida dengan sebuah bidang. Persamaan bidang singgung z =
f(x,y) di titik (a,b) adalah sebagai berikut.


\>function myplot ...


      y=-1:0.01:1; x=(-1:0.01:1)';
      plot3d(x,y,0.2*(x-0.1)/2,<scale,<frame,>hue, ..
        hues=0.5,>contour,color=orange);
      h=holding(1);
      plot3d(x,y,(x^2+y^2)/2,<scale,<frame,>contour,>hue);
      holding(h);
    endfunction
</pre>
\>framedplot("myplot",[-1,1,-1,1,0,1],height=0,angle=-30°, ...  
\>     center=[0,0,-0.7],zoom=3):


![images/TugasAplikom5Alvina25030630110-062.png](images/TugasAplikom5Alvina25030630110-062.png)

Paraboloida z = (x^2+y^2)/2 digambar bersama bidang z = 0,1x - 0,01. Fungsi holding menahan gambar pertama agar
keduanya tampil bersama.


Di titik (0,1; 0), bidang singgung yang tepat adalah z = 0,1x - 0,005. Bidang pada perintah di atas berada 0,005
satuan di bawahnya, sehingga tidak tepat menyinggung. Perbedaan sekecil ini hampir tidak terlihat. Perintah
dengan bidang singgung yang tepat adalah sebagai berikut.


\>function myplot ...


      y=-1:0.01:1; x=(-1:0.01:1)';
      plot3d(x,y,0.1*x-0.005,<scale,<frame,>hue,hues=0.5,>contour,color=orange);
      h=holding(1);
      plot3d(x,y,(x^2+y^2)/2,<scale,<frame,>contour,>hue);
      holding(h);
    endfunction
</pre>
\>framedplot("myplot",[-1,1,-1,1,0,1],height=0,angle=-30°, ...  
\>     center=[0,0,-0.7],zoom=3):


![images/TugasAplikom5Alvina25030630110-063.png](images/TugasAplikom5Alvina25030630110-063.png)

Perintah tersebut dapat diubah menjadi:


\>function myplot ...


      y=0:0.01:1; x=(0.1:0.01:1)';
      plot3d(x,y,0.2*(x-0.1)/2,<scale,<frame,>hue, ..
        hues=0.5,>contour,color=orange);
      h=holding(1);
      plot3d(x,y,(x^2+y^2)/2,<scale,<frame,>contour,>hue);
      holding(h);
    endfunction
</pre>
\>framedplot("myplot",[0.1,1,0,1,0,1],angle=-45°, ...  
\>     center=[0,0,-0.7],zoom=6):


![images/TugasAplikom5Alvina25030630110-064.png](images/TugasAplikom5Alvina25030630110-064.png)

Perintah ini membatasi daerah pada x dari 0,1 sampai 1 dan y dari 0 sampai 1.


Bidang kontur juga dapat digambar secara manual. Secara bawaan plot3d memakai fullwindow, dan plotcontourplane
mengandaikan pengaturan tersebut.


\>x=-1:0.02:1.1; y=x'; z=x^2-y^4;

\>function myplot (x,y,z) ...  
\>  
<pre class="udf">      zoom(2);
      wi=fullwindow();
      plotcontourplane(x,y,z,level="auto",<scale);
      plot3d(x,y,z,>hue,<scale,>add,color=white,level="thin");
      window(wi);
      reset();
    endfunction
</pre>
\>myplot(x,y,z):


![images/TugasAplikom5Alvina25030630110-065.png](images/TugasAplikom5Alvina25030630110-065.png)

Pelana z = x^2-y^4 digambar di atas peta konturnya.


# Animasi

EMT dapat menghitung bingkai animasi terlebih dahulu. Fungsi rotate memakai teknik ini: sudut pandang diubah,
plot 3D digambar ulang, addpage dipanggil untuk tiap gambar, lalu semuanya dianimasikan. Kode sumber rotate
dapat dipelajari untuk rinciannya.


\>function testplot () := plot3d("x^2+y^3"); ...  
\>   rotate("testplot"); testplot():


![images/TugasAplikom5Alvina25030630110-066.png](images/TugasAplikom5Alvina25030630110-066.png)

Permukaan z = x^2+y^3 berputar.


# Menggambar Povray

POV-Ray adalah program penelusur sinar (ray tracing). Program ini mengikuti lintasan sinar dari kamera ke objek
untuk menghitung warna, pantulan, dan bayangan. Dengan berkas povray.e, EMT dapat membuat berkas POV-Ray.


Instal POV-Ray dari http://www.povray.org/, lalu tambahkan folder bin ke PATH atau isi variabel defaultpovray
dengan lokasi lengkap pvengine.exe. Berkas bawaannya current.pov di folder eulerhome(). Hasil PNG dimuat ke
notebook, dan povclear() membersihkan berkas sementara.


Fungsi pov3d serupa dengan plot3d: dapat menggambar fungsi f(x,y) atau matriks X, Y, Z, termasuk garis
ketinggian. Fungsi objek POV-Ray menghasilkan string. Alurnya adalah povstart(), lalu writeln(...) untuk menulis
objek, dan diakhiri povend(). Parameter look mengatur tekstur, dibuat dengan povlook() (warna, transparansi,
Phong shading). Sistem koordinat POV-Ray berbeda, tetapi antarmuka EMT menerjemahkannya, sehingga sumbu z tetap
mengarah ke atas dan orientasinya tangan kanan.


Muat berkas povray terlebih dahulu. Sesuaikan lokasi pvengine.exe dengan komputer Anda. Jika muncul dialog
keamanan atau dialog awal POV-Ray, baca lalu setujui bila sesuai.


\>load povray;


Fungsi-fungsi POV-Ray siap digunakan.


\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

Lokasi program POV-Ray tersimpan.


\>plot3d("x^2+y^2",zoom=2):


![images/TugasAplikom5Alvina25030630110-067.png](images/TugasAplikom5Alvina25030630110-067.png)

Gambar paraboloida versi plot3d, sebagai pembanding hasil POV-Ray.


\>pov3d("x^2+y^2",zoom=3);


![images/TugasAplikom5Alvina25030630110-068.png](images/TugasAplikom5Alvina25030630110-068.png)

Paraboloida hasil ray tracing tampak lebih halus dan realistis, lengkap dengan sumbu 3D.


Permukaan dapat dibuat transparan, diberi tampilan lain, dan diberi garis ketinggian.


\>pov3d("x^2+y^3",axiscolor=red,angle=-45°,\>anaglyph, ...  
\>     look=povlook(cyan,0.2),level=-1:0.5:1,zoom=3.8);


![images/TugasAplikom5Alvina25030630110-069.png](images/TugasAplikom5Alvina25030630110-069.png)

Permukaan z = x^2+y^3 berwarna sian transparan dengan garis ketinggian, sumbu merah, dan mode anaglif.


Perintah tersebut dapat diubah menjadi:


\>pov3d("x^2+y^3",axiscolor=red,angle=20°, ...  
\>     look=povlook(blue,0.2),level=-1:0.5:1,zoom=3.8);


![images/TugasAplikom5Alvina25030630110-070.png](images/TugasAplikom5Alvina25030630110-070.png)

Versi biru tanpa anaglif.


Terkadang penskalaan otomatis perlu dimatikan dan fungsi diskalakan sendiri. Contoh ini terkait himpunan titik
di bidang kompleks yang hasil kali jaraknya ke 1 dan -1 sama dengan 1, yaitu lemniskat.


Fungsi yang digambar adalah hasil kali KUADRAT jarak dibagi 40. Karena itu level=1/40 tepat bersesuaian dengan
hasil kali jarak sama dengan 1.


\>pov3d("((x-1)^2+y^2)\*((x+1)^2+y^2)/40",r=2, ...  
\>     angle=-120°,level=1/40,dlevel=0.005,light=[-1,1,1],height=10°,n=50, ...  
\>     <fscale,zoom=3.8);


![images/TugasAplikom5Alvina25030630110-071.png](images/TugasAplikom5Alvina25030630110-071.png)

Garis ketinggian berbentuk angka delapan (lemniskat) pada permukaan.


Perintah tersebut dapat diubah menjadi:


\>pov3d("((x-1)^2+y^2)\*((x+1)^2+y^2)/40",r=1.5, ...  
\>     angle=-120°,level=1/40,dlevel=0.005,light=[-1,1,1],height=45°,n=50, ...  
\>     <fscale,zoom=3.8);


![images/TugasAplikom5Alvina25030630110-072.png](images/TugasAplikom5Alvina25030630110-072.png)

Daerah yang lebih sempit dan pandangan yang lebih tinggi membuat lemniskat terlihat jelas.


# Plot dengan Koordinat

Selain dengan fungsi, objek dapat digambar dengan tiga matriks koordinat. Contoh ini memutar fungsi mengelilingi
sumbu z.


\>function f(x) := x^3-x+1; ...  
\>   x=-1:0.01:1; t=linspace(0,2pi,50)'; ...  
\>   Z=x; X=cos(t)\*f(x); Y=sin(t)\*f(x); ...  
\>   pov3d(X,Y,Z,angle=40°,look=povlook(red,0.1),height=50°,axis=0,zoom=4,light=[10,5,15]);


![images/TugasAplikom5Alvina25030630110-073.png](images/TugasAplikom5Alvina25030630110-073.png)

Permukaan putar merah transparan dengan jari-jari f(z) = z^3-z+1, menyerupai vas.


Perintah tersebut dapat diubah menjadi:


\>function f(x) := x^3-x+1; ...  
\>   x=-1:0.01:1; t=linspace(0,2pi,8)'; ...  
\>   Z=x; X=cos(t)\*f(x); Y=sin(t)\*f(x); ...  
\>   pov3d(X,Y,Z,angle=40°,height=20°,axis=0,zoom=4,light=[10,-5,5]);


![images/TugasAplikom5Alvina25030630110-074.png](images/TugasAplikom5Alvina25030630110-074.png)

Dengan hanya 8 subinterval sudut, penampangnya menjadi segi delapan, sehingga sisi-sisinya terlihat.


Contoh berikut menggambar gelombang teredam dengan bahasa matriks Euler dan menambahkan objek lain ke dalam
adegan.


\>r=linspace(0,1,80); phi=linspace(0,2pi,80)'; ...  
\>   x=r\*cos(phi); y=r\*sin(phi); z=exp(-5\*r)\*cos(8\*pi\*r)/3;  ...  
\>   pov3d(x,y,z,zoom=6,axis=0,height=30°,add=povsphere([0.5,0,0.25],0.15,povlook(red)), ...  
\>     w=500,h=300);


![images/TugasAplikom5Alvina25030630110-075.png](images/TugasAplikom5Alvina25030630110-075.png)

Riak melingkar yang meredam menurut exp(-5r), dilengkapi bola merah.


Perintah tersebut dapat diubah menjadi:


\>r=linspace(0,1,80); phi=linspace(0,2pi,80)'; ...  
\>   x=r\*cos(phi); y=r\*sin(phi); z=exp(-5\*r)\*cos(8\*pi\*r)/3;  ...  
\>   pov3d(x,y,z,zoom=5,axis=0,add=povsphere([0,0,0.5],0.1,povlook(green)), ...  
\>     w=500,h=300);


![images/TugasAplikom5Alvina25030630110-076.png](images/TugasAplikom5Alvina25030630110-076.png)

Bola hijau berada tepat di atas pusat riak, menyerupai tetesan air.


Dengan metode bayangan POV-Ray, sedikit titik sudah dapat menghasilkan permukaan halus. Syaratnya, vektor normal
diberikan pada setiap titik matriks.


\>Z &= x^2\*y^3


    
                                     2  3
                                    x  y
    

Z disimpan sebagai ekspresi simbolik.


Permukaan [x,y,Z] diturunkan terhadap x dan y. Hasil kali silang kedua turunan itu menjadi vektor normal.


\>dx &= diff([x,y,Z],x); dy &= diff([x,y,Z],y);


Dua vektor singgung telah dihitung.


\>N &= crossproduct(dx,dy); NX &= N[1]; NY &= N[2]; NZ &= N[3]; N,


    
                                   3       2  2
                           [- 2 x y , - 3 x  y , 1]
    

Hasilnya sama dengan rumus di atas.


Hanya 25 titik yang digunakan.


\>x=-1:0.5:1; y=x';

\>pov3d(x,y,Z(x,y),angle=10°, ...  
\>     xv=NX(x,y),yv=NY(x,y),zv=NZ(x,y),<shadow);


![images/TugasAplikom5Alvina25030630110-077.png](images/TugasAplikom5Alvina25030630110-077.png)

Bayangan permukaan tampak halus walaupun titiknya sedikit. Tepinya masih terlihat patah-patah.


Berikut simpul trefoil karya A. Busser. Versi yang lebih baik tersedia pada contoh EMT (Examples, Trefoil Knot).
Normalnya dihitung dengan Maxima.


\>X &= ((4+sin(3\*y))+cos(x))\*cos(2\*y); ...  
\>   Y &= ((4+sin(3\*y))+cos(x))\*sin(2\*y); ...  
\>   Z &= sin(x)+2\*cos(3\*y);


Tiga fungsi koordinat disimpan secara simbolik.


\>dx &= diff([X,Y,Z],x); dy &= diff([X,Y,Z],y);


Turunan parsial terhadap x dan y.


\>dn &= crossproduct(dx,dy);


Vektor normal dari hasil kali silang.


Selanjutnya semua ekspresi dievaluasi secara numerik. Vektor normal dihitung dengan sintaks
&amp;"ekspresi"(parameter).


\>x:=linspace(-%pi,%pi,40); y:=linspace(-%pi,%pi,100)';


Kisi parameter siap digunakan.


\>pov3d(X(x,y),Y(x,y),Z(x,y),\>anaglyph,axis=0,zoom=5,w=450,h=350, ...  
\>     <shadow,look=povlook(blue), ...  
\>     xv=&"dn[1]"(x,y), yv=&"dn[2]"(x,y), zv=&"dn[3]"(x,y));


![images/TugasAplikom5Alvina25030630110-078.png](images/TugasAplikom5Alvina25030630110-078.png)

Simpul biru dalam mode anaglif.


Perintah tersebut dapat diubah menjadi:


\>pov3d(X(x,y),Y(x,y),Z(x,y),axis=0,zoom=5,w=450,h=350, ...  
\>     <shadow,look=povlook(gray), ...  
\>     xv=&"dn[1]"(x,y), yv=&"dn[2]"(x,y), zv=&"dn[3]"(x,y));


![images/TugasAplikom5Alvina25030630110-079.png](images/TugasAplikom5Alvina25030630110-079.png)

Versi abu-abu tanpa anaglif.


Kisi 3D juga dapat dibuat.


\>povstart(zoom=4); ...  
\>   x=-1:0.5:1; r=1-(x+1)^2/6; ...  
\>   t=(0°:30°:360°)'; y=r\*cos(t); z=r\*sin(t); ...  
\>   writeln(povgrid(x,y,z,d=0.02,dballs=0.05)); ...  
\>   povend();


![images/TugasAplikom5Alvina25030630110-080.png](images/TugasAplikom5Alvina25030630110-080.png)

Rangka berupa batang dan bola kecil dengan jari-jari penampang yang menyusut ke arah x positif.


Dengan povgrid, kurva juga dapat digambar.


\>povstart(center=[0,0,1],zoom=3.6); ...  
\>   t=linspace(0,2,1000); r=exp(-t); ...  
\>   x=cos(2\*pi\*10\*t)\*r; y=sin(2\*pi\*10\*t)\*r; z=t; ...  
\>   writeln(povgrid(x,y,z,povlook(red))); ...  
\>   writeAxis(0,2,axis=3); ...  
\>   povend();


![images/TugasAplikom5Alvina25030630110-081.png](images/TugasAplikom5Alvina25030630110-081.png)

Spiral merah dengan jari-jari exp(-t) yang makin kecil ke atas.


# Objek POV-Ray

Selain permukaan, antarmuka POV-Ray dapat membuat objek yang disimpan sebagai string dan kemudian ditulis ke
berkas. Keluaran dimulai dengan povstart. Fungsi povx, povy, dan povz mengembalikan vektor satuan sumbu.


\>povstart(zoom=4);


Berkas adegan dibuka.


\>c1=povcylinder(-povx,povx,1,povlook(red)); ...  
\>   c2=povcylinder(-povy,povy,1,povlook(yellow)); ...  
\>   c3=povcylinder(-povz,povz,1,povlook(blue)); ...  
\>  
Tiga silinder berwarna disimpan sebagai string.


\>c2


    cylinder { &lt;0,0,-1&gt;, &lt;0,0,1&gt;, 1
     texture { pigment { color rgb &lt;0.941176,0.941176,0.392157&gt; }  } 
     finish { ambient 0.2 } 
     }

String berisi kode POV-Ray untuk silinder kedua. Teksturnya dibuat oleh povlook, yang dapat memakai warna bawaan
EMT atau warna sendiri, serta mengatur transparansi dan cahaya lingkungan.


\>povlook(rgb(0.1,0.2,0.3),0.1,0.5)


     texture { pigment { color rgbf &lt;0.101961,0.2,0.301961,0.1&gt; }  } 
     finish { ambient 0.5 } 
    

Warna khusus dengan transparansi 0,1 dan ambient 0,5.


Objek irisan didefinisikan lalu ditulis ke berkas. Irisan tiga silinder sulit dibayangkan jika belum pernah
dilihat.


\>writeln(povintersection([c1,c2,c3]));

\>povend;


![images/TugasAplikom5Alvina25030630110-082.png](images/TugasAplikom5Alvina25030630110-082.png)

Hasilnya benda padat dengan permukaan lengkung (irisan tiga silinder, disebut juga Steinmetz solid). Silinder
kedua berwarna kuning.


Perintah tersebut dapat diubah menjadi:


\>povstart(zoom=4); ...  
\>   c1=povcylinder(-povx,povx,1,povlook(red)); ...  
\>   c2=povcylinder(-povy,povy,1,povlook(green)); ...  
\>   c3=povcylinder(-povz,povz,1,povlook(blue)); ...  
\>   writeln(povintersection([c1,c2,c3])); ...  
\>   povend;


![images/TugasAplikom5Alvina25030630110-083.png](images/TugasAplikom5Alvina25030630110-083.png)

Dengan silinder kedua berwarna hijau, ketiga bagian permukaan lebih mudah dibedakan.


## Fraktal Rekursif

Fungsi povbox mengembalikan string berisi koordinat kubus, tekstur, dan finishing. Fungsi fractal memanggil
dirinya sendiri: setiap kubus diganti 9 kubus berukuran sepertiga (8 di sudut dan 1 di pusat).


\>function onebox(x,y,z,d) := povbox([x,y,z],[x+d,y+d,z+d],povlook());

\>function fractal (x,y,z,h,n) ...  
\>  
<pre class="udf">     if n==1 then writeln(onebox(x,y,z,h));
     else
       h=h/3;
       fractal(x,y,z,h,n-1);
       fractal(x+2*h,y,z,h,n-1);
       fractal(x,y+2*h,z,h,n-1);
       fractal(x,y,z+2*h,h,n-1);
       fractal(x+2*h,y+2*h,z,h,n-1);
       fractal(x+2*h,y,z+2*h,h,n-1);
       fractal(x,y+2*h,z+2*h,h,n-1);
       fractal(x+2*h,y+2*h,z+2*h,h,n-1);
       fractal(x+h,y+h,z+h,h,n-1);
     endif;
    endfunction
</pre>
\>povstart(fade=10,<shadow);

\>fractal(-1,-1,-1,2,4);

\>povend();


![images/TugasAplikom5Alvina25030630110-084.png](images/TugasAplikom5Alvina25030630110-084.png)

Pemanggilan dengan n=4 menghasilkan 9^3 = 729 kubus kecil. Dimensi fraktal limitnya adalah log 9 / log 3 = 2.


## Operasi CSG: Selisih

CSG (Constructive Solid Geometry) menyusun benda dengan operasi gabungan, irisan, dan selisih. Selisih memotong
satu objek dengan objek lain. Pada contoh ini objek didefinisikan langsung di POV-Ray. Koordinat -1 pada povbox
berarti [-1,-1,-1].


\>povstart(light=[5,-5,5],fade=10);


Adegan dibuka dengan cahaya khusus.


\>povdefine("mycube",povbox(-1,1));


Kubus bernama mycube didefinisikan.


\>c1=povobject("mycube",povlook(red));


Kubus merah dibuat dari definisi tersebut.


Kubus kedua dirotasi, digeser, dan diperbesar.


\>c2=povobject("mycube",povlook(yellow),translate=[1,1,1], ...  
\>     rotate=xrotate(10°)+yrotate(10°), scale=1.2);


Kubus kuning menjadi objek pemotong.


\>writeln(povdifference(c1,c2));


Selisih c1 dan c2 ditulis ke berkas.


Tambahkan tiga sumbu.


\>writeAxis(-1.2,1.2,axis=1); ...  
\>   writeAxis(-1.2,1.2,axis=2); ...  
\>   writeAxis(-1.2,1.2,axis=4); ...  
\>   povend();


![images/TugasAplikom5Alvina25030630110-085.png](images/TugasAplikom5Alvina25030630110-085.png)

Salah satu sudut kubus merah terpotong, dan bidang potongnya berwarna kuning.


# Fungsi Implisit pada POV-Ray

POV-Ray dapat menggambar himpunan f(x,y,z) = 0 dengan hasil yang lebih bagus. Sintaksnya berbeda: ekspresi
Maxima atau Euler tidak dapat langsung dipakai, dan pangkat ditulis dengan pow.


Pada POV-Ray, variabel Euler tidak dikenali di dalam string ekspresi, sehingga nilai c = d = 0,1 ditulis
langsung sebagai angka.


Perintahnya adalah sebagai berikut.


\>povstart(angle=70°,height=50°,zoom=4); ...  
\>   writeln(povsurface("(pow(pow(x,2)+pow(y,2)-pow(0.1,2),2)+pow(pow(z,2)-1,2))\*(pow(pow(y,2)+pow(z,2)-pow(0.1,2),2)+pow(pow(x,2)-1,2))\*(pow(pow(z,2)+pow(x,2)-pow(0.1,2),2)+pow(pow(y,2)-1,2))-0.1",povlook(red))); ...  
\>   povend();


![images/TugasAplikom5Alvina25030630110-086.png](images/TugasAplikom5Alvina25030630110-086.png)

\>povstart(angle=25°,height=10°); 

\>writeln(povsurface("pow(x,2)+pow(y,2)\*pow(z,2)-1",povlook(blue),povbox(-2,2,"")));

\>povend();


![images/TugasAplikom5Alvina25030630110-087.png](images/TugasAplikom5Alvina25030630110-087.png)

Permukaan x^2 + y^2 z^2 - 1 = 0 dipotong oleh kotak [-2,2]^3.


Permukaan implisit berikutnya juga memakai sintaks POV-Ray.


\>povstart(angle=70°,height=50°,zoom=4);

\>writeln(povsurface("pow(x,2)\*y-pow(y,3)-pow(z,2)",povlook(green))); ...  
\>   writeAxes(); ...  
\>   povend();


![images/TugasAplikom5Alvina25030630110-088.png](images/TugasAplikom5Alvina25030630110-088.png)

Permukaan x^2 y - y^3 - z^2 = 0 terdiri atas beberapa lembar yang bertemu di titik asal.


# Objek Mesh

Contoh ini memaksimumkan xy dengan syarat x+y = 1 dan memperlihatkan bahwa kurva ketinggian menyinggung kendala
di titik optimum. Menurut metode pengali Lagrange, di titik optimum berlaku persamaan berikut.


\>povstart(angle=-10°,center=[0.5,0.5,0.5],zoom=7);


Adegan dibuka.


Mesh terlalu besar untuk disimpan sebagai string biasa, sehingga povtriangles mendefinisikannya di berkas
POV-Ray dengan #declare. Fungsi ini juga menerima vektor normal.


\>x=0:0.02:1; y=x'; z=x\*y; vx=-y; vy=-x; vz=1;

\>mesh=povtriangles(x,y,z,"",vx,vy,vz);


Mesh permukaan z = xy terbentuk.


Dua cakram didefinisikan untuk diiriskan dengan permukaan.


\>cl=povdisc([0.5,0.5,0],[1,1,0],2); ...  
\>   ll=povdisc([0,0,1/4],[0,0,1],2);


Cakram kendala dan cakram ketinggian z = 1/4.


Tulis permukaan dikurangi kedua cakram.


\>writeln(povdifference(mesh,povunion([cl,ll]),povlook(green)));


Permukaan utama berwarna hijau.


Tulis kedua irisan.


\>writeln(povintersection([mesh,cl],povlook(red))); ...  
\>   writeln(povintersection([mesh,ll],povlook(gray)));


Garis kendala merah dan garis ketinggian abu-abu.


Tulis titik maksimum.


\>writeln(povpoint([1/2,1/2,1/4],povlook(gray),size=2\*defaultpointsize));


Titik (1/2, 1/2, 1/4) ditandai.


Tambahkan sumbu dan selesaikan.


\>writeAxes(0,1,0,1,0,1,d=0.015); ...  
\>   povend();


![images/TugasAplikom5Alvina25030630110-089.png](images/TugasAplikom5Alvina25030630110-089.png)

Kurva merah dan garis ketinggian abu-abu bersinggungan di titik maksimum, sesuai dengan metode Lagrange.


# Anaglif pada POV-Ray

Untuk anaglif, POV-Ray dijalankan dua kali dari posisi kamera berbeda. Dua berkas PNG yang dihasilkan
digabungkan dengan loadanaglyph. Fungsi pov3d menyediakan sakelar &gt;anaglyph.


\>pov3d("-exp(-x^2-y^2)/2",r=2,height=45°,\>anaglyph, ...  
\>     center=[0,0,0.5],zoom=3.5);


![images/TugasAplikom5Alvina25030630110-090.png](images/TugasAplikom5Alvina25030630110-090.png)

Permukaan lonceng terbalik dalam bentuk anaglif.


Untuk adegan berisi objek, pembuatan adegan dimasukkan ke dalam sebuah fungsi agar dapat dijalankan dua kali.
Fungsi povanaglyph mengurus seluruh prosesnya, dengan parameter gabungan povstart dan povend.


\>function myscene ...


      s=povsphere(povc,1);
      cl=povcylinder(-povz,povz,0.5);
      clx=povobject(cl,rotate=xrotate(90Â°));
      cly=povobject(cl,rotate=yrotate(90Â°));
      c=povbox([-1,-1,0],1);
      un=povunion([cl,clx,cly,c]);
      obj=povdifference(s,un,povlook(red));
      writeln(obj);
      writeAxes();
    endfunction
</pre>
\>povanaglyph("myscene",zoom=4.5);


    Variable Â not found!
    Use global or local variables defined in function %form.
    Error in degree
    myscene:
        clx=povobject(cl,rotate=xrotate(90Â°));
    Try "trace errors" to inspect local variables after errors.
    povanaglyph:
        scene$(args());

Bola yang dilubangi silinder pada tiga arah dan dipotong kotak.


# Mendefinisikan Objek Sendiri

Objek tidak terbatas pada yang disediakan EMT. Contoh ini membuat torus dengan perintah torus dari POV-Ray.
Torus selalu berpusat di titik asal.


\>function povdonat (r1,r2,look="") ...


      return "torus {"+r1+","+r2+look+"}";
    endfunction
</pre>
Fungsi povdonat tersedia.


\>t1=povdonat(0.8,0.2)


    torus {0.8,0.2}

Torus berjari-jari besar 0,8 dan jari-jari tabung 0,2.


Torus kedua dibuat dengan rotasi dan translasi.


\>t2=povobject(t1,rotate=xrotate(90°),translate=[0.8,0,0])


    object { torus {0.8,0.2}
     rotate 90 *x 
     translate &lt;0.8,0,0&gt;
     }

Kode objek kedua.


Kedua objek diletakkan dalam satu adegan dengan Phong shading. Perintah povend() memanggil POV-Ray. Jika ada
galat, gunakan povend(&lt;exit) agar jendela POV-Ray tetap terbuka. Berkas povray harus sudah dimuat dengan load
povray.


\>load povray;

\>povstart(center=[0.4,0,0],angle=0°,zoom=3.8,aspect=1.5); ...  
\>   writeln(povobject(t1,povlook(green,phong=1))); ...  
\>   writeln(povobject(t2,povlook(green,phong=1))); ...  
\>   povend(h=320,w=480);


    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Dua torus hijau saling mengait seperti mata rantai.


## Program Linear dalam 3D

Contoh berikut menyelesaikan program linear dan menampilkan daerah layak serta titik optimumnya.


Daerah layak adalah irisan setengah ruang yang berbentuk polihedron cembung. Jika nilai maksimum ada, nilai
tersebut dicapai pada suatu titik sudut.


\>A=[10,8,4;5,6,8;6,3,2;9,5,6];

\>b=[10,10,10,10]';

\>c=[1,1,1];


Data masalah disimpan.


Periksa apakah masalah memiliki solusi.


\>x=simplex(A,b,c,\>max,\>check)'


    [0,  1,  0.5]

Solusi optimum x = (0; 1; 0,5) dengan nilai maksimum 1,5.


Objek pertama adalah setengah ruang berikut.


\>function oneplane (a,b,look="") ...


      return povplane(a,b,look)
    endfunction
</pre>
Fungsi bidang tersedia.


Daerah layak adalah irisan semua setengah ruang dengan sebuah kubus.


\>function adm (A, b, r, look="") ...


      ol=[];
      loop 1 to rows(A); ol=ol|oneplane(A[#],b[#]); end;
      ol=ol|povbox([0,0,0],[r,r,r]);
      return povintersection(ol,look);
    endfunction
</pre>
Fungsi daerah layak tersedia.


Gambar adegannya. Lingkaran di sekitar optimum dibuat sebagai irisan bola dan bidang fungsi tujuan, panah
menunjukkan arah kenaikan fungsi tujuan, dan teks diperlakukan sebagai objek 3D yang posisi serta rotasinya
disesuaikan dengan arah pandang.


\>povstart(angle=120°,center=[0.5,0.5,0.5],zoom=3.5); ...  
\>   writeln(adm(A,b,2,povlook(green,0.4))); ...  
\>   writeAxes(0,1.3,0,1.6,0,1.5);

\>writeln(povintersection([povsphere(x,0.5),povplane(c,c.x')], ...  
\>     povlook(red,0.9)));

\>writeln(povarrow(x,c\*0.5,povlook(red)));

\>writeln(povtext("Linear Problem",[0,0.2,1.3],size=0.05,rotate=5°)); ...  
\>   povend();


    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Polihedron hijau adalah daerah layak, bidang lingkaran merah transparan menandai optimum, dan panah merah
menunjukkan arah vektor c.


Perintah tersebut dapat diubah menjadi:


\>povstart(angle=120°,center=[0.5,0.5,0.5],zoom=3.5); ...  
\>   writeln(adm(A,b,2,povlook(green,0.4))); ...  
\>   writeAxes(0,1.3,0,1.6,0,1.5); ...  
\>   writeln(povintersection([povsphere(x,0.5),povplane(c,c.x')],povlook(red,0.9))); ...  
\>   writeln(povarrow(x,c\*0.5,povlook(red))); ...  
\>   writeln(povtext("Linear Problem",[0,0.2,1.3],size=0.05,rotate=125°)); ...  
\>   povend();


    exec:
        return _exec(program,param,dir,print,hidden,wait);
    povray:
        exec(program,params,defaulthome);
    Try "trace errors" to inspect local variables after errors.
    povend:
        povray(file,w,h,aspect,exit); 

Sudut rotasi teks diubah menjadi 125 derajat agar tulisannya menghadap pengamat.


# Contoh Lain

Contoh POV-Ray lainnya tersedia di EMT:


* 
Examples/Dandelin Spheres

* 
Examples/Donat Math

* 
Examples/Trefoil Knot

* 
Examples/Optimization by Affine Scaling


# Contoh Soal dan Penyelesaiannya

Berikut contoh soal Kalkulus, Aljabar, Trigonometri, dan Aljabar Linear beserta penyelesaiannya.


## Soal 1 (Kalkulus): Paraboloida Eliptik

Soal. Gambarlah permukaan berikut dan tentukan bentuk kurva ketinggiannya.


Penyelesaian. Dengan z = k &gt; 0, diperoleh persamaan elips dengan setengah sumbu 2 akar k pada arah x dan 3 akar
k pada arah y. Nilai minimumnya 0 di titik asal.


\>plot3d("x^2/4+y^2/9",r=3,n=80,\>spectral,\>contour):


![images/TugasAplikom5Alvina25030630110-091.png](images/TugasAplikom5Alvina25030630110-091.png)

Permukaan berbentuk mangkuk yang lebih curam pada arah x. Garis konturnya elips yang memanjang pada arah y.


## Soal 2 (Kalkulus): Permukaan Pelana

Soal. Gambarlah permukaan berikut dan selidiki titik (0,0).


Penyelesaian. Turunan parsial pertamanya nol di (0,0). Diskriminan uji turunan kedua bernilai negatif, sehingga
(0,0) merupakan titik pelana.


\>plot3d("x^2-y^2",r=2,\>spectral,\>contour,n=80):


![images/TugasAplikom5Alvina25030630110-092.png](images/TugasAplikom5Alvina25030630110-092.png)

Permukaan naik pada arah x dan turun pada arah y.


## Soal 3 (Kalkulus): Nilai Ekstrem

Soal. Tentukan titik kritis fungsi berikut, klasifikasikan, lalu gambarkan.


Penyelesaian. Dari 3x^2 - 3y = 0 dan 3y^2 - 3x = 0 diperoleh titik (0,0) dan (1,1). Karena D(0,0) &lt; 0, titik
(0,0) adalah titik pelana. Karena D(1,1) &gt; 0 dan fxx &gt; 0, titik (1,1) adalah minimum lokal dengan nilai -1.


\>plot3d("x^3+y^3-3\*x\*y",a=-1,b=2,c=-1,d=2,n=80,\>spectral,\>contour,level=-1:0.25:3):


![images/TugasAplikom5Alvina25030630110-093.png](images/TugasAplikom5Alvina25030630110-093.png)

Kontur tertutup mengelilingi (1,1), sedangkan di sekitar (0,0) kontur berpola pelana.


## Soal 4 (Kalkulus): Bidang Singgung

Soal. Tentukan bidang singgung paraboloida berikut di titik dengan x = y = 0,5, lalu gambarkan keduanya.


Penyelesaian. Nilai f(0,5; 0,5) = 0,25, serta fx = fy = 0,5.


\>function plotsinggung ...


      x=-1:0.05:1; y=x';
      plot3d(x,y,0.5*x+0.5*y-0.25,<scale,<frame,>hue,color=orange);
      h=holding(1);
      plot3d(x,y,(x^2+y^2)/2,<scale,<frame,>hue,>contour);
      holding(h);
    endfunction
</pre>
\>framedplot("plotsinggung",[-1,1,-1,1,-1.3,1],angle=-30°,height=10°,zoom=2.8):


![images/TugasAplikom5Alvina25030630110-094.png](images/TugasAplikom5Alvina25030630110-094.png)

Bidang jingga menyentuh paraboloida di (0,5; 0,5; 0,25). Paraboloida berada di atas bidang karena selisihnya
((x-0,5)^2+(y-0,5)^2)/2 tidak pernah negatif.


## Soal 5 (Trigonometri): Identitas Hasil Kali

Soal. Gambarlah z = sin x cos y dan periksa identitas berikut secara visual.


Penyelesaian. Dengan menjumlahkan sin(x+y) dan sin(x-y), suku cos x sin y saling menghapus sehingga tersisa 2
sin x cos y. Identitas terbukti. Gambar hanya berfungsi sebagai ilustrasi.


\>plot3d("sin(x)\*cos(y)",r=pi,n=80,\>spectral,\>contour):


![images/TugasAplikom5Alvina25030630110-095.png](images/TugasAplikom5Alvina25030630110-095.png)

\>plot3d("(sin(x+y)+sin(x-y))/2",r=pi,n=80,\>spectral,\>contour):


![images/TugasAplikom5Alvina25030630110-096.png](images/TugasAplikom5Alvina25030630110-096.png)

Kedua perintah akan menghasilkan gambar yang sama, berupa bukit dan lembah yang berselang-seling dengan nilai
antara -1 dan 1.


## Soal 6 (Aljabar/Geometri Analitik): Ellipsoida

Soal. Gambarlah ellipsoida berikut.


Penyelesaian. Gunakan parameterisasi berikut. Substitusinya menghasilkan cos^2 s (cos^2 t + sin^2 t) + sin^2 s =
1.


\>t=linspace(0,2pi,80); s=linspace(-pi/2,pi/2,40)'; ...  
\>   plot3d(3\*cos(s)\*cos(t),2\*cos(s)\*sin(t),sin(s),\>hue,color=green,grid=10,zoom=3):


![images/TugasAplikom5Alvina25030630110-097.png](images/TugasAplikom5Alvina25030630110-097.png)

Setengah sumbunya 3, 2, dan 1 pada arah x, y, dan z.


## Soal 7 (Geometri Analitik): Hiperboloida Satu Lembar

Soal. Gambarlah permukaan berikut.


Penyelesaian. Karena cosh^2 v - sinh^2 v = 1, dipakai parameterisasi berikut.


\>u=linspace(0,2pi,60); v=linspace(-1.5,1.5,40)'; ...  
\>   plot3d(cosh(v)\*cos(u),cosh(v)\*sin(u),sinh(v),\>hue,color=orange,grid=10,zoom=3):


![images/TugasAplikom5Alvina25030630110-098.png](images/TugasAplikom5Alvina25030630110-098.png)

Bentuknya mirip menara pendingin, dengan pinggang berjari-jari 1 pada z = 0.


## Soal 8 (Kalkulus): Volume Benda Putar

Soal. Daerah di bawah kurva y = akar x untuk 0 sampai 4 diputar mengelilingi sumbu x. Gambarkan bendanya dan
hitung volumenya.


Penyelesaian. Gunakan metode cakram.


\>plot3d("sqrt(x)",a=0,b=4,rotate=1,\>hue,color=cyan):


![images/TugasAplikom5Alvina25030630110-099.png](images/TugasAplikom5Alvina25030630110-099.png)

Terbentuk paraboloida putar dengan sumbu x dan jari-jari ujung 2.


## Soal 9 (Kalkulus Vektor): Heliks dan Panjang Busur

Soal. Gambarlah kurva berikut dan hitung panjangnya.


Penyelesaian. Laju kurva bernilai tetap.


\>t=linspace(0,4pi,500); ...  
\>   plot3d(2\*cos(t),2\*sin(t),t/2,\>wire,linewidth=3,wirecolor=blue,zoom=3):


![images/TugasAplikom5Alvina25030630110-100.png](images/TugasAplikom5Alvina25030630110-100.png)

Heliks dua lilitan pada silinder berjari-jari 2.


## Soal 10 (Kalkulus): Torus

Soal. Gambarlah torus dengan jari-jari besar 3 dan jari-jari tabung 1, lalu hitung volume dan luasnya.


Penyelesaian. Teorema Pappus memberikan hasil berikut.


\>u=linspace(0,2pi,100); v=linspace(0,2pi,50)'; ...  
\>   plot3d((3+cos(v))\*cos(u),(3+cos(v))\*sin(u),sin(v),\>hue,color=red,grid=10,zoom=3.5):


![images/TugasAplikom5Alvina25030630110-101.png](images/TugasAplikom5Alvina25030630110-101.png)

Terbentuk permukaan berbentuk donat.


## Soal 11 (Aljabar Linear): Bidang pada Oktan Pertama

Soal. Gambarlah bagian bidang berikut yang berada pada oktan pertama.


Penyelesaian. Titik potong sumbunya (6,0,0), (0,4,0), dan (0,0,3). Segitiga ini diparameterkan dengan u dan v
pada [0,1]. Substitusi menunjukkan x/6 + y/4 + z/3 = 1.


\>u=linspace(0,1,20); v=linspace(0,1,20)'; ...  
\>   plot3d(6\*u\*(1-v),4\*v\*ones(size(u)),3\*(1-u)\*(1-v),\>hue,color=yellow,grid=5,zoom=3):


![images/TugasAplikom5Alvina25030630110-102.png](images/TugasAplikom5Alvina25030630110-102.png)

Tampak segitiga yang menghubungkan ketiga titik potong sumbu.


## Soal 12 (Geometri/Trigonometri): Kurva Viviani

Soal. Gambarlah perpotongan bola berjari-jari 2 dengan silinder berikut.


Penyelesaian. Parameterisasi berikut memenuhi persamaan silinder. Karena x^2+y^2 = 2+2cos t dan 4 sin^2(t/2) =
2-2cos t, jumlahnya 4 sehingga persamaan bola juga terpenuhi.


\>t=linspace(0,4pi,600); ...  
\>   plot3d(1+cos(t),sin(t),2\*sin(t/2),\>wire,linewidth=3,wirecolor=red,zoom=3):


![images/TugasAplikom5Alvina25030630110-103.png](images/TugasAplikom5Alvina25030630110-103.png)

Kurva berbentuk angka delapan yang melekat pada permukaan bola. Diperlukan t sampai 4pi agar kedua belahannya
tergambar.


