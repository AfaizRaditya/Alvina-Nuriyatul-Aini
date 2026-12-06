# Kalkulus dengan EMT
Nama: Alvina Nuriyatul Aini


NIM: 25030630110


Kelas: Matematika F


## Petunjuk Penggunaan Notebook

Letakkan kursor pada setiap baris perintah yang diawali tanda "&gt;" lalu
tekan ENTER secara berurutan dari awal sampai akhir. Urutan ini
penting karena beberapa perintah memakai definisi dari perintah
sebelumnya.


Keluaran pada contoh bawaan berasal dari notebook asli. Perintah
tambahan belum memiliki keluaran; keluarannya muncul setelah ditekan
ENTER. Catatan "Hasil yang diharapkan" pada perintah tambahan
diperoleh dari perhitungan matematis, bukan dari tampilan EMT.


## Ruang Lingkup Materi

Materi Kalkulus mencakup di antaranya:


* 
Fungsi (fungsi aljabar, trigonometri, eksponensial, logaritma,
* komposisi fungsi)


* 
Limit Fungsi,


* 
Turunan Fungsi,


* 
Integral Tak Tentu,


* 
Integral Tentu dan Aplikasinya,


* 
Barisan dan Deret (kekonvergenan barisan dan deret).


EMT (bersama Maxima) dapat digunakan untuk melakukan semua perhitungan
di dalam kalkulus, baik secara numerik maupun analitik (eksak).


## Mendefinisikan Fungsi

Fungsi f dari himpunan A ke himpunan B adalah aturan yang memasangkan
setiap x di A dengan tepat satu nilai f(x) di B. Himpunan A disebut
daerah asal (domain) dan himpunan semua nilai f(x) disebut daerah
hasil (range). Komposisi dua fungsi didefinisikan sebagai berikut.


Jenis fungsi yang sering muncul: polinom, rasional, akar,
trigonometri, eksponensial, logaritma, nilai mutlak, dan fungsi
sepotong-sepotong.


Terdapat beberapa cara mendefinisikan fungsi pada EMT, yakni:


* 
Menggunakan format nama_fungsi := rumus fungsi (untuk fungsi
* numerik),


* 
Menggunakan format nama_fungsi &amp;= rumus fungsi (untuk fungsi
* simbolik, namun dapat dihitung secara numerik),


* 
Menggunakan format nama_fungsi &amp;&amp;= rumus fungsi (untuk fungsi
* simbolik murni, tidak dapat dihitung langsung),


* 
Fungsi sebagai program EMT.


Setiap format harus diawali dengan perintah function (bukan sebagai
ekspresi).


Berikut adalah beberapa contoh cara mendefinisikan fungsi:


\>function f(x) := 2\*x^2+exp(sin(x)) // fungsi numerik


Catatan: Perintah := membuat fungsi numerik f(x)=2x^2+e^(sin x). Perintah definisi tidak
menampilkan keluaran. Domain fungsi ini semua bilangan real.


\>f(0), f(1), f(pi)


    1
    4.31977682472
    20.7392088022

Catatan: Tiga nilai dihitung sekaligus: f(0)=1 karena sin 0 = 0 dan e^0 = 1; f(1) sekitar
4,3198; f(pi) sekitar 20,7392.


\>f(a) // tidak dapat dihitung nilainya


    Variable or function a not found.
    Error in:
    f(a) // tidak dapat dihitung nilainya ...
       ^

Catatan: Muncul pesan "Variable or function a not found" (variabel atau fungsi a tidak
ditemukan). Fungsi numerik hanya menerima bilangan; a belum diberi nilai.


Berikutnya kita definisikan fungsi:


\>function g(x) := sqrt(x^2-3\*x)/(x+1)


Catatan: Fungsi g terdefinisi bila x^2-3x &gt;= 0 dan x tidak sama dengan -1, yaitu pada x &lt;= 0
(kecuali -1) atau x &gt;= 3.


\>g(3)


    0

Catatan: g(3)=0 karena pembilang sqrt(9-9) bernilai nol.


\>g(0)


    0

Catatan: g(0)=0 karena pembilang bernilai nol dan penyebut bernilai 1.


\>g(1) // kompleks, tidak dapat dihitung oleh fungsi numerik


    Floating point error!
    Error in sqrt
    Try "trace errors" to inspect local variables after errors.
    g:
        useglobal; return sqrt(x^2-3*x)/(x+1) 
    Error in:
    g(1) // kompleks, tidak dapat dihitung oleh fungsi numerik ...
        ^

Catatan: Pesan "Floating point error" (kesalahan bilangan titik-mengambang) muncul karena di
x=1 nilai di bawah akar adalah -2. Hasilnya bilangan kompleks, di luar domain fungsi real.


Penyelesaian: kurva f dan g digambar sebagai berikut. Definisi f dan g pada saat ini masih
definisi numerik di atas.


\>plot2d("f(x)",-3,3):


![images/TugasAplikom6Alvina25030630110-001.png](images/TugasAplikom6Alvina25030630110-001.png)

\>plot2d("g(x)",3,20):


![images/TugasAplikom6Alvina25030630110-002.png](images/TugasAplikom6Alvina25030630110-002.png)

Catatan: f berbentuk mirip parabola dengan osilasi kecil. g dimulai dari 0 di x=3 lalu naik
menuju 1.


\>f(g(5)) // komposisi fungsi


    2.20920171961

Catatan: Komposisi (f o g)(5) dihitung dari dalam: g(5)=sqrt(10)/6, kemudian hasilnya
dimasukkan ke f.


\>g(f(5))


    0.950898070639

Catatan: (g o f)(5) berbeda dengan (f o g)(5). Ini menunjukkan komposisi fungsi umumnya tidak
komutatif.


\>function h(x) := f(g(x)) // definisi komposisi fungsi 


Catatan: Komposisi disimpan sebagai fungsi baru h.


\>h(5) // sama dengan f(g(5))


    2.20920171961

Catatan: h(5) sama dengan f(g(5)), sehingga definisi h benar.


Berikut diplot kurva fungsi komposisi fungsi f dan g:


dan


bersama-sama kurva fungsi f dan g dalam satu bidang koordinat.


Penyelesaian: h(x)=f(g(x)) dan u(x)=g(f(x)) digambar bersama f dan g. Karena g(x) hanya real
untuk x&lt;=0 atau x&gt;=3, grafik digambar pada [3,8].


\>function u(x) := g(f(x))

\>plot2d(["f(x)","g(x)","h(x)","u(x)"],3,8,c=0,d=8,color=[black,blue,red,green]):


![images/TugasAplikom6Alvina25030630110-003.png](images/TugasAplikom6Alvina25030630110-003.png)

Catatan: h (merah) bernilai antara 1 dan 4, u (hijau) mendekati 1, g (biru) naik perlahan, dan
f (hitam) cepat keluar dari jendela gambar.


\>f(0:10) // nilai-nilai f(0), f(1), f(2), ..., f(10)


    [1,  4.31978,  10.4826,  19.1516,  32.4692,  50.3833,  72.7562,
    99.929,  130.69,  163.51,  200.58]

Catatan: Fungsi numerik menerima vektor 0:10 dan menghitung nilai elemen demi elemen.


\>fmap(0:10) // sama dengan f(0:10), berlaku untuk semua fungsi


    [1,  4.31978,  10.4826,  19.1516,  32.4692,  50.3833,  72.7562,
    99.929,  130.69,  163.51,  200.58]

Catatan: Akhiran map (fmap) memetakan fungsi ke setiap elemen vektor; hasilnya sama dengan
baris sebelumnya.


\>gmap(200:210)


    [0.987534,  0.987596,  0.987657,  0.987718,  0.987778,  0.987837,
    0.987896,  0.987954,  0.988012,  0.988069,  0.988126]

Catatan: Untuk x besar, nilai g(x) mendekati 1 dari bawah. Ini sesuai dengan limit g(x) di tak
hingga, yaitu 1.


Misalkan kita akan mendefinisikan fungsi


Fungsi tersebut tidak dapat didefinisikan sebagai fungsi numerik secara "inline" menggunakan
format :=, melainkan didefinisikan sebagai program. Perhatikan, kata "map" digunakan agar
fungsi dapat menerima vektor sebagai input, dan hasilnya berupa vektor. Jika tanpa kata "map"
fungsinya hanya dapat menerima input satu nilai.


\>function map f(x) ...


      if x>0 then return x^3
      else return x^2
      endif;
    endfunction
</pre>
Catatan: Fungsi sepotong-sepotong ditulis sebagai program. Kata map membuat fungsi dapat
menerima vektor.


\>f(1)


    1

Catatan: Karena 1&gt;0 digunakan rumus x^3, hasilnya 1.


\>f(-2)


    4

Catatan: Karena -2&lt;=0 digunakan rumus x^2, hasilnya 4.


\>f(-5:5)


    [25,  16,  9,  4,  1,  0,  1,  8,  27,  64,  125]

Catatan: Untuk x negatif dan nol keluarannya x^2, untuk x positif x^3.


\>aspect(1.5); plot2d("f(x)",-5,5):


![images/TugasAplikom6Alvina25030630110-004.png](images/TugasAplikom6Alvina25030630110-004.png)

Catatan: aspect(1.5) mengatur perbandingan lebar dan tinggi gambar. Grafik kontinu di x=0
karena kedua potongan bernilai 0.


\>function f(x) &= 2\*E^x // fungsi simbolik


    
                                        x
                                     2 E
    

Catatan: Operator &amp;= membuat fungsi simbolik yang dikenal Maxima dan tetap dapat dihitung
secara numerik.


\>$f(a) // nilai fungsi secara simbolik


$$2\,e^{a}$$Catatan: Awalan $ menampilkan hasil dalam format LaTeX; f(a)=2e^a tetap berbentuk simbol.


\>f(E) // nilai fungsi berupa bilangan desimal


    30.308524483

Catatan: f(E)=2e^e dihitung secara numerik, sekitar 30,3085.


\>$f(E), $float(%)


$$2\,e^{e}$$$$30.30852448295852$$Catatan: Maxima menampilkan bentuk eksak lalu nilai desimalnya dengan float.


\>function g(x) &= 3\*x+1


    
                                   3 x + 1
    

Catatan: Fungsi linear simbolik g(x)=3x+1.


\>function h(x) &= f(g(x)) // komposisi fungsi


    
                                     3 x + 1
                                  2 E
    

Catatan: Komposisi simbolik langsung disederhanakan menjadi h(x)=2e^(3x+1).


\>plot2d("h(x)",-1,1):


![images/TugasAplikom6Alvina25030630110-008.png](images/TugasAplikom6Alvina25030630110-008.png)

Catatan: Grafik h naik tajam karena merupakan fungsi eksponensial.


## Penyelesaian Latihan Fungsi

*** Soal 1: lima jenis fungsi dan komposisinya


\>function u1(x) := x^3-3\*x

\>function u2(x) := (x^2+1)/(x-2)

\>function u3(x) := 2\*sin(x)+cos(2\*x)

\>function u4(x) := log(x^2+1)

\>function u5(x) := exp(-x/2)

\>u1(2), u2(3), u3(0), u4(1), u5(2)


    2
    10
    1
    0.69314718056
    0.367879441171

Catatan: Hasil yang diharapkan: 2; 10; 1; 0,693147; 0,367879. Fungsi u2 tidak terdefinisi di
x=2.


\>u1(-2:2), u4(-2:2)


    [-2,  2,  0,  -2,  2]
    [1.60944,  0.693147,  0,  0.693147,  1.60944]

Catatan: Hasil yang diharapkan: u1 = [-2, 2, 0, -2, 2] dan u4 = [1,6094; 0,6931; 0; 0,6931;
1,6094]. u4 simetris karena fungsi genap.


\>plot2d("u1(x)",-3,3):


![images/TugasAplikom6Alvina25030630110-009.png](images/TugasAplikom6Alvina25030630110-009.png)

\>plot2d("u2(x)",-3,7,c=-20,d=25):


![images/TugasAplikom6Alvina25030630110-010.png](images/TugasAplikom6Alvina25030630110-010.png)

\>plot2d("u3(x)",-2pi,2pi):


![images/TugasAplikom6Alvina25030630110-011.png](images/TugasAplikom6Alvina25030630110-011.png)

\>plot2d(["u4(x)","u5(x)"],-3,3,color=[blue,red]):


![images/TugasAplikom6Alvina25030630110-012.png](images/TugasAplikom6Alvina25030630110-012.png)

Catatan: u1 mempunyai satu maksimum dan satu minimum lokal; u2 mempunyai asimtot tegak x=2; u3
periodik dengan periode 2 pi; u4 mempunyai minimum di 0 sedangkan u5 selalu turun.


\>u1(u5(0)), u4(u3(0))


    -2
    0.69314718056

Catatan: Hasil yang diharapkan: u1(u5(0))=u1(1)=-2 dan u4(u3(0))=u4(1)=0,693147.


\>plot2d(["u1(u5(x))","u4(u3(x))"],-2,4,color=[blue,red]):


![images/TugasAplikom6Alvina25030630110-013.png](images/TugasAplikom6Alvina25030630110-013.png)

Catatan: Grafik komposisi u1 o u5 (biru) dan u4 o u3 (merah).


*** Soal 2: fungsi dua variabel


\>function z2(x,y) := x^2+y^2

\>function w2(x,y) := sin(x)\*cos(y)

\>z2(1,2), w2(pi/2,0)


    5
    1

Catatan: Hasil yang diharapkan: 5 dan 1.


\>z2(0:3,1)


    [1,  2,  5,  10]

Catatan: Hasil yang diharapkan: [1, 2, 5, 10].


\>plot3d("x^2+y^2",r=2,\>hue):


![images/TugasAplikom6Alvina25030630110-014.png](images/TugasAplikom6Alvina25030630110-014.png)

\>plot3d("sin(x)\*cos(y)",r=pi,\>hue):


![images/TugasAplikom6Alvina25030630110-015.png](images/TugasAplikom6Alvina25030630110-015.png)

\>z2(w2(1,1),1)


    1.20670545261

Catatan: Permukaan pertama berbentuk paraboloid, permukaan kedua bergelombang. Baris terakhir
adalah komposisi, hasil yang diharapkan sekitar 1,2067.


# Menghitung Limit

## Uraian Materi: Limit Fungsi

Limit f(x) untuk x menuju c sama dengan L berarti nilai f(x) dapat dibuat sedekat mungkin
dengan L dengan mengambil x cukup dekat dengan c, tetapi tidak sama dengan c.


Limit ada jika dan hanya jika limit kiri dan limit kanan ada dan sama. Teorema apit: jika g(x)
&lt;= f(x) &lt;= h(x) di sekitar c dan limit g serta h sama dengan L, maka limit f juga L. Fungsi f
kontinu di c jika limit f(x) di c sama dengan f(c).


Perhitungan limit pada EMT dapat dilakukan dengan menggunakan fungsi Maxima, yakni "limit".
Fungsi "limit" dapat digunakan untuk menghitung limit fungsi dalam bentuk ekspresi maupun
fungsi yang sudah didefinisikan sebelumnya. Nilai limit dapat dihitung pada sebarang nilai atau
pada tak hingga (-inf, minf, dan inf). Limit kiri dan limit kanan juga dapat dihitung, dengan
cara memberi opsi "plus" atau "minus". Hasil limit dapat berupa nilai, "und" (tak definisi),
"ind" (tak tentu namun terbatas), "infinity" (kompleks tak hingga).


Perhatikan beberapa contoh berikut. Perhatikan cara menampilkan perhitungan secara lengkap,
tidak hanya menampilkan hasilnya saja.


\>$showev('limit(sqrt(x^2-3\*x)/(x+1),x,inf))


$$\lim_{x\rightarrow \infty }{\frac{\sqrt{x^2-3\,x}}{x+1}}=1$$Catatan: Derajat efektif pembilang dan penyebut sama-sama satu, sehingga limit di tak hingga
adalah perbandingan koefisiennya, yaitu 1.


\>$limit((x^3-13\*x^2+51\*x-63)/(x^3-4\*x^2-3\*x+18),x,3)


$$-\frac{4}{5}$$Catatan: Pembilang (x-3)^2(x-7) dan penyebut (x-3)^2(x+2). Setelah faktor persekutuan dicoret
diperoleh (x-7)/(x+2), yang di x=3 bernilai -4/5.


Fungsi tersebut diskontinu di titik x=3. Berikut adalah grafik fungsinya.


\>aspect(1.5); plot2d("(x^3-13\*x^2+51\*x-63)/(x^3-4\*x^2-3\*x+18)",0,4); plot2d(3,-4/5,\>points,style="ow",\>add):


![images/TugasAplikom6Alvina25030630110-018.png](images/TugasAplikom6Alvina25030630110-018.png)

Catatan: Titik terbuka di (3,-4/5) menandai diskontinuitas yang dapat dihapus: limit ada tetapi
fungsi tidak terdefinisi.


\>$limit(2\*x\*sin(x)/(1-cos(x)),x,0)


$$4$$Catatan: Karena 1-cos x mendekati x^2/2 dan sin x mendekati x, nilai limitnya 4.


Fungsi tersebut diskontinu di titik x=0. Berikut adalah grafik fungsinya.


\>plot2d("2\*x\*sin(x)/(1-cos(x))",-pi,pi); plot2d(0,4,\>points,style="ow",\>add):


![images/TugasAplikom6Alvina25030630110-020.png](images/TugasAplikom6Alvina25030630110-020.png)

Catatan: Grafik mendekati titik terbuka (0,4) dari kedua sisi.


\>$limit(cot(7\*h)/cot(5\*h),h,0)


$$\frac{5}{7}$$Catatan: cot(7h)/cot(5h)=tan(5h)/tan(7h), sehingga limitnya 5/7.


Fungsi tersebut juga diskontinu (karena tidak terdefinisi) di x=0. Berikut adalah grafiknya.


\>plot2d("cot(7\*x)/cot(5\*x)",-0.001,0.001); plot2d(0,5/7,\>points,style="ow",\>add):


![images/TugasAplikom6Alvina25030630110-022.png](images/TugasAplikom6Alvina25030630110-022.png)

Catatan: Jendela x sangat sempit sehingga terlihat nilai fungsi mendekati 5/7.


\>$showev('limit(((x/8)^(1/3)-1)/(x-8),x,8))


$$\lim_{x\rightarrow 8}{\frac{\frac{x^{\frac{1}{3}}}{2}-1}{x-8}}=
 \frac{1}{24}$$Catatan: Dengan pemisalan u=x^(1/3), bentuk ini menjadi limit selisih kubik; hasilnya 1/24.


\>plot2d("((x/8)^(1/3)-1)/(x-8)",1,15); plot2d(8,1/24,\>points,style="ow",\>add):


![images/TugasAplikom6Alvina25030630110-024.png](images/TugasAplikom6Alvina25030630110-024.png)

Catatan: Grafik mendekati titik (8, 1/24).


\>$showev('limit(1/(2\*x-1),x,0))


$$\lim_{x\rightarrow 0}{\frac{1}{2\,x-1}}=-1$$Catatan: Fungsi kontinu di x=0, sehingga limit sama dengan substitusi langsung: -1.


\>plot2d("1/(2\*x-1)",-0.4,0.4); plot2d(0,-1,\>points,style="ow",\>add):


![images/TugasAplikom6Alvina25030630110-026.png](images/TugasAplikom6Alvina25030630110-026.png)

Catatan: Kurva melalui (0,-1).


\>$showev('limit((x^2-3\*x-10)/(x-5),x,5))


$$\lim_{x\rightarrow 5}{\frac{x^2-3\,x-10}{x-5}}=7$$Catatan: x^2-3x-10=(x-5)(x+2), sehingga limitnya 7.


\>plot2d("(x^2-3\*x-10)/(x-5)",3,7); plot2d(5,7,\>points,style="ow",\>add):


![images/TugasAplikom6Alvina25030630110-028.png](images/TugasAplikom6Alvina25030630110-028.png)

Catatan: Grafik berupa garis y=x+2 dengan lubang di (5,7).


\>$showev('limit(sqrt(x^2+x)-x,x,inf))


$$\lim_{x\rightarrow \infty }{\sqrt{x^2+x}-x}=\frac{1}{2}$$Catatan: Setelah dikalikan bentuk sekawan diperoleh x/(sqrt(x^2+x)+x), yang menuju 1/2.


\>plot2d("sqrt(x^2+x)-x",0,100):


![images/TugasAplikom6Alvina25030630110-030.png](images/TugasAplikom6Alvina25030630110-030.png)

Catatan: Grafik mendatar mendekati 0,5.


\>$showev('limit(abs(x-1)/(x-1),x,1,minus))


$$\lim_{x\uparrow 1}{\frac{\left| x-1\right| }{x-1}}=-1$$Catatan: Limit kiri bernilai -1 karena untuk x&lt;1 berlaku |x-1|=-(x-1).


Penyelesaian limit kanan:


\>$showev('limit(abs(x-1)/(x-1),x,1,plus))


$$\lim_{x\downarrow 1}{\frac{\left| x-1\right| }{x-1}}=1$$Catatan: Hasil yang diharapkan: 1. Karena limit kiri (-1) berbeda dengan limit kanan (1), limit
di x=1 tidak ada.


\>plot2d("abs(x-1)/(x-1)",-1,3,c=-2,d=2):


![images/TugasAplikom6Alvina25030630110-033.png](images/TugasAplikom6Alvina25030630110-033.png)

Catatan: Terlihat lompatan dari -1 ke 1.


\>$showev('limit(sin(x)/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{\sin x}{x}}=1$$Catatan: Limit trigonometri dasar: sin x / x menuju 1.


\>plot2d("sin(x)/x",-pi,pi); plot2d(0,1,\>points,style="ow",\>add):


![images/TugasAplikom6Alvina25030630110-035.png](images/TugasAplikom6Alvina25030630110-035.png)

Catatan: Grafik mendekati titik terbuka (0,1).


\>$showev('limit(sin(x^3)/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{\sin x^3}{x}}=0$$Catatan: sin(x^3) berperilaku seperti x^3, sehingga hasil bagi dengan x berperilaku seperti x^2
dan menuju 0.


\>plot2d("sin(x^3)/x",-1.5,1.5); plot2d(0,0,\>points,style="ow",\>add):


![images/TugasAplikom6Alvina25030630110-037.png](images/TugasAplikom6Alvina25030630110-037.png)

Catatan: Grafik mendekati (0,0).


\>$showev('limit(log(x), x, minf))


$$\lim_{x\rightarrow  -\infty }{\log x}={\it infinity}$$Catatan: Logaritma bilangan negatif bernilai kompleks dan modulusnya membesar tanpa batas,
sehingga Maxima menjawab infinity (tak hingga kompleks).


\>$showev('limit((-2)^x,x, inf))


$$\lim_{x\rightarrow \infty }{\left(-2\right)^{x}}={\it infinity}$$Catatan: (-2)^x berganti-ganti tanda atau bernilai kompleks dengan modulus membesar; hasilnya
infinity.


\>$showev('limit(t-sqrt(2-t),t,2,minus))


$$\lim_{t\uparrow 2}{t-\sqrt{2-t}}=2$$Catatan: Limit kiri di t=2 sama dengan 2.


\>$showev('limit(t-sqrt(2-t),t,2,plus))


$$\lim_{t\downarrow 2}{t-\sqrt{2-t}}=2$$Catatan: Maxima juga memberi 2 untuk limit kanan, tetapi untuk t&gt;2 nilai fungsi kompleks.
Sebagai fungsi real, limit kanan tidak ada.


\>$showev('limit(t-sqrt(2-t),t,5,plus)) // Perhatikan hasilnya


$$\lim_{t\downarrow 5}{t-\sqrt{2-t}}=5-\sqrt{3}\,i$$Catatan: Hasilnya 5-sqrt(3)i, bilangan kompleks, karena sqrt(2-5)=sqrt(3)i.


\>plot2d("x-sqrt(2-x)",0,2):


![images/TugasAplikom6Alvina25030630110-043.png](images/TugasAplikom6Alvina25030630110-043.png)

Catatan: Grafik hanya digambar pada [0,2], bagian dari domain real t&lt;=2.


\>$showev('limit((x^2-9)/(2\*x^2-5\*x-3),x,3))


$$\lim_{x\rightarrow 3}{\frac{x^2-9}{2\,x^2-5\,x-3}}=\frac{6}{7}$$Catatan: Faktorisasi (x-3)(x+3)/((x-3)(2x+1)) memberi limit 6/7.


\>plot2d("(x^2-9)/(2\*x^2-5\*x-3)",1,5); plot2d(3,6/7,\>points,style="ow",\>add):


![images/TugasAplikom6Alvina25030630110-045.png](images/TugasAplikom6Alvina25030630110-045.png)

Catatan: Lubang berada di (3, 6/7).


\>$showev('limit((1-cos(x))/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{1-\cos x}{x}}=0$$Catatan: 1-cos x berperilaku seperti x^2/2, sehingga limitnya 0.


\>plot2d("(1-cos(x))/x",-pi,pi); plot2d(0,0,\>points,style="ow",\>add):


![images/TugasAplikom6Alvina25030630110-047.png](images/TugasAplikom6Alvina25030630110-047.png)

Catatan: Grafik melalui titik asal dari kedua sisi.


\>$showev('limit((x^2+abs(x))/(x^2-abs(x)),x,0))


$$\lim_{x\rightarrow 0}{\frac{\left| x\right| +x^2}{x^2-\left| x
 \right| }}=-1$$Catatan: Dekat 0 suku |x| lebih dominan daripada x^2, sehingga limitnya -1.


\>plot2d("(x^2+abs(x))/(x^2-abs(x))",-0.8,0.8); plot2d(0,-1,\>points,style="ow",\>add):


![images/TugasAplikom6Alvina25030630110-049.png](images/TugasAplikom6Alvina25030630110-049.png)

Catatan: Grafik simetris dan mendekati -1.


\>$showev('limit((1+1/x)^x,x,inf))


$$\lim_{x\rightarrow \infty }{\left(\frac{1}{x}+1\right)^{x}}=e$$Catatan: Ini adalah definisi bilangan e.


\>plot2d("(1+1/x)^x",0,1000):


![images/TugasAplikom6Alvina25030630110-051.png](images/TugasAplikom6Alvina25030630110-051.png)

Catatan: Grafik naik cepat lalu mendatar mendekati e = 2,71828...


\>$showev('limit((1+k/x)^x,x,inf))


$$\lim_{x\rightarrow \infty }{\left(\frac{k}{x}+1\right)^{x}}=e^{k}$$Catatan: Dengan parameter k diperoleh e^k.


\>$showev('limit((1+x)^(1/x),x,0))


$$\lim_{x\rightarrow 0}{\left(x+1\right)^{\frac{1}{x}}}=e$$Catatan: Bentuk lain definisi e, dengan substitusi x menjadi 1/x.


\>plot2d("(1+x)^(1/x)",-0.5,0.5); plot2d(0,E,\>points,style="ow",\>add):


![images/TugasAplikom6Alvina25030630110-054.png](images/TugasAplikom6Alvina25030630110-054.png)

Catatan: Grafik mendekati (0,e).


\>$showev('limit((x/(x+k))^x,x,inf))


$$\lim_{x\rightarrow \infty }{\left(\frac{x}{x+k}\right)^{x}}=e^ {- k
  }$$Catatan: x/(x+k) adalah kebalikan dari 1+k/x, sehingga limitnya e^(-k).


\>$showev('limit((E^x-E^2)/(x-2),x,2))


$$\lim_{x\rightarrow 2}{\frac{e^{x}-e^2}{x-2}}=e^2$$Catatan: Ini adalah turunan e^x di x=2, yaitu e^2.


\>plot2d("(E^x-E^2)/(x-2)",1,3); plot2d(2,E^2,\>points,style="ow",\>add):


![images/TugasAplikom6Alvina25030630110-057.png](images/TugasAplikom6Alvina25030630110-057.png)

Catatan: Grafik mendekati (2, e^2) sekitar (2; 7,389).


\>$showev('limit(sin(1/x),x,0))


$$\lim_{x\rightarrow 0}{\sin \left(\frac{1}{x}\right)}={\it ind}$$Catatan: Hasil ind (indefinite, tak tentu tetapi terbatas): fungsi berosilasi antara -1 dan 1
tanpa henti, sehingga limit tidak ada.


\>$showev('limit(sin(1/x),x,inf))


$$\lim_{x\rightarrow \infty }{\sin \left(\frac{1}{x}\right)}=0$$Catatan: Untuk x menuju tak hingga, 1/x menuju 0 sehingga sin(1/x) menuju 0.


\>plot2d("sin(1/x)",-0.001,0.001):


![images/TugasAplikom6Alvina25030630110-060.png](images/TugasAplikom6Alvina25030630110-060.png)

Catatan: Grafik berosilasi sangat rapat di sekitar 0, sesuai dengan hasil ind.


## Penyelesaian Latihan Limit

*** Soal 1: fungsi rasional


\>$showev('limit((x^3-8)/(x^2-4),x,2)), $showev('limit((x^3-8)/(x^2-4),x,inf))


$$\lim_{x\rightarrow 2}{\frac{x^3-8}{x^2-4}}=3$$$$\lim_{x\rightarrow \infty }{\frac{x^3-8}{x^2-4}}=\infty $$\>plot2d("(x^3-8)/(x^2-4)",0,4,c=0,d=6); plot2d(2,3,\>points,style="ow",\>add):


![images/TugasAplikom6Alvina25030630110-063.png](images/TugasAplikom6Alvina25030630110-063.png)

Catatan: Bentuk 0/0 diatasi dengan faktorisasi: (x^2+2x+4)/(x+2) di x=2 bernilai 3. Di tak
hingga pembilang lebih cepat tumbuh.


*** Soal 2: fungsi akar


\>$showev('limit((sqrt(x+4)-2)/x,x,0)), $showev('limit((sqrt(x+4)-2)/x,x,inf))


$$\lim_{x\rightarrow 0}{\frac{\sqrt{x+4}-2}{x}}=\frac{1}{4}$$$$\lim_{x\rightarrow \infty }{\frac{\sqrt{x+4}-2}{x}}=0$$\>plot2d("(sqrt(x+4)-2)/x",-3,10); plot2d(0,1/4,\>points,style="ow",\>add):


![images/TugasAplikom6Alvina25030630110-066.png](images/TugasAplikom6Alvina25030630110-066.png)

Catatan: Perkalian dengan sekawan memberi 1/(sqrt(x+4)+2).


*** Soal 3: fungsi trigonometri


\>$showev('limit(tan(3\*x)/sin(2\*x),x,0))


$$\lim_{x\rightarrow 0}{\frac{\tan \left(3\,x\right)}{\sin \left(2\,x
 \right)}}=\frac{3}{2}$$\>plot2d("tan(3\*x)/sin(2\*x)",-0.4,0.4); plot2d(0,3/2,\>points,style="ow",\>add):


![images/TugasAplikom6Alvina25030630110-068.png](images/TugasAplikom6Alvina25030630110-068.png)

Catatan: Karena tan 3x mendekati 3x dan sin 2x mendekati 2x, hasilnya 3/2. Di tak hingga limit
tidak ada karena fungsinya periodik.


*** Soal 4: fungsi eksponensial


\>$showev('limit((E^(2\*x)-1)/x,x,0)), $showev('limit((E^(2\*x)-1)/x,x,minf))


$$\lim_{x\rightarrow 0}{\frac{e^{2\,x}-1}{x}}=2$$$$\lim_{x\rightarrow  -\infty }{\frac{e^{2\,x}-1}{x}}=0$$\>plot2d("(E^(2\*x)-1)/x",-3,1); plot2d(0,2,\>points,style="ow",\>add):


![images/TugasAplikom6Alvina25030630110-071.png](images/TugasAplikom6Alvina25030630110-071.png)

Catatan: Limit di 0 adalah turunan e^(2x) di 0.


*** Soal 5: fungsi logaritma


\>$showev('limit(log(x)/x,x,inf)), $showev('limit(x\*log(x),x,0,plus))


$$\lim_{x\rightarrow \infty }{\frac{\log x}{x}}=0$$$$\lim_{x\downarrow 0}{x\,\log x}=0$$\>plot2d("log(x)/x",0.5,50):


![images/TugasAplikom6Alvina25030630110-074.png](images/TugasAplikom6Alvina25030630110-074.png)

\>plot2d("x\*log(x)",0.001,2):


![images/TugasAplikom6Alvina25030630110-075.png](images/TugasAplikom6Alvina25030630110-075.png)

Catatan: Logaritma tumbuh lebih lambat daripada pangkat x mana pun.


*** Soal 6 (teorema apit)


\>$showev('limit(x^2\*sin(1/x),x,0))


$$\lim_{x\rightarrow 0}{\sin \left(\frac{1}{x}\right)\,x^2}=0$$\>plot2d(["x^2\*sin(1/x)","x^2","-x^2"],-0.3,0.3,color=[black,red,red]):


![images/TugasAplikom6Alvina25030630110-077.png](images/TugasAplikom6Alvina25030630110-077.png)

Catatan: Kurva terjepit di antara dua parabola yang menuju 0.


# Turunan Fungsi

## Uraian Materi: Turunan

Turunan f di x adalah laju perubahan sesaat, atau gradien garis singgung kurva y=f(x). Aturan
dasarnya:


Titik stasioner memenuhi f'(x)=0. Fungsi naik bila f'(x)&gt;0 dan turun bila f'(x)&lt;0. Jika f'(c)=0
dan f''(c)&gt;0 maka c minimum lokal; jika f''(c)&lt;0 maka maksimum lokal.


Definisi turunan:


Berikut adalah contoh-contoh menentukan turunan fungsi dengan menggunakan definisi turunan
(limit).


\>$showev('limit(((x+h)^2-x^2)/h,h,0)) // turunan x^2


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^2-x^2}{h}}=2\,x$$Catatan: Definisi turunan memberi turunan x^2 sama dengan 2x.


\>p &= expand((x+h)^2-x^2)|simplify; $p //pembilang dijabarkan dan disederhanakan


$$2\,h\,x+h^2$$Catatan: Pembilang selisih dijabarkan menjadi 2hx+h^2.


\>q &=ratsimp(p/h); $q // ekspresi yang akan dihitung limitnya disederhanakan


$$2\,x+h$$Catatan: Setelah dibagi h diperoleh 2x+h.


\>$limit(q,h,0) // nilai limit sebagai turunan


$$2\,x$$Catatan: Limit h menuju 0 memberi 2x.


\>$showev('limit(((x+h)^n-x^n)/h,h,0)) // turunan x^n


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^{n}-x^{n}}{h}}=n\,x^{n
 -1}$$Catatan: Hasilnya n x^(n-1), yaitu aturan pangkat.


Penjelasan: dengan teorema binomial,


Semua suku selain yang pertama memuat faktor h sehingga hilang pada limit.


\>$showev('limit((sin(x+h)-sin(x))/h,h,0)) // turunan sin(x)


$$\lim_{h\rightarrow 0}{\frac{\sin \left(x+h\right)-\sin x}{h}}=\cos 
 x$$Catatan: Hasilnya cos x.


Penjelasan: dengan rumus jumlah dua sudut,


\>$showev('limit((log(x+h)-log(x))/h,h,0)) // turunan log(x)


$$\lim_{h\rightarrow 0}{\frac{\log \left(x+h\right)-\log x}{h}}=
 \frac{1}{x}$$Catatan: Hasilnya 1/x.


Penjelasan: dengan sifat logaritma,


\>$showev('limit((1/(x+h)-1/x)/h,h,0)) // turunan 1/x


$$\lim_{h\rightarrow 0}{\frac{\frac{1}{x+h}-\frac{1}{x}}{h}}=-\frac{1
 }{x^2}$$Catatan: Hasilnya -1/x^2.


\>$showev('limit((E^(x+h)-E^x)/h,h,0)) // turunan f(x)=e^x


    Answering "Is x an integer?" with "integer"
    Answering "Is x an integer?" with "integer"
    Answering "Is x an integer?" with "integer"
    Answering "Is x an integer?" with "integer"
    Answering "Is x an integer?" with "integer"
    Maxima is asking
    Acceptable answers are: yes, y, Y, no, n, N, unknown, uk
    Is x an integer?
    
    Use assume!
    Error in:
    $showev('limit((E^(x+h)-E^x)/h,h,0)) // turunan f(x)=e^x ...
                                         ^

Catatan: Maxima bertanya "Is x an integer?" (apakah x bilangan bulat?) lalu berhenti dengan
galat "Use assume!" (gunakan perintah assume).


Maxima bermasalah dengan limit:


Oleh karena itu diperlukan trik khusus agar hasilnya benar.


\>$showev('limit((E^h-1)/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{e^{h}-1}{h}}=1$$Catatan: Limit dasar (e^h-1)/h = 1.


\>$showev('factor(E^(x+h)-E^x))


$${\it factor}\left(e^{x+h}-e^{x}\right)=\left(e^{h}-1\right)\,e^{x}$$Catatan: Faktorisasi memisahkan e^x dari bagian yang bergantung pada h.


\>$showev('limit(factor((E^(x+h)-E^x)/h),h,0)) // turunan f(x)=e^x


$$\left(\lim_{h\rightarrow 0}{\frac{e^{h}-1}{h}}\right)\,e^{x}=e^{x}$$Catatan: Setelah difaktorkan, Maxima berhasil: turunan e^x adalah e^x.


\>function f(x) &= x^x


    
                                       x
                                      x
    

Catatan: Mendefinisikan f(x)=x^x.


\>$showev('limit(f(x),x,0))


$$\lim_{x\rightarrow 0}{x^{x}}=1$$Catatan: Limit x^x di 0 (dari domain positif) adalah 1.


Grafik y = x^x untuk x positif:


\>plot2d("x^x",0.001,2):


![images/TugasAplikom6Alvina25030630110-090.png](images/TugasAplikom6Alvina25030630110-090.png)

Catatan: Kurva mendekati 1 di dekat x=0, mencapai minimum di x=1/e (sekitar 0,368), lalu naik
cepat.


\>$showev('limit((f(x+h)-f(x))/h,h,0)) // turunan f(x)=x^x


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^{x+h}-x^{x}}{h}}=
 {\it infinity}$$Catatan: Tanpa asumsi, Maxima memberi jawaban yang salah (infinity).


Di sini Maxima juga bermasalah terkait limit:


Dalam hal ini diperlukan asumsi nilai x.


\>&assume(x\>0); $showev('limit((f(x+h)-f(x))/h,h,0)) // turunan f(x)=x^x


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^{x+h}-x^{x}}{h}}=x^{x}
 \,\left(\log x+1\right)$$Catatan: Dengan asumsi x&gt;0, hasilnya benar: x^x (log x + 1).


Penjelasan: tulis x^x sebagai e pangkat x ln x, lalu gunakan aturan rantai.


\>&forget(x\>0) // jangan lupa, lupakan asumsi untuk kembali ke semula


    
                                   [x &gt; 0]
    

Catatan: Asumsi x&gt;0 dihapus kembali.


\>&forget(x<0)


    
                                   [x &lt; 0]
    

Catatan: Menghapus asumsi x&lt;0 bila ada.


\>&facts()


    
                                      []
    

Catatan: Daftar asumsi sudah kosong.


\>$showev('limit((asin(x+h)-asin(x))/h,h,0)) // turunan arcsin(x)


$$\lim_{h\rightarrow 0}{\frac{\arcsin \left(x+h\right)-\arcsin x}{h}}=
 \frac{1}{\sqrt{1-x^2}}$$Catatan: Turunan arcsin x adalah 1/sqrt(1-x^2).


Penjelasan: misalkan y = arcsin x, sehingga sin y = x. Dengan turunan implisit,


\>$showev('limit((tan(x+h)-tan(x))/h,h,0)) // turunan tan(x)


$$\lim_{h\rightarrow 0}{\frac{\tan \left(x+h\right)-\tan x}{h}}=
 \frac{1}{\cos ^2x}$$Catatan: Turunan tan x adalah 1/cos^2 x = sec^2 x.


Penjelasan: dengan rumus tan(x+h),


\>function f(x) &= sinh(x) // definisikan f(x)=sinh(x)


    
                                   sinh(x)
    

Catatan: Mendefinisikan fungsi sinus hiperbolik.


\>function df(x) &= limit((f(x+h)-f(x))/h,h,0); $df(x) // df(x) = f'(x)


$$\frac{e^ {- x }\,\left(e^{2\,x}+1\right)}{2}$$Catatan: Turunan dihitung lewat limit lalu disimpan sebagai fungsi df.


Hasilnya adalah cosh(x), karena


\>plot2d(["f(x)","df(x)"],-pi,pi,color=[blue,red]):


![images/TugasAplikom6Alvina25030630110-096.png](images/TugasAplikom6Alvina25030630110-096.png)

Catatan: Kurva biru adalah sinh x, kurva merah cosh x. Karena cosh x selalu positif, sinh x
selalu naik.


\>function f(x) &= sin(3\*x^5+7)^2


    
                                   2    5
                                sin (3 x  + 7)
    

Catatan: Fungsi komposisi yang memerlukan aturan rantai.


\>diff(f,3), diffc(f,3)


    1198.32948904
    1198.72863721

Catatan: diff menghitung turunan numerik dengan beda hingga, sedangkan diffc menggunakan
langkah kompleks yang jauh lebih teliti. Nilai eksaknya 1198,728637..., cocok dengan diffc.


\>$showev('diff(f(x),x))


$$\frac{d}{d\,x}\,\sin ^2\left(3\,x^5+7\right)=30\,x^4\,\cos \left(3
 \,x^5+7\right)\,\sin \left(3\,x^5+7\right)$$Catatan: Aturan rantai: 30 x^4 sin(3x^5+7) cos(3x^5+7).


\>$% with x=3


$${\it \%at}\left(\frac{d}{d\,x}\,\sin ^2\left(3\,x^5+7\right) , x=3
 \right)=2430\,\cos 736\,\sin 736$$Catatan: Substitusi x=3 ke turunan.


\>$float(%)


$${\it \%at}\left(\frac{d^{1.0}}{d\,x^{1.0}}\,\sin ^2\left(3.0\,x^5+
 7.0\right) , x=3.0\right)=1198.728637211748$$Catatan: Nilai desimal 1198,7286, sama dengan hasil diffc.


\>plot2d(f,0,3.1):


![images/TugasAplikom6Alvina25030630110-100.png](images/TugasAplikom6Alvina25030630110-100.png)

Catatan: Osilasi makin rapat karena argumen sinus tumbuh seperti x^5; di bagian kanan grafik
tampak hitam pekat.


\>function f(x) &=5\*cos(2\*x)-2\*x\*sin(2\*x) // mendifinisikan fungsi f


    
                          5 cos(2 x) - 2 x sin(2 x)
    

Catatan: Mendefinisikan f(x)=5cos 2x - 2x sin 2x.


\>function df(x) &=diff(f(x),x) // fd(x) = f'(x)


    
                         - 12 sin(2 x) - 4 x cos(2 x)
    

Catatan: Turunannya -12 sin 2x - 4x cos 2x.


\>$'f(1)=f(1), $float(f(1)), $'f(2)=f(2), $float(f(2)) // nilai f(1) dan f(2)


$$f\left(1\right)=5\,\cos 2-2\,\sin 2$$$$-3.899329036387075$$$$f\left(2\right)=5\,\cos 4-4\,\sin 4$$$$-0.2410081230863468$$Catatan: Diperoleh f(1)=5cos 2 - 2sin 2, sekitar -3,8993, dan f(2)=5cos 4 - 4sin 4, sekitar
-0,2410.


\>xp=solve("df(x)",1,2,0) // solusi f'(x)=0 pada interval [1, 2]


    1.35822987384

Catatan: Titik stasioner pada [1,2] adalah x sekitar 1,3582.


\>df(xp), f(xp) // cek bahwa f'(xp)=0 dan nilai ekstrim di titik tersebut


    0
    -5.67530133759

Catatan: Turunan bernilai 0 dan f sekitar -5,6753. Titik ini minimum lokal karena turunan
berubah dari negatif ke positif.


\>plot2d(["f(x)","df(x)"],0,2\*pi,color=[blue,red]): //grafik fungsi dan turunannya


![images/TugasAplikom6Alvina25030630110-105.png](images/TugasAplikom6Alvina25030630110-105.png)

Catatan: Setiap puncak dan lembah kurva biru (f) tepat berada di titik potong kurva merah (f')
dengan sumbu x.


Perhatikan titik-titik "puncak" grafik y=f(x) dan nilai turunan pada saat grafik fungsinya
mencapai titik "puncak" tersebut.


## Penyelesaian Latihan Turunan

Setiap fungsi diturunkan dengan tiga cara: definisi limit, perintah diff, dan langkah manual.


*** Soal 1: polinom


Manual: turunkan suku demi suku dengan aturan pangkat. Titik stasioner x=1 (maksimum, nilai 5)
dan x=3 (minimum, nilai 1).


\>function d1(x) &= x^3-6\*x^2+9\*x+1


    
                              3      2
                             x  - 6 x  + 9 x + 1
    

\>$showev('limit((d1(x+h)-d1(x))/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^3-6\,\left(x+h\right)^
 2-x^3+6\,x^2+9\,\left(x+h\right)-9\,x}{h}}=3\,x^2-12\,x+9$$\>function t1(x) &= diff(d1(x),x); $t1(x)


$$3\,x^2-12\,x+9$$\>plot2d(["d1(x)","t1(x)"],0,4,color=[blue,red]):


![images/TugasAplikom6Alvina25030630110-108.png](images/TugasAplikom6Alvina25030630110-108.png)

Catatan: Kurva merah memotong sumbu x di 1 dan 3.


*** Soal 2: fungsi rasional


\>function d2(x) &= x/(x^2+1)


    
                                      x
                                    ------
                                     2
                                    x  + 1
    

\>$showev('limit((d2(x+h)-d2(x))/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\frac{x+h}{\left(x+h\right)^2+1}-\frac{
 x}{x^2+1}}{h}}=\frac{1-x^2}{x^4+2\,x^2+1}$$\>function t2(x) &= ratsimp(diff(d2(x),x)); $t2(x)


$$\frac{1-x^2}{x^4+2\,x^2+1}$$\>plot2d(["d2(x)","t2(x)"],-4,4,color=[blue,red]):


![images/TugasAplikom6Alvina25030630110-111.png](images/TugasAplikom6Alvina25030630110-111.png)

Catatan: Maksimum di x=1 (nilai 1/2), minimum di x=-1 (nilai -1/2).


*** Soal 3: fungsi akar


\>function d3(x) &= sqrt(x^2+1)


    
                                       2
                                 sqrt(x  + 1)
    

\>$showev('limit((d3(x+h)-d3(x))/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\sqrt{\left(x+h\right)^2+1}-\sqrt{x^2+1
 }}{h}}=\frac{x}{\sqrt{x^2+1}}$$\>function t3(x) &= diff(d3(x),x); $t3(x)


$$\frac{x}{\sqrt{x^2+1}}$$\>plot2d(["d3(x)","t3(x)"],-4,4,color=[blue,red]):


![images/TugasAplikom6Alvina25030630110-114.png](images/TugasAplikom6Alvina25030630110-114.png)

Catatan: Turunan bernilai antara -1 dan 1; minimum fungsi di x=0.


*** Soal 4: hasil kali trigonometri


\>function d4(x) &= x\*sin(x)


    
                                   x sin(x)
    

\>$showev('limit((d4(x+h)-d4(x))/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)\,\sin \left(x+h\right)
 -x\,\sin x}{h}}=\sin x+x\,\cos x$$\>function t4(x) &= diff(d4(x),x); $t4(x)


$$\sin x+x\,\cos x$$\>plot2d(["d4(x)","t4(x)"],0,2\*pi,color=[blue,red]):


![images/TugasAplikom6Alvina25030630110-117.png](images/TugasAplikom6Alvina25030630110-117.png)

Catatan: Digunakan aturan hasil kali.


*** Soal 5: eksponensial dengan aturan rantai


\>function d5(x) &= E^(-x^2)


    
                                        2
                                     - x
                                    E
    

\>function t5(x) &= diff(d5(x),x); $t5(x)


$$-2\,x\,e^ {- x^2 }$$\>$showev('limit((E^(-2\*x\*h-h^2)-1)/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{e^{-2\,h\,x-h^2}-1}{h}}=-2\,x$$\>plot2d(["d5(x)","t5(x)"],-3,3,color=[blue,red]):


![images/TugasAplikom6Alvina25030630110-120.png](images/TugasAplikom6Alvina25030630110-120.png)

Catatan: Definisi limit: turunan sama dengan e^(-x^2) dikali limit (e^(-2xh-h^2)-1)/h = -2x.
Bentuk ini dipakai agar Maxima tidak mengalami kendala seperti pada e^x.


*** Contoh dari buku Kalkulus: masalah kotak terbuka


Soal: dari karton 24 cm x 9 cm dipotong persegi bersisi x di keempat pojok lalu dilipat menjadi
kotak tanpa tutup. Tentukan x agar volume maksimum.


\>function V(x) &= x\*(24-2\*x)\*(9-2\*x)


    
                            (9 - 2 x) (24 - 2 x) x
    

\>$solve(diff(V(x),x)=0,x)


$$\left[ x=9 , x=2 \right] $$\>V(2)


    200

\>plot2d("V(x)",0,4.5):


![images/TugasAplikom6Alvina25030630110-122.png](images/TugasAplikom6Alvina25030630110-122.png)

Catatan: Titik stasioner x=2 dan x=9. Hanya x=2 yang berada di domain, sehingga volume maksimum
200 cm kubik.


# Integral

## Uraian Materi: Integral

Fungsi F disebut antiturunan f jika F'(x)=f(x). Integral tentu didefinisikan sebagai limit
jumlah Riemann.


Teknik utama: substitusi dan integral parsial.


Penerapan: luas antara dua kurva, volume benda putar, panjang kurva, dan nilai rata-rata
fungsi.


EMT dapat digunakan untuk menghitung integral, baik integral tak tentu maupun integral tentu.
Untuk integral tak tentu (simbolik) sudah tentu EMT menggunakan Maxima, sedangkan untuk
perhitungan integral tentu EMT sudah menyediakan beberapa fungsi yang mengimplementasikan
algoritma kuadratur (perhitungan integral tentu menggunakan metode numerik).


Pada notebook ini akan ditunjukkan perhitungan integral tentu dengan menggunakan Teorema Dasar
Kalkulus:


Fungsi untuk menentukan integral adalah integrate. Fungsi ini dapat digunakan untuk menentukan,
baik integral tentu maupun tak tentu (jika fungsinya memiliki antiderivatif). Fungsi integrate
milik Maxima (diawali &amp; atau $) bekerja secara simbolik, sedangkan fungsi integrate milik Euler
dengan ekspresi dan batas angka bekerja secara numerik.


\>$showev('integrate(x^n,x))


    Answering "Is n equal to -1?" with "no"

$$\int {x^{n}}{\;dx}=\frac{x^{n+1}}{n+1}$$Catatan: Maxima menanyakan apakah n=-1; dengan jawaban "no" (tidak) diperoleh x^(n+1)/(n+1) +
C. Konstanta C tidak ditulis Maxima.


\>$showev('integrate(1/(1+x),x))


$$\int {\frac{1}{x+1}}{\;dx}=\log \left(x+1\right)$$Catatan: Antiturunannya log(x+1) + C; secara umum log|x+1| + C.


\>$showev('integrate(1/(1+x^2),x))


$$\int {\frac{1}{x^2+1}}{\;dx}=\arctan x$$Catatan: Antiturunannya arctan x + C.


\>$showev('integrate(1/sqrt(1-x^2),x))


$$\int {\frac{1}{\sqrt{1-x^2}}}{\;dx}=\arcsin x$$Catatan: Antiturunannya arcsin x + C.


\>$showev('integrate(sin(x),x,0,pi))


$$\int_{0}^{\pi}{\sin x\;dx}=2$$Catatan: Luas satu busur sinus pada [0,pi] adalah 2.


\>plot2d("sin(x)",0,2\*pi):


![images/TugasAplikom6Alvina25030630110-128.png](images/TugasAplikom6Alvina25030630110-128.png)

Catatan: Pada [0,2pi] luas di atas dan di bawah sumbu x saling meniadakan sehingga integralnya
nol.


\>$showev('integrate(sin(x),x,a,b))


$$\int_{a}^{b}{\sin x\;dx}=\cos a-\cos b$$Catatan: Teorema Dasar Kalkulus: cos a - cos b.


\>$showev('integrate(x^n,x,a,b))


    Answering "Is n positive, negative or zero?" with "positive"

$$\int_{a}^{b}{x^{n}\;dx}=\frac{b^{n+1}}{n+1}-\frac{a^{n+1}}{n+1}$$Catatan: Maxima menanyakan tanda n, lalu memberi hasil dengan batas a dan b.


\>$showev('integrate(x^2\*sqrt(2\*x+1),x))


$$\int {x^2\,\sqrt{2\,x+1}}{\;dx}=\frac{\left(2\,x+1\right)^{\frac{7
 }{2}}}{28}-\frac{\left(2\,x+1\right)^{\frac{5}{2}}}{10}+\frac{\left(
 2\,x+1\right)^{\frac{3}{2}}}{12}$$Catatan: Dapat diselesaikan dengan substitusi u=2x+1.


\>$showev('integrate(x^2\*sqrt(2\*x+1),x,0,2))


$$\int_{0}^{2}{x^2\,\sqrt{2\,x+1}\;dx}=\frac{2\,5^{\frac{5}{2}}}{21}-
 \frac{2}{105}$$Catatan: Integral tentu pada [0,2] dalam bentuk eksak.


\>$ratsimp(%)


$$\int_{0}^{2}{x^2\,\sqrt{2\,x+1}\;dx}=\frac{2\,5^{\frac{7}{2}}-2}{
 105}$$Catatan: ratsimp menyederhanakan menjadi satu pecahan.


\>$showev('integrate((sin(sqrt(x)+a)\*E^sqrt(x))/sqrt(x),x,0,pi^2))


$$\int_{0}^{\pi^2}{\frac{\sin \left(\sqrt{x}+a\right)\,e^{\sqrt{x}}}{
 \sqrt{x}}\;dx}=\left(-e^{\pi}-1\right)\,\sin a+\left(e^{\pi}+1
 \right)\,\cos a$$Catatan: Substitusi u=sqrt(x) menghasilkan integral yang dapat dihitung eksak.


\>$factor(%)


$$\int_{0}^{\pi^2}{\frac{\sin \left(\sqrt{x}+a\right)\,e^{\sqrt{x}}}{
 \sqrt{x}}\;dx}=\left(-e^{\pi}-1\right)\,\left(\sin a-\cos a\right)$$Catatan: Hasil difaktorkan agar lebih ringkas.


\>function map f(x) &= E^(-x^2)


    
                                        2
                                     - x
                                    E
    

Catatan: Mendefinisikan fungsi Gauss e^(-x^2).


\>$showev('integrate(f(x),x))


$$\int {e^ {- x^2 }}{\;dx}=\frac{\sqrt{\pi}\,\mathrm{erf}\left(x
 \right)}{2}$$Catatan: Hasilnya memuat fungsi galat erf, bukan fungsi elementer.


Fungsi f tidak memiliki antiturunan elementer; hasilnya dinyatakan dengan fungsi erf.


Catatan teori: fungsi galat didefinisikan dengan benar sebagai berikut.


Kita tidak dapat menggunakan teorema Dasar kalkulus untuk menghitung integral tentu fungsi
tersebut jika semua batasnya berhingga. Dalam hal ini dapat digunakan metode numerik (rumus
kuadratur).


Misalkan kita akan menghitung:


\>x=0:0.1:pi-0.1; plot2d(x,f(x+0.1),\>bar); plot2d("f(x)",0,pi,\>add):


![images/TugasAplikom6Alvina25030630110-137.png](images/TugasAplikom6Alvina25030630110-137.png)

Catatan: Diagram batang menggambarkan jumlah Riemann dengan titik ujung kanan.


Integral tentu


dapat dihampiri dengan jumlah luas persegi-persegi panjang di bawah kurva y=f(x) tersebut.
Langkah-langkahnya adalah sebagai berikut.


\>t &= makelist(a,a,0,pi-0.1,0.1); // t sebagai list untuk menyimpan nilai-nilai x


Catatan: Daftar titik partisi disimpan pada Maxima.


\>fx &= makelist(f(t[i]+0.1),i,1,length(t)); // simpan nilai-nilai f(x)


Catatan: Daftar nilai fungsi pada titik ujung kanan.


\>// jangan menggunakan x sebagai list, kecuali Anda pakar Maxima!


Catatan: Baris komentar sebagai pengingat; tidak ada perhitungan.


Hasilnya adalah:


Jumlah tersebut diperoleh dari hasil kali lebar sub-subinterval (=0.1) dan jumlah nilai-nilai
f(x) untuk x = 0.1, 0.2, 0.3, ..., 3.1.


\>0.1\*sum(f(x+0.1)) // cek langsung dengan perhitungan numerik EMT


    0.836219610253

Catatan: Jumlah Riemann kanan sekitar 0,8362. Nilai sebenarnya sekitar 0,8862. Hampiran lebih
kecil karena fungsi turun.


Untuk mendapatkan nilai integral tentu yang mendekati nilai sebenarnya, lebar sub-intervalnya
dapat diperkecil lagi, sehingga daerah di bawah kurva tertutup semuanya, misalnya dapat
digunakan lebar subinterval 0.001.


Penyelesaian percobaan dengan lebar subinterval 0,001:


\>x=0:0.001:pi-0.001; 0.001\*sum(f(x+0.001))


    0.885719054393

Catatan: Hasil yang diharapkan sekitar 0,8857, jauh lebih dekat ke nilai sebenarnya 0,886219
daripada hampiran dengan lebar 0,1.


\>integrate("exp(-x^2)",0,pi)


    0.886219059173

Catatan: Hasil yang diharapkan sekitar 0,886219.


Meskipun Maxima tidak dapat menyatakan dengan fungsi elementer integral tentu fungsi tersebut
untuk batas-batas yang berhingga, namun integral tersebut dapat dihitung secara eksak jika
batas-batasnya tak hingga. Ini adalah salah satu keajaiban di dalam matematika, yang terbatas
tidak dapat dihitung secara eksak, namun yang tak hingga malah dapat dihitung secara eksak.


\>$showev('integrate(f(x),x,0,inf))


$$\int_{0}^{\infty }{e^ {- x^2 }\;dx}=\frac{\sqrt{\pi}}{2}$$Catatan: Integral Gauss pada [0,tak hingga) bernilai tepat sqrt(pi)/2.


Bukti: misalkan I adalah integral tersebut. Kuadratkan, lalu pindah ke koordinat kutub.


Karena I positif, I sama dengan akar pi dibagi 2.


Berikut adalah contoh lain fungsi yang tidak memiliki antiderivatif, sehingga integral tentunya
hanya dapat dihitung dengan metode numerik.


\>function f(x) &= x^x


    
                                       x
                                      x
    

Catatan: Mendefinisikan x^x.


\>$showev('integrate(f(x),x,0,1))


$$\int_{0}^{1}{x^{x}\;dx}=\int_{0}^{1}{x^{x}\;dx}$$Catatan: Maxima mengembalikan integralnya apa adanya, tanda tidak ada antiturunan elementer.


\>x=0:0.1:1-0.01; plot2d(x,f(x+0.01),\>bar); plot2d("f(x)",0,1,\>add):


![images/TugasAplikom6Alvina25030630110-140.png](images/TugasAplikom6Alvina25030630110-140.png)

Catatan: Hampiran dengan persegi panjang pada [0,1].


Maxima gagal menghitung integral tentu tersebut secara langsung menggunakan perintah integrate.
Berikut kita lakukan seperti contoh sebelumnya untuk mendapat hasil atau pendekatan nilai
integral tentu tersebut.


\>t &= makelist(a,a,0,1-0.01,0.01);


Catatan: Titik partisi dengan lebar 0,01.


\>fx &= makelist(f(t[i]+0.01),i,1,length(t));


Catatan: Nilai fungsi pada titik ujung kanan; jumlahnya dikali 0,01 sekitar 0,7835.


perhatikan gambarnya.


Jawaban: hampiran 0,7835 cukup baik, sekitar dua angka desimal. Nilai integral yang lebih
teliti adalah 0,783431.


\>integrate("x^x",0,1)


    0.783430510712

Catatan: Hasil yang diharapkan sekitar 0,783431.


Sebelum melanjutkan, variabel Maxima t dan fx dibersihkan agar dapat dipakai kembali sebagai
simbol.


\>&kill(t,fx)


    
                                     done
    

\>function f(x) &= sin(3\*x^5+7)^2


    
                                   2    5
                                sin (3 x  + 7)
    

Catatan: Mendefinisikan fungsi yang berosilasi cepat.


\>integrate(f,0,1)


    0.542581176074

Catatan: Hasil numerik adaptif sekitar 0,5426 pada [0,1].


\>&showev('integrate(f(x),x,0,1))


    
             1                           1              pi
            /                      gamma(-) sin(14) sin(--)
            [     2    5                 5              10
            I  sin (3 x  + 7) dx = ------------------------
            ]                                  1/5
            /                              10 6
             0
           4/5                  1          4/5                  1
     - (((6    gamma_incomplete(-, 6 I) + 6    gamma_incomplete(-, - 6 I))
                                5                               5
                 4/5                    1
     sin(14) + (6    I gamma_incomplete(-, 6 I)
                                        5
        4/5                    1                       pi
     - 6    I gamma_incomplete(-, - 6 I)) cos(14)) sin(--) - 60)/120
                               5                       10
    

Catatan: Maxima memberi bentuk eksak dengan fungsi gamma tak lengkap.


\>&float(%)


    
             1.0
            /
            [       2      5
            I    sin (3.0 x  + 7.0) dx = 
            ]
            /
             0.0
    0.09820784258795788 - 0.008333333333333333
     (0.3090169943749474 (0.1367372182078336
     (4.192962712629476 I gamma__incomplete(0.2, 6.0 I)
     - 4.192962712629476 I gamma__incomplete(0.2, - 6.0 I))
     + 0.9906073556948704 (4.192962712629476 gamma__incomplete(0.2, 6.0 I)
     + 4.192962712629476 gamma__incomplete(0.2, - 6.0 I))) - 60.0)
    

Catatan: Evaluasi float di sini masih memuat gamma_incomplete kompleks sehingga tidak menjadi
satu bilangan. Gunakan hasil numerik integrate.


\>$showev('integrate(x\*exp(-x),x,0,1)) // Integral tentu (eksak)


$$\int_{0}^{1}{x\,e^ {- x }\;dx}=1-2\,e^ {- 1 }$$Catatan: Integral parsial memberi 1-2/e.


## Aplikasi Integral Tentu

\>plot2d("x^3-x",-0.1,1.1); plot2d("-x^2",\>add);  ...  
\>   b=solve("x^3-x+x^2",0.5); x=linspace(0,b,200); xi=flipx(x); ...  
\>   plot2d(x|xi,x^3-x|-xi^2,\>filled,style="|",fillcolor=1,\>add): // Plot daerah antara 2 kurva


![images/TugasAplikom6Alvina25030630110-142.png](images/TugasAplikom6Alvina25030630110-142.png)

Catatan: Daerah antara y=x^3-x dan y=-x^2 diarsir. Tiga baris perintah disambung dengan tanda
"...".


\>a=solve("x^3-x+x^2",0), b=solve("x^3-x+x^2",1) // absis titik-titik potong kedua kurva


    0
    0.61803398875

Catatan: Absis titik potong: 0 dan sekitar 0,6180.


\>integrate("(-x^2)-(x^3-x)",a,b) // luas daerah yang diarsir


    0.0758191713542

Catatan: Luas daerah sekitar 0,07582.


Hasil tersebut akan kita bandingkan dengan perhitungan secara analitik.


\>a &= solve((-x^2)-(x^3-x),x); $a // menentukan absis titik potong kedua kurva secara eksak


$$\left[ x=\frac{-\sqrt{5}-1}{2} , x=\frac{\sqrt{5}-1}{2} , x=0
  \right] $$Catatan: Akar eksaknya (-1-sqrt 5)/2, (-1+sqrt 5)/2, dan 0.


\>$showev('integrate(-x^2-x^3+x,x,0,(sqrt(5)-1)/2)) // Nilai integral secara eksak


$$\int_{0}^{\frac{\sqrt{5}-1}{2}}{-x^3-x^2+x\;dx}=\frac{13-5^{\frac{3
 }{2}}}{24}$$Catatan: Nilai eksak luas (13-5^(3/2))/24.


\>$float(%)


$$\int_{0.0}^{0.6180339887498949}{-1.0\,x^3-1.0\,x^2+x\;dx}=
 0.07581917135421037$$Catatan: Nilai desimalnya sama dengan hasil numerik.


## Panjang Kurva

Hitunglah panjang kurva berikut ini dan luas daerah di dalam kurva tersebut.


dengan


\>t=linspace(0,2pi,1000); r=1+sin(3\*t)/2; x=r\*cos(t); y=r\*sin(t); ...  
\>   plot2d(x,y,\>filled,fillcolor=red,style="/",r=1.5): // Kita gambar kurvanya terlebih dahulu


![images/TugasAplikom6Alvina25030630110-146.png](images/TugasAplikom6Alvina25030630110-146.png)

Catatan: Kurva polar berbentuk tiga kelopak.


\>function r(t) &= 1+sin(3\*t)/2; $'r(t)=r(t)


$$r\left(t\right)=\frac{\sin \left(3\,t\right)}{2}+1$$Catatan: Mendefinisikan jari-jari r(t).


\>function fx(t) &= r(t)\*cos(t); $'fx(t)=fx(t)


$${\it fx}\left(t\right)=\cos t\,\left(\frac{\sin \left(3\,t\right)}{
 2}+1\right)$$Catatan: Komponen x kurva parametrik.


\>function fy(t) &= r(t)\*sin(t); $'fy(t)=fy(t)


$${\it fy}\left(t\right)=\sin t\,\left(\frac{\sin \left(3\,t\right)}{
 2}+1\right)$$Catatan: Komponen y kurva parametrik.


\>function ds(t) &= trigreduce(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'ds(t)=ds(t)


$${\it ds}\left(t\right)=\frac{\sqrt{4\,\cos \left(6\,t\right)+4\,
 \sin \left(3\,t\right)+9}}{2}$$Catatan: Elemen panjang busur disederhanakan.


\>$integrate(ds(x),x,0,2\*pi) //panjang (keliling) kurva


$$\frac{\int_{0}^{2\,\pi}{\sqrt{4\,\cos \left(6\,x\right)+4\,\sin 
 \left(3\,x\right)+9}\;dx}}{2}$$Catatan: Maxima tidak dapat menyelesaikan integral secara eksak.


Maxima gagal melakukan perhitungan eksak integral tersebut.


Berikut kita hitung integralnya secara numerik dengan perintah EMT.


\>integrate("ds(x)",0,2\*pi)


    9.0749467823

Catatan: Secara numerik panjang kurva sekitar 9,0749.


## Spiral Logaritmik

\>a=0.1; plot2d("exp(a\*x)\*cos(x)","exp(a\*x)\*sin(x)",r=2,xmin=0,xmax=2\*pi):


![images/TugasAplikom6Alvina25030630110-152.png](images/TugasAplikom6Alvina25030630110-152.png)

Catatan: Gambar spiral logaritmik dengan a=0,1.


\>&kill(a) // hapus expresi a


    
                                     done
    

Catatan: Menghapus nilai a pada Maxima agar menjadi parameter simbolik.


\>function fx(t) &= exp(a\*t)\*cos(t); $'fx(t)=fx(t)


$${\it fx}\left(t\right)=e^{a\,t}\,\cos t$$Catatan: Komponen x spiral.


\>function fy(t) &= exp(a\*t)\*sin(t); $'fy(t)=fy(t)


$${\it fy}\left(t\right)=e^{a\,t}\,\sin t$$Catatan: Komponen y spiral.


\>function df(t) &= trigreduce(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'df(t)=df(t)


$${\it df}\left(t\right)=\sqrt{a^2+1}\,e^{a\,t}$$Catatan: Elemen busur sqrt(a^2+1) e^(at).


\>S &=integrate(df(t),t,0,2\*%pi); $S // panjang kurva (spiral)


$$\sqrt{a^2+1}\,\left(\frac{e^{2\,\pi\,a}}{a}-\frac{1}{a}\right)$$Catatan: Panjang busur satu putaran dalam parameter a.


\>S(a=0.1) // Panjang kurva untuk a=0.1


    8.78817491636

Catatan: Untuk a=0,1 panjangnya sekitar 8,7882.


Soal:


Tunjukkan bahwa keliling lingkaran dengan jari-jari r adalah K=2.pi.r.


Penyelesaian soal keliling lingkaran: dengan x=r cos t dan y=r sin t,


Berikut adalah contoh menghitung panjang parabola.


\>plot2d("x^2",xmin=-1,xmax=1):


![images/TugasAplikom6Alvina25030630110-157.png](images/TugasAplikom6Alvina25030630110-157.png)

Catatan: Grafik parabola pada [-1,1].


\>$showev('integrate(sqrt(1+diff(x^2,x)^2),x,-1,1))


$$\int_{-1}^{1}{\sqrt{4\,x^2+1}\;dx}=\frac{{\rm asinh}\; 2+2\,\sqrt{5
 }}{2}$$Catatan: Panjang eksak memuat fungsi asinh.


\>$float(%)


$$\int_{-1.0}^{1.0}{\sqrt{4.0\,x^2+1.0}\;dx}=2.957885715089195$$Catatan: Nilai desimal sekitar 2,9579.


\>x=-1:0.2:1; y=x^2; plot2d(x,y);  ...  
\>     plot2d(x,y,points=1,style="o#",add=1):


![images/TugasAplikom6Alvina25030630110-160.png](images/TugasAplikom6Alvina25030630110-160.png)

Catatan: Parabola dihampiri dengan ruas-ruas garis.


Panjang tersebut dapat dihampiri dengan menggunakan jumlah panjang ruas-ruas garis yang
menghubungkan titik-titik pada parabola tersebut.


\>i=1:cols(x)-1; sum(sqrt((x[i+1]-x[i])^2+(y[i+1]-y[i])^2))


    2.95191957027

Catatan: Panjang poligon sekitar 2,9519, sedikit lebih kecil daripada panjang kurva.


Percobaan dengan jarak titik yang lebih kecil:


\>x=-1:0.1:1; y=x^2; i=1:cols(x)-1; sum(sqrt((x[i+1]-x[i])^2+(y[i+1]-y[i])^2))


    2.95639479497

\>x=-1:0.01:1; y=x^2; i=1:cols(x)-1; sum(sqrt((x[i+1]-x[i])^2+(y[i+1]-y[i])^2))


    2.95787080795

Catatan: Hasil yang diharapkan sekitar 2,9564 lalu 2,9578, makin dekat ke 2,957886.


Hasilnya mendekati panjang yang dihitung secara eksak. Untuk mendapatkan hampiran yang cukup
akurat, jarak antar titik dapat diperkecil, misalnya 0.1, 0.05, 0.01, dan seterusnya.


## Koordinat Kartesius

Berikut diberikan contoh perhitungan panjang kurva menggunakan koordinat Kartesius. Kita akan
hitung panjang kurva dengan persamaan implisit:


\>z &= x^3+y^3-3\*x\*y; $z


$$y^3-3\,x\,y+x^3$$Catatan: Persamaan implisit daun Descartes (folium).


\>plot2d(z,r=2,level=0,n=100):


![images/TugasAplikom6Alvina25030630110-162.png](images/TugasAplikom6Alvina25030630110-162.png)

Catatan: Kurva level 0 adalah kurva folium.


Kita tertarik pada kurva di kuadran pertama.


\>plot2d(z,a=0,b=2,c=0,d=2,level=[-10;0],n=100,contourwidth=3,style="/"):


![images/TugasAplikom6Alvina25030630110-163.png](images/TugasAplikom6Alvina25030630110-163.png)

Catatan: Daerah di dalam simpal pada kuadran pertama diarsir.


Kita selesaikan persamaannya untuk x.


\>$z with y=l\*x, sol &= solve(%,x); $sol


$$l^3\,x^3+x^3-3\,l\,x^2$$$$\left[ x=\frac{3\,l}{l^3+1} , x=0 \right] $$Catatan: Substitusi y=lx memberi parameterisasi x=3l/(l^3+1).


Kita gunakan solusi tersebut untuk mendefinisikan fungsi dengan Maxima.


\>function f(l) &= rhs(sol[1]); $'f(l)=f(l)


$$f\left(l\right)=\frac{3\,l}{l^3+1}$$Catatan: Solusi pertama dijadikan fungsi f(l).


Fungsi tersebut juga dapat digunakan untuk menggambar kurvanya. Ingat, bahwa fungsi tersebut
adalah nilai x dan nilai y=l*x, yakni x=f(l) dan y=l*f(l).


\>plot2d(&f(x),&x\*f(x),xmin=-0.5,xmax=2,a=0,b=2,c=0,d=2,r=1.5):


![images/TugasAplikom6Alvina25030630110-167.png](images/TugasAplikom6Alvina25030630110-167.png)

Catatan: Kurva digambar secara parametrik.


Elemen panjang kurva adalah:


\>function ds(l) &= ratsimp(sqrt(diff(f(l),l)^2+diff(l\*f(l),l)^2)); $'ds(l)=ds(l)


$${\it ds}\left(l\right)=\frac{\sqrt{9\,l^8+36\,l^6-36\,l^5-36\,l^3+
 36\,l^2+9}}{\sqrt{l^{12}+4\,l^9+6\,l^6+4\,l^3+1}}$$Catatan: Elemen panjang busur dalam parameter l.


\>$integrate(ds(l),l,0,1)


$$\int_{0}^{1}{\frac{\sqrt{9\,l^8+36\,l^6-36\,l^5-36\,l^3+36\,l^2+9}
 }{\sqrt{l^{12}+4\,l^9+6\,l^6+4\,l^3+1}}\;dl}$$Catatan: Maxima tidak dapat menghitung secara eksak.


Integral tersebut tidak dapat dihitung secara eksak menggunakan Maxima. Kita hitung integral
tersebut secara numerik dengan Euler. Karena kurva simetris, kita hitung untuk nilai variabel
integrasi dari 0 sampai 1, kemudian hasilnya dikalikan 2.


\>2\*integrate("ds(x)",0,1)


    4.91748872168

Catatan: Dengan simetri, panjang simpal sekitar 4,9175.


\>2\*romberg(&ds(x),0,1)// perintah Euler lain untuk menghitung nilai hampiran integral yang sama


    4.91748872168

Catatan: Metode Romberg memberi nilai yang sama.


Perhitungan di atas dapat dilakukan untuk sebarang fungsi x dan y dengan mendefinisikan fungsi
EMT, misalnya kita beri nama panjangkurva. Fungsi ini selalu memanggil Maxima untuk menurunkan
fungsi yang diberikan.


\>function panjangkurva(fx,fy,a,b) ...


    ds=mxm("sqrt(diff(@fx,x)^2+diff(@fy,x)^2)");
    return romberg(ds,a,b);
    endfunction
</pre>
Catatan: Fungsi umum panjang kurva parametrik: Maxima menurunkan, Euler mengintegralkan secara
numerik.


\>panjangkurva("x","x^2",-1,1) // cek untuk menghitung panjang kurva parabola sebelumnya


    2.95788571509

Catatan: Hasil 2,9579 sama dengan nilai eksak parabola.


Bandingkan dengan nilai eksak di atas.


\>2\*panjangkurva(mxm("f(x)"),mxm("x\*f(x)"),0,1) // cek contoh terakhir, bandingkan hasilnya!


    4.91748872168

Catatan: Hasil 4,9175 sama dengan perhitungan folium sebelumnya.


Kita hitung panjang spiral Archimides berikut ini dengan fungsi tersebut.


\>plot2d("x\*cos(x)","x\*sin(x)",xmin=0,xmax=2\*pi,square=1):


![images/TugasAplikom6Alvina25030630110-170.png](images/TugasAplikom6Alvina25030630110-170.png)

Catatan: Gambar spiral Archimedes.


\>panjangkurva("x\*cos(x)","x\*sin(x)",0,2\*pi)


    21.2562941482

Catatan: Panjang satu putaran sekitar 21,2563.


Berikut kita definisikan fungsi yang sama namun dengan Maxima, untuk perhitungan eksak.


\>&kill(ds,x,fx,fy)


    
                                     done
    

Catatan: Membersihkan definisi lama.


\>function ds(fx,fy) &&= sqrt(diff(fx,x)^2+diff(fy,x)^2)


    
                               2              2
                      sqrt(diff (fy, x) + diff (fx, x))
    

Catatan: Operator &amp;&amp;= membuat fungsi simbolik murni.


\>sol &= ds(x\*cos(x),x\*sin(x)); $sol // Kita gunakan untuk menghitung panjang kurva terakhir di atas


$$\sqrt{\left(\cos x-x\,\sin x\right)^2+\left(\sin x+x\,\cos x\right)
 ^2}$$Catatan: Ekspresi elemen busur spiral Archimedes.


\>$sol | trigreduce | expand, $integrate(%,x,0,2\*pi), %()


$$\sqrt{x^2+1}$$$$\frac{{\rm asinh}\; \left(2\,\pi\right)+2\,\pi\,\sqrt{4\,\pi^2+1}}{
 2}$$    21.2562941482

Catatan: Hasil eksak (asinh(2pi)+2pi sqrt(4pi^2+1))/2 = 21,2563.


Hasilnya sama dengan perhitungan menggunakan fungsi EMT.


Berikut adalah contoh lain penggunaan fungsi Maxima tersebut.


\>plot2d("3\*x^2-1","3\*x^3-1",xmin=-1/sqrt(3),xmax=1/sqrt(3),square=1):


![images/TugasAplikom6Alvina25030630110-174.png](images/TugasAplikom6Alvina25030630110-174.png)

Catatan: Kurva simetris dengan titik runcing di (-1,-1).


\>sol &= radcan(ds(3\*x^2-1,3\*x^3-1)); $sol


$$3\,x\,\sqrt{9\,x^2+4}$$Catatan: Elemen busur 3x sqrt(9x^2+4), berlaku untuk x&gt;=0.


\>$showev('integrate(sol,x,0,1/sqrt(3))), $2\*float(%) // panjang kurva di atas


$$3\,\int_{0}^{\frac{1}{\sqrt{3}}}{x\,\sqrt{9\,x^2+4}\;dx}=3\,\left(
 \frac{7^{\frac{3}{2}}}{27}-\frac{8}{27}\right)$$$$6.0\,\int_{0.0}^{0.5773502691896258}{x\,\sqrt{9.0\,x^2+4.0}\;dx}=
 2.337835372767141$$Catatan: Karena simetri, panjang total adalah dua kali integral, sekitar 2,3378.


## Sikloid

Berikut kita akan menghitung panjang kurva lintasan (sikloid) suatu titik pada lingkaran yang
berputar ke kanan pada permukaan datar. Misalkan jari-jari lingkaran tersebut adalah r. Posisi
titik pusat lingkaran pada saat t adalah:


Misalkan posisi titik pada lingkaran tersebut mula-mula (0,0) dan posisinya pada saat t adalah:


Berikut kita plot lintasan tersebut dan beberapa posisi lingkaran ketika t=2 dan t=2 pi.


\>x &= r\*(t-sin(t))


    
                                r (t - sin(t))
    

Catatan: Komponen x sikloid dengan jari-jari r.


\>y &= r\*(1-cos(t))


    
                                r (1 - cos(t))
    

Catatan: Komponen y sikloid.


Berikut kita gambar sikloid untuk r=1.


Variabel x dan y baru saja dipakai sebagai ekspresi Maxima, sehingga harus dihapus sebelum x
digunakan sebagai variabel bebas.


\>&kill(x,y)


    
                                     done
    

\>ex &= x-sin(x); ey &= 1-cos(x); aspect(1);


Catatan: Sikloid dengan r=1; aspect(1) membuat skala gambar persegi.


\>plot2d(ex,ey,xmin=0,xmax=4pi,square=1); ...  
\>     plot2d("2+cos(x)","1+sin(x)",xmin=0,xmax=2pi,\>add,color=blue); ...  
\>     plot2d([2,ex(2)],[1,ey(2)],color=red,\>add); ...  
\>     plot2d(ex(2),ey(2),\>points,\>add,color=red); ...  
\>     plot2d("2pi+cos(x)","1+sin(x)",xmin=0,xmax=2pi,\>add,color=blue); ...  
\>     plot2d([2pi,ex(2pi)],[1,ey(2pi)],color=red,\>add);  ...  
\>     plot2d(ex(2pi),ey(2pi),\>points,\>add,color=red):


![images/TugasAplikom6Alvina25030630110-178.png](images/TugasAplikom6Alvina25030630110-178.png)

Catatan: Digambar sikloid dan posisi lingkaran penggelinding pada t=2 dan t=2pi beserta titik
lintasannya.


Berikut dihitung panjang lintasan untuk 1 putaran penuh. (Jangan salah menduga bahwa panjang
lintasan 1 putaran penuh sama dengan keliling lingkaran!)


\>ds &= radcan(sqrt(diff(ex,x)^2+diff(ey,x)^2)); $ds=trigsimp(ds) // elemen panjang kurva sikloid


$$\sqrt{\sin ^2x+\cos ^2x-2\,\cos x+1}=\sqrt{2-2\,\cos x}$$Catatan: Elemen busur sqrt(2-2cos x).


\>ds &= trigsimp(ds); $ds


$$\sqrt{2-2\,\cos x}$$Catatan: Bentuk sederhana disimpan kembali.


\>$showev('integrate(ds,x,0,2\*pi)) // hitung panjang sikloid satu putaran penuh


$$\int_{0}^{2\,\pi}{\sqrt{2-2\,\cos x}\;dx}=8$$Catatan: Panjang satu busur sikloid tepat 8, yaitu 8r.


\>integrate(mxm("ds"),0,2\*pi) // hitung secara numerik


    8

Catatan: Integrasi numerik juga memberi 8.


\>romberg(mxm("ds"),0,2\*pi) // cara lain hitung secara numerik


    8

Catatan: Metode Romberg memberi 8.


Perhatikan, seperti terlihat pada gambar, panjang sikloid lebih besar daripada keliling
lingkarannya, yakni:


## Kurvatur (Kelengkungan) Kurva

image: Osculating.png


Aslinya, kelengkungan kurva diferensiabel (yakni, kurva mulus yang tidak lancip) di titik P
didefinisikan melalui lingkaran oskulasi (yaitu, lingkaran yang melalui titik P dan terbaik
memperkirakan, paling banyak menyinggung kurva di sekitar P). Pusat dan radius kelengkungan
kurva di P adalah pusat dan radius lingkaran oskulasi. Kelengkungan adalah kebalikan dari
radius kelengkungan:


dengan R adalah radius kelengkungan. (Setiap lingkaran memiliki kelengkungan ini pada setiap
titiknya, dapat diartikan, setiap lingkaran berputar 2pi sejauh 2piR.) Definisi ini sulit
dimanipulasi dan dinyatakan ke dalam rumus untuk kurva umum. Oleh karena itu digunakan definisi
lain yang ekivalen.


## Definisi Kurvatur dengan Fungsi Parametrik Panjang Kurva

Setiap kurva diferensiabel dapat dinyatakan dengan persamaan parametrik terhadap panjang kurva
s:


dengan x dan y adalah fungsi riil yang diferensiabel, yang memenuhi:


Ini berarti bahwa vektor singgung


memiliki norm 1 dan merupakan vektor singgung satuan.


Apabila kurvanya memiliki turunan kedua, artinya turunan kedua x dan y ada, maka T'(s) ada.
Vektor ini merupakan normal kurva yang arahnya menuju pusat kurvatur, norm-nya merupakan nilai
kurvatur (kelengkungan):


Nilai


disebut jari-jari (radius) kelengkungan kurva.


Bilangan riil


disebut nilai kelengkungan bertanda.


Contoh: Akan ditentukan kurvatur lingkaran


\>fx &= r\*cos(t); fy &=r\*sin(t);


Catatan: Persamaan parametrik lingkaran.


\>&assume(t\>0,r\>0); s &=integrate(sqrt(diff(fx,t)^2+diff(fy,t)^2),t,0,t); s // elemen panjang kurva, panjang busur lingkaran (s)


    
                                     r t
    

Catatan: Panjang busur lingkaran s = r t.


\>&kill(s); fx &= r\*cos(s/r); fy &=r\*sin(s/r); // definisi ulang persamaan parametrik terhadap s dengan substitusi t=s/r


Catatan: Parameter diganti dengan panjang busur, t = s/r.


\>k &= trigsimp(sqrt(diff(fx,s,2)^2+diff(fy,s,2)^2)); $k // nilai kurvatur lingkaran dengan menggunakan definisi di atas


$$\frac{1}{r}$$Catatan: Kelengkungan lingkaran 1/r.


Untuk representasi parametrik umum, misalkan


merupakan persamaan parametrik untuk kurva bidang yang terdiferensialkan dua kali. Kurvatur
untuk kurva tersebut didefinisikan sebagai


Selanjutnya, pembilang pada persamaan di atas dapat dicari sebagai berikut.


Jadi, rumus kurvatur untuk kurva parametrik


adalah


Jika kurvanya dinyatakan dengan persamaan parametrik pada koordinat kutub


maka rumus kurvaturnya adalah


Penurunan rumus kurvatur kutub: dari x = r cos(theta) dan y = r sin(theta) diperoleh


Rumus yang benar adalah sebagai berikut. Penyebut pada notebook asli (r' kuadrat ditambah r'
kuadrat) salah ketik.


Contoh: Lingkaran dengan pusat (0,0) dan jari-jari r dapat dinyatakan dengan persamaan
parametrik


Nilai kelengkungan lingkaran tersebut adalah


Hasil cocok dengan definisi kurvatur suatu kelengkungan.


Kurva


dapat dinyatakan ke dalam persamaan parametrik


sehingga kurvaturnya adalah


Contoh: Akan ditentukan kurvatur parabola


\>function f(x) &= a\*x^2+b\*x+c; $y=f(x)


$$y=a\,x^2+b\,x+c$$Catatan: Parabola umum.


\>function k(x) &= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2); $'k(x)=k(x) // kelengkungan parabola 


$$k\left(x\right)=\frac{2\,a}{\left(\left(2\,a\,x+b\right)^2+1\right)
 ^{\frac{3}{2}}}$$Catatan: Kelengkungan parabola umum.


\>function f(x) &= x^2+x+1; $y=f(x) // akan kita plot kelengkungan parabola untuk a=b=c=1


$$y=x^2+x+1$$Catatan: Parabola dengan a=b=c=1.


\>function k(x) &= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2); $'k(x)=k(x) // kelengkungan parabola 


$$k\left(x\right)=\frac{2}{\left(\left(2\,x+1\right)^2+1\right)^{
 \frac{3}{2}}}$$Catatan: Kelengkungannya 2/(1+(2x+1)^2)^(3/2).


Berikut kita gambar parabola tersebut beserta kurva kelengkungan, kurva jari-jari kelengkungan
dan salah satu lingkaran oskulasi di titik puncak parabola. Perhatikan, puncak parabola dan
jari-jari lingkaran oskulasi di puncak parabola adalah


sehingga pusat lingkaran oskulasi adalah (-1/2, 5/4).


\>plot2d(["f(x)", "k(x)"],-2,1, color=[blue,red]); plot2d("1/k(x)",-1.5,1,color=green,\>add); ...  
\>   plot2d("-1/2+1/k(-1/2)\*cos(x)","5/4+1/k(-1/2)\*sin(x)",xmin=0,xmax=2pi,\>add,color=blue):


![images/TugasAplikom6Alvina25030630110-187.png](images/TugasAplikom6Alvina25030630110-187.png)

Catatan: Biru: parabola; merah: kelengkungan; hijau: jari-jari kelengkungan. Kelengkungan
maksimum di puncak.


Untuk kurva yang dinyatakan dengan fungsi implisit


dengan turunan-turunan parsial


berlaku


sehingga kurvaturnya adalah


Penurunan: dari turunan implisit,


Substitusi ke rumus kurvatur eksplisit memberi rumus di atas. Tandanya bergantung pada tanda Fy
(orientasi kurva); nilai mutlaknya selalu sama.


Contoh 1: Parabola


dapat dinyatakan ke dalam persamaan implisit


\>function F(x,y) &=a\*x^2+b\*x+c-y; $F(x,y)


$$-y+a\,x^2+b\,x+c$$Catatan: Bentuk implisit parabola.


\>Fx &= diff(F(x,y),x), Fxx &=diff(F(x,y),x,2), Fy &=diff(F(x,y),y), Fxy &=diff(diff(F(x,y),x),y), Fyy &=diff(F(x,y),y,2)  


    
                                  2 a x + b
    
    
                                     2 a
    
    
                                     - 1
    
    
                                      0
    
    
                                      0
    

Catatan: Turunan parsial pertama dan kedua.


\>function k(x) &= (Fy^2\*Fxx-2\*Fx\*Fy\*Fxy+Fx^2\*Fyy)/(Fx^2+Fy^2)^(3/2); $'k(x)=k(x) // kurvatur parabola tersebut


$$k\left(x\right)=\frac{2\,a}{\left(\left(2\,a\,x+b\right)^2+1\right)
 ^{\frac{3}{2}}}$$Catatan: Hasil rumus implisit sama dengan rumus eksplisit.


Hasilnya sama dengan sebelumnya yang menggunakan persamaan parabola biasa.


## Penyelesaian Latihan Integral

\>&kill(x,y,t,a,b)


    
                                     done
    

*** Soal 1: lima fungsi, antiturunan, dan integral tentu


\>$showev('integrate(x^3-2\*x,x)), $showev('integrate(x^3-2\*x,x,0,2))


$$\int {x^3-2\,x}{\;dx}=\frac{x^4}{4}-x^2$$$$\int_{0}^{2}{x^3-2\,x\;dx}=0$$\>x=linspace(0,2,200); plot2d(x,x^3-2\*x,\>filled,style="/"):


![images/TugasAplikom6Alvina25030630110-192.png](images/TugasAplikom6Alvina25030630110-192.png)

Catatan: Integral tentu 0 karena luas di bawah dan di atas sumbu saling meniadakan.


\>$showev('integrate(x\*E^x,x)), $showev('integrate(x\*E^x,x,0,1))


$$\int {x\,e^{x}}{\;dx}=\left(x-1\right)\,e^{x}$$$$\int_{0}^{1}{x\,e^{x}\;dx}=1$$\>x=linspace(0,1,200); plot2d(x,x\*exp(x),\>filled,style="/"):


![images/TugasAplikom6Alvina25030630110-195.png](images/TugasAplikom6Alvina25030630110-195.png)

Catatan: Diperoleh dengan integral parsial.


\>$showev('integrate(x\*cos(x^2),x)), $showev('integrate(x\*cos(x^2),x,0,1))


$$\int {x\,\cos x^2}{\;dx}=\frac{\sin x^2}{2}$$$$\int_{0}^{1}{x\,\cos x^2\;dx}=\frac{\sin 1}{2}$$\>x=linspace(0,1,200); plot2d(x,x\*cos(x^2),\>filled,style="/"):


![images/TugasAplikom6Alvina25030630110-198.png](images/TugasAplikom6Alvina25030630110-198.png)

Catatan: Diperoleh dengan substitusi u=x^2.


\>$showev('integrate(2\*x/(x^2+1),x)), $showev('integrate(2\*x/(x^2+1),x,0,3))


$$2\,\int {\frac{x}{x^2+1}}{\;dx}=\log \left(x^2+1\right)$$$$2\,\int_{0}^{3}{\frac{x}{x^2+1}\;dx}=\log 10$$\>x=linspace(0,3,200); plot2d(x,2\*x/(x^2+1),\>filled,style="/"):


![images/TugasAplikom6Alvina25030630110-201.png](images/TugasAplikom6Alvina25030630110-201.png)

Catatan: Pembilang adalah turunan penyebut.


\>$showev('integrate(sin(x)^2,x)), $showev('integrate(sin(x)^2,x,0,pi))


$$\int {\sin ^2x}{\;dx}=\frac{x-\frac{\sin \left(2\,x\right)}{2}}{2}$$$$\int_{0}^{\pi}{\sin ^2x\;dx}=\frac{\pi}{2}$$\>x=linspace(0,pi,200); plot2d(x,sin(x)^2,\>filled,style="/"):


![images/TugasAplikom6Alvina25030630110-204.png](images/TugasAplikom6Alvina25030630110-204.png)

Catatan: Digunakan identitas setengah sudut.


*** Soal 2: tiga fungsi tanpa antiturunan elementer


\>integrate("sin(x)/x",0,1), integrate("sqrt(1+x^4)",0,1), integrate("exp(x^2)",0,1)


    0.946083070367
    1.08942941322
    1.46265174591

Catatan: Hasil yang diharapkan: 0,946083; 1,089429; 1,462652. Ketiganya dihitung numerik.


\>x=linspace(0.001,1,200); plot2d(x,sin(x)/x,\>filled,style="/"):


![images/TugasAplikom6Alvina25030630110-205.png](images/TugasAplikom6Alvina25030630110-205.png)

\>x=linspace(0,1,200); plot2d(x,sqrt(1+x^4),\>filled,style="/"):


![images/TugasAplikom6Alvina25030630110-206.png](images/TugasAplikom6Alvina25030630110-206.png)

\>x=linspace(0,1,200); plot2d(x,exp(x^2),\>filled,style="/"):


![images/TugasAplikom6Alvina25030630110-207.png](images/TugasAplikom6Alvina25030630110-207.png)

Catatan: Daerah yang diarsir adalah nilai integralnya.


*** Soal 3: luas antara dua kurva


\>$solve(x^2=x+2,x)


$$\left[ x=2 , x=-1 \right] $$\>$showev('integrate(x+2-x^2,x,-1,2))


$$\int_{-1}^{2}{-x^2+x+2\;dx}=\frac{9}{2}$$\>x=linspace(-1,2,200); plot2d(x|flipx(x),(x+2)|flipx(x^2),\>filled,style="/"):


![images/TugasAplikom6Alvina25030630110-210.png](images/TugasAplikom6Alvina25030630110-210.png)

Catatan: Titik potong x=-1 dan x=2; luas 4,5.


*** Soal 4: volume benda putar


Kurva y = akar x pada [0,4] diputar mengelilingi sumbu x. Rumus volume yang benar:


\>$showev('integrate(%pi\*x,x,0,4))


$$\pi\,\int_{0}^{4}{x\;dx}=8\,\pi$$\>plot2d("sqrt(x)",0,4):


![images/TugasAplikom6Alvina25030630110-212.png](images/TugasAplikom6Alvina25030630110-212.png)

\>plot3d("x","sqrt(x)\*cos(y)","sqrt(x)\*sin(y)",xmin=0,xmax=4,ymin=0,ymax=2pi,\>hue,zoom=3):


![images/TugasAplikom6Alvina25030630110-213.png](images/TugasAplikom6Alvina25030630110-213.png)

Catatan: Benda yang terbentuk adalah paraboloid putar.


*** Soal 5: panjang kurva


\>$showev('integrate(sqrt(1+x),x,0,3))


$$\int_{0}^{3}{\sqrt{x+1}\;dx}=\frac{14}{3}$$\>plot2d("2/3\*x^(3/2)",0,3):


![images/TugasAplikom6Alvina25030630110-215.png](images/TugasAplikom6Alvina25030630110-215.png)

Catatan: Panjang kurva sekitar 4,6667.


*** Soal 6: nilai rata-rata dan integral tak wajar (contoh dari buku Kalkulus)


\>integrate("sin(x)",0,pi)/pi


    0.636619772368

\>$showev('integrate(1/x^2,x,1,inf))


$$\int_{1}^{\infty }{\frac{1}{x^2}\;dx}=1$$Catatan: Hasil yang diharapkan: 0,63662 dan 1.


## Penyelesaian Latihan Kurvatur

Dipilih dua kurva, masing-masing dalam empat representasi. Nilai mutlak kurvatur dari
keempatnya harus sama.


*** Kurva 1: hiperbola


\>function c1(x) &= 1/x


    
                                      1
                                      -
                                      x
    

\>function kc(x) &= ratsimp(diff(c1(x),x,2))/(1+diff(c1(x),x)^2)^(3/2); $kc(x)


$$\frac{2}{\left(\frac{1}{x^4}+1\right)^{\frac{3}{2}}\,x^3}$$\>kc(1)


    0.707106781187

Catatan: Cara Kartesius dan parametrik (x=t) memakai rumus yang sama; hasil yang diharapkan
0,707107.


\>function rp(t) &= sqrt(2/sin(2\*t))


    
                                   sqrt(2)
                                --------------
                                sqrt(sin(2 t))
    

\>function kp(t) &= (rp(t)^2+2\*diff(rp(t),t)^2-rp(t)\*diff(rp(t),t,2))/(rp(t)^2+diff(rp(t),t)^2)^(3/2)


    
                              3/2                     2
                             2           3 sqrt(2) cos (2 t)
               sqrt(2) (-------------- + -------------------)
                        sqrt(sin(2 t))               5/2
                                             sin(2 t)              2
            (- ---------------------------------------------- + --------
                               sqrt(sin(2 t))                   sin(2 t)
                                       2                        2
                                  4 cos (2 t)      2       2 cos (2 t) 3/2
                                + -----------)/(-------- + -----------)
                                      3         sin(2 t)       3
                                   sin (2 t)                sin (2 t)
    

\>kp(pi/4)


    -0.707106781187

Catatan: Hasil yang diharapkan -0,707107. Tanda negatif muncul karena arah penelusuran
berlawanan.


\>function G(x,y) &= x\*y-1


    
                                   x y - 1
    

\>function ki(x,y) &= (diff(G(x,y),y)^2\*diff(G(x,y),x,2)-2\*diff(G(x,y),x)\*diff(G(x,y),y)\*diff(diff(G(x,y),x),y)+diff(G(x,y),x)^2\*diff(G(x,y),y,2))/(diff(G(x,y),x)^2+diff(G(x,y),y)^2)^(3/2)


    
                                     2 x y
                                - ------------
                                    2    2 3/2
                                  (y  + x )
    

\>ki(1,1)


    -0.707106781187

Catatan: Hasil yang diharapkan -0,707107; nilai mutlaknya sama. Jari-jari oskulasi di (1,1)
adalah akar 2 dengan pusat (2,2).


\>function R1(x) := 1/abs(kc(x))

\>plot2d(["c1(x)","abs(kc(x))","R1(x)"],0.3,4,c=0,d=5,color=[blue,red,green]); plot2d("2+sqrt(2)\*cos(x)","2+sqrt(2)\*sin(x)",xmin=0,xmax=2pi,\>add):


![images/TugasAplikom6Alvina25030630110-218.png](images/TugasAplikom6Alvina25030630110-218.png)

Catatan: Biru: kurva; merah: kurvatur; hijau: jari-jari kelengkungan; lingkaran: lingkaran
oskulasi.


*** Kurva 2: kurva kubik


\>function c2(x) &= x^3


    
                                       3
                                      x
    

\>function kd(x) &= diff(c2(x),x,2)/(1+diff(c2(x),x)^2)^(3/2); $kd(x)


$$\frac{6\,x}{\left(9\,x^4+1\right)^{\frac{3}{2}}}$$\>kd(0.5)


    1.536

\>function rq(t) &= sqrt(sin(t)/cos(t)^3)


    
                                     sin(t)
                                sqrt(-------)
                                        3
                                     cos (t)
    

\>function kq(t) &= (rq(t)^2+2\*diff(rq(t),t)^2-rq(t)\*diff(rq(t),t,2))/(rq(t)^2+diff(rq(t),t)^2)^(3/2)


    
                                    3
                              12 sin (t)   8 sin(t)
                              ---------- + --------
                                  5           3
                    sin(t)     cos (t)     cos (t)
            (- sqrt(-------) (---------------------
                       3                sin(t)
                    cos (t)      2 sqrt(-------)
                                           3
                                        cos (t)
             2                                 2
        3 sin (t)      1    2       3     3 sin (t)      1    2
       (--------- + -------)     cos (t) (--------- + -------)
            4          2                      4          2
         cos (t)    cos (t)                cos (t)    cos (t)     sin(t)
     - ----------------------) + ------------------------------ + -------)
              sin(t)  3/2                   2 sin(t)                 3
           4 (-------)                                            cos (t)
                 3
              cos (t)
                    2
         3     3 sin (t)      1    2
      cos (t) (--------- + -------)
                   4          2
                cos (t)    cos (t)     sin(t)  3/2
    /(------------------------------ + -------)
                 4 sin(t)                 3
                                       cos (t)
    

\>kq(atan(0.25))


    1.536

\>function H(x,y) &= x^3-y


    
                                     3
                                    x  - y
    

\>function kh(x,y) &= (diff(H(x,y),y)^2\*diff(H(x,y),x,2)-2\*diff(H(x,y),x)\*diff(H(x,y),y)\*diff(diff(H(x,y),x),y)+diff(H(x,y),x)^2\*diff(H(x,y),y,2))/(diff(H(x,y),x)^2+diff(H(x,y),y)^2)^(3/2)


    
                                     6 x
                                -------------
                                    4     3/2
                                (9 x  + 1)
    

\>kh(0.5,0.125)


    1.536

Catatan: Ketiga perintah diharapkan menghasilkan 1,536. Titik x=0,5 bersesuaian dengan theta =
arctan 0,25. Bentuk parametrik x=t memakai rumus yang sama dengan Kartesius.


\>function R2(x) := 1/abs(kd(x))

\>plot2d(["c2(x)","kd(x)","R2(x)"],-1.5,1.5,c=-2,d=3,color=[blue,red,green]); plot2d("0.109375+0.651042\*cos(x)","0.645833+0.651042\*sin(x)",xmin=0,xmax=2pi,\>add):


![images/TugasAplikom6Alvina25030630110-220.png](images/TugasAplikom6Alvina25030630110-220.png)

Catatan: Lingkaran oskulasi di (0,5; 0,125) berpusat (0,1094; 0,6458) dengan jari-jari 0,6510.


# Barisan dan Deret

## Uraian Materi: Barisan dan Deret

Barisan a_n konvergen ke L jika suku-sukunya mendekati L saat n membesar. Deret adalah jumlah
suku barisan, dan konvergen jika barisan jumlah parsialnya konvergen.


Uji rasio: jika limit |a(n+1)/a(n)| kurang dari 1 maka deret konvergen mutlak; jika lebih dari
1 maka divergen.


(Catatan: bagian ini merupakan pengantar. Anda dapat membaca contoh-contoh penggunaan EMT dan
Maxima untuk menghitung limit barisan, rumus jumlah parsial suatu deret, jumlah tak hingga
suatu deret konvergen, dan sebagainya. Anda dapat mengeksplor contoh-contoh di EMT atau
berbagai panduan penggunaan Maxima di software Maxima atau dari Internet.)


Barisan dapat didefinisikan dengan beberapa cara di dalam EMT, di antaranya:


* 
dengan cara yang sama seperti mendefinisikan vektor dengan elemen-elemen beraturan
* (menggunakan titik dua ":");


* 
menggunakan perintah "sequence" dan rumus barisan (suku ke -n);


* 
menggunakan perintah "iterate" atau "niterate";


* 
menggunakan fungsi Maxima "create_list" atau "makelist" untuk menghasilkan barisan simbolik;


* 
menggunakan fungsi biasa yang inputnya vektor atau barisan;


* 
menggunakan fungsi rekursif.


EMT menyediakan beberapa perintah (fungsi) terkait barisan, yakni:


* 
sum: menghitung jumlah semua elemen suatu barisan


* 
cumsum: jumlah kumulatif suatu barisan


* 
differences: selisih antar elemen-elemen berturutan


EMT juga dapat digunakan untuk menghitung jumlah deret berhingga maupun deret tak hingga,
dengan menggunakan perintah (fungsi) "sum". Perhitungan dapat dilakukan secara numerik maupun
simbolik dan eksak.


Berikut adalah beberapa contoh perhitungan barisan dan deret menggunakan EMT.


\>1:10 // barisan sederhana


    [1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

Catatan: Barisan bilangan 1 sampai 10.


\>1:2:30


    [1,  3,  5,  7,  9,  11,  13,  15,  17,  19,  21,  23,  25,  27,  29]

Catatan: Barisan aritmetika dengan beda 2.


# Iterasi dan Barisan

EMT menyediakan fungsi iterate("g(x)", x0, n) untuk melakukan iterasi


Berikut ini disajikan contoh-contoh penggunaan iterasi dan rekursi dengan EMT. Contoh pertama
menunjukkan pertumbuhan dari nilai awal 1000 dengan laju pertambahan 5%, selama 10 periode.


\>q=1.05; iterate("x\*q",1000,n=10)'


             1000 
             1050 
           1102.5 
          1157.63 
          1215.51 
          1276.28 
           1340.1 
           1407.1 
          1477.46 
          1551.33 
          1628.89 

Catatan: Pertumbuhan majemuk 5% selama 10 periode: 1000 menjadi sekitar 1628,89.


Contoh berikutnya memperlihatkan bahaya menabung di bank pada masa sekarang! Dengan bunga
tabungan sebesar 6% per tahun atau 0.5% per bulan dipotong pajak 20%, dan biaya administrasi
10000 per bulan, tabungan sebesar 1 juta tanpa diambil selama sekitar 10 tahunan akan habis
diambil oleh bank!


\>r=0.005; plot2d(iterate("(1+0.8\*r)\*x-10000",1000000,n=130)):


![images/TugasAplikom6Alvina25030630110-221.png](images/TugasAplikom6Alvina25030630110-221.png)

Catatan: Saldo terus turun dan habis sekitar bulan ke-128.


Berikut adalah perhitungan minimal tabungan agar aman di bank dengan bunga sebesar r dan biaya
administrasi a, pajak bunga 20%.


\>$solve(0.8\*r\*A-a,A), $% with [r=0.005, a=10] 


$$\left[ A=\frac{5\,a}{4\,r} \right] $$$$\left[ A=2500.0 \right] $$Catatan: Saldo minimum A = a/(0,8r) = 2500 (dalam ribuan rupiah bila a=10 ribu).


Percobaan saldo minimum (satuan rupiah, bunga 0,5% per bulan, pajak 20%, biaya 10000): saldo
aman jika bunga bersih tidak kurang dari biaya, 0,004 A &gt;= 10000, sehingga A = 2.500.000.


\>iterate("(1+0.8\*0.005)\*x-10000",2500000,n=6)


    [2.5e+06,  2.5e+06,  2.5e+06,  2.5e+06,  2.5e+06,  2.5e+06,  2.5e+06]

Catatan: Hasil yang diharapkan: saldo tetap 2500000.


Berikut didefinisikan fungsi untuk menghitung saldo tabungan, kemudian dilakukan iterasi.


\>function saldo(x,r,a) := round((1+0.8\*r)\*x-a,2);


Catatan: Fungsi saldo dengan pembulatan dua desimal.


\>iterate({{"saldo",0.005,10}},1000,n=6)


    [1000,  994,  987.98,  981.93,  975.86,  969.76,  963.64]

Catatan: Modal 1000 terus berkurang.


\>iterate({{"saldo",0.005,10}},2000,n=6)


    [2000,  1998,  1995.99,  1993.97,  1991.95,  1989.92,  1987.88]

Catatan: Modal 2000 masih berkurang.


\>iterate({{"saldo",0.005,10}},2500,n=6)


    [2500,  2500,  2500,  2500,  2500,  2500,  2500]

Catatan: Modal 2500 tetap; ini titik tetap iterasi.


Tabungan senilai 2,5 juta akan aman dan tidak akan berubah nilai (jika tidak ada penarikan),
sedangkan jika tabungan awal kurang dari 2,5 juta, lama kelamaan akan berkurang meskipun tidak
pernah dilakukan penarikan uang tabungan.


\>iterate({{"saldo",0.005,10}},3000,n=6)


    [3000,  3002,  3004.01,  3006.03,  3008.05,  3010.08,  3012.12]

Catatan: Modal 3000 bertambah.


Tabungan yang lebih dari 2,5 juta baru akan bertambah jika tidak ada penarikan.


Untuk barisan yang lebih kompleks dapat digunakan fungsi "sequence()". Fungsi ini menghitung
nilai-nilai x[n] dari semua nilai sebelumnya, x[1],...,x[n-1] yang diketahui. Berikut adalah
contoh barisan Fibonacci.


\>sequence("x[n-1]+x[n-2]",[1,1],15)


    [1,  1,  2,  3,  5,  8,  13,  21,  34,  55,  89,  144,  233,  377,  610]

Catatan: Lima belas suku pertama barisan Fibonacci.


Barisan Fibonacci memiliki banyak sifat menarik, salah satunya adalah akar pangkat ke-n suku
ke-n akan konvergen ke pecahan emas:


\>$'(1+sqrt(5))/2=float((1+sqrt(5))/2)


$$\frac{\sqrt{5}+1}{2}=1.618033988749895$$Catatan: Pecahan emas sekitar 1,6180.


\>plot2d(sequence("x[n-1]+x[n-2]",[1,1],250)^(1/(1:250))):


![images/TugasAplikom6Alvina25030630110-225.png](images/TugasAplikom6Alvina25030630110-225.png)

Catatan: Akar pangkat n suku ke-n mendekati pecahan emas.


Barisan yang sama juga dapat dihasilkan dengan menggunakan loop.


\>x=ones(500); for k=3 to 500; x[k]=x[k-1]+x[k-2]; end;


Catatan: Barisan yang sama dibuat dengan perulangan for.


Rekursi dapat dilakukan dengan menggunakan rumus yang tergantung pada semua elemen sebelumnya.
Pada contoh berikut, elemen ke-n merupakan jumlah (n-1) elemen sebelumnya, dimulai dengan 1
(elemen ke-1). Jelas, nilai elemen ke-n adalah 2^(n-2), untuk n=2, 3, 4, ....


\>sequence("sum(x)",1,10)


    [1,  1,  2,  4,  8,  16,  32,  64,  128,  256]

Catatan: Setiap suku adalah jumlah semua suku sebelumnya.


Selain menggunakan ekspresi dalam x dan n, kita juga dapat menggunakan fungsi.


Pada contoh berikut, digunakan iterasi


dengan A suatu matriks 2x2, dan setiap x[n] merupakan matriks/vektor 2x1.


\>A=[1,1;1,2]; function suku(x,n) := A.x[,n-1]


Catatan: Matriks A dan fungsi rekursi vektor.


\>sequence("suku",[1;1],6)


    Real 2 x 6 matrix
    
                1             2             5            13     ...
                1             3             8            21     ...

Catatan: Hasilnya memuat suku-suku Fibonacci berselang.


Hasil yang sama juga dapat diperoleh dengan menggunakan fungsi perpangkatan matriks
"matrixpower()". Cara ini lebih cepat, karena hanya menggunakan perkalian matriks sebanyak
log_2(n).


\>sequence("matrixpower(A,n).[1;1]",1,6)


    Real 2 x 6 matrix
    
                1             5            13            34     ...
                1             8            21            55     ...

Catatan: matrixpower memberi pola yang sama, dimulai satu langkah lebih maju.


## Spiral Theodorus

image: Spiral_of_Theodorus.png


Spiral Theodorus (spiral segitiga siku-siku) dapat digambar secara rekursif. Rumus rekursifnya
adalah:


yang menghasilkan barisan bilangan kompleks.


\>function g(n) := 1+I/sqrt(n)


Catatan: Faktor kompleks spiral Theodorus.


Rekursinya dapat dijalankan sebanyak 17 untuk menghasilkan barisan 17 bilangan kompleks,
kemudian digambar bilangan-bilangan kompleksnya.


\>x=sequence("g(n-1)\*x[n-1]",1,17); plot2d(x,r=3.5); textbox(latex("Spiral\\ Theodorus"),0.4):


![images/TugasAplikom6Alvina25030630110-226.png](images/TugasAplikom6Alvina25030630110-226.png)

Catatan: Tujuh belas titik spiral digambar.


Selanjutnya dihubungkan titik 0 dengan titik-titik kompleks tersebut menggunakan loop.


\>for i=1:cols(x); plot2d([0,x[i]],\>add); end:


![images/TugasAplikom6Alvina25030630110-227.png](images/TugasAplikom6Alvina25030630110-227.png)

Catatan: Setiap titik dihubungkan ke titik asal.


Spiral tersebut juga dapat didefinisikan menggunakan fungsi rekursif, yang tidak memerlukan
indeks dan bilangan kompleks. Dalam hal ini digunakan vektor kolom pada bidang.


\>function gstep (v) ...


    w=[-v[2];v[1]];
    return v+w/norm(w);
    endfunction
</pre>
Catatan: Rekursi vektor: tambahkan vektor satuan tegak lurus.


Jika dilakukan iterasi 16 kali dimulai dari [1;0] akan didapatkan matriks yang memuat
vektor-vektor dari setiap iterasi.


\>x=iterate("gstep",[1;0],16); plot2d(x[1],x[2],r=3.5,\>points):


![images/TugasAplikom6Alvina25030630110-228.png](images/TugasAplikom6Alvina25030630110-228.png)

Catatan: Titik-titik spiral hasil iterasi.


# Kekonvergenan

Terkadang kita ingin melakukan iterasi sampai konvergen. Apabila iterasinya tidak konvergen
setelah ditunggu lama, Anda dapat menghentikannya dengan menekan tombol [ESC].


\>iterate("cos(x)",1) // iterasi x(n+1)=cos(x(n)), dengan x(0)=1.


    0.739085133216

Catatan: Iterasi konvergen ke 0,739085..., solusi x = cos x.


Iterasi tersebut konvergen ke penyelesaian persamaan


Iterasi ini juga dapat dilakukan pada interval, hasilnya adalah barisan interval yang memuat
akar tersebut.


\>hasil := iterate("cos(x)",~1,2~) //iterasi x(n+1)=cos(x(n)), dengan interval awal (1, 2)


    ~0.739085133211,0.7390851332133~

Catatan: Iterasi interval menghasilkan interval sempit yang memuat akar.


Jika interval hasil tersebut sedikit diperlebar, akan terlihat bahwa interval tersebut memuat
akar persamaan x=cos(x).


\>h=expand(hasil,100), cos(h) << h


    ~0.73908513309,0.73908513333~
    1

Catatan: Nilai 1 (benar) berarti cos(h) termuat di dalam h, sehingga ada titik tetap di h.


Iterasi juga dapat digunakan pada fungsi yang didefinisikan.


\>function f(x) := (x+2/x)/2


Catatan: Iterasi Babilonia untuk akar 2.


Iterasi x(n+1)=f(x(n)) akan konvergen ke akar kuadrat 2.


\>iterate("f",2), sqrt(2)


    1.41421356237
    1.41421356237

Catatan: Hasil iterasi sama dengan sqrt(2).


Jika pada perintah iterate diberikan tambahan parameter n, maka hasil iterasinya akan
ditampilkan mulai dari iterasi pertama sampai ke-n.


\>iterate("f",2,5)


    [2,  1.5,  1.41667,  1.41422,  1.41421,  1.41421]

Catatan: Konvergen hanya dalam empat sampai lima langkah.


Untuk iterasi ini tidak dapat dilakukan terhadap interval.


\>niterate("f",~1,2~,5)


    [ ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~ ]

Catatan: Interval tidak menyempit karena ketergantungan antarvariabel.


Perhatikan, hasil iterasinya sama dengan interval awal. Alasannya adalah perhitungan dengan
interval bersifat terlalu longgar. Untuk meningkatkan perhitungan pada ekspresi dapat digunakan
pembagian intervalnya, menggunakan fungsi ieval().


\>function s(x) := ieval("(x+2/x)/2",x,10)


Catatan: ieval membagi interval agar taksiran lebih ketat.


Selanjutnya dapat dilakukan iterasi hingga diperoleh hasil optimal, dan intervalnya tidak
semakin mengecil. Hasilnya berupa interval yang memuat akar persamaan:


Satu-satunya solusi adalah


\>iterate("s",~1,2~)


    ~1.41421356236,1.41421356239~

Catatan: Kini diperoleh interval sempit yang memuat sqrt(2).


Fungsi "iterate()" juga dapat bekerja pada vektor. Berikut adalah contoh fungsi vektor, yang
menghasilkan rata-rata aritmetika dan rata-rata geometri.


Iterasi ke-n disimpan pada vektor kolom x[n].


\>function g(x) := [(x[1]+x[2])/2;sqrt(x[1]\*x[2])]


Catatan: Fungsi vektor rata-rata aritmetika dan geometri.


Iterasi dengan menggunakan fungsi tersebut akan konvergen ke rata-rata aritmetika dan geometri
dari nilai-nilai awal.


\>iterate("g",[1;5])


          2.60401 
          2.60401 

Catatan: Keduanya konvergen ke nilai yang sama (rata-rata aritmetika-geometri), sekitar
2,60401.


Hasil tersebut konvergen agak cepat, seperti kita cek sebagai berikut.


\>iterate("g",[1;5],4)


                1             3       2.61803       2.60403       2.60401 
                5       2.23607       2.59002       2.60399       2.60401 

Catatan: Konvergensinya sangat cepat.


Iterasi pada interval dapat dilakukan dan stabil, namun tidak menunjukkan bahwa limitnya pada
batas-batas yang dihitung.


\>iterate("g",[~1~;~5~],4)


    Interval 2 x 5 matrix
    
    ~0.999999999999999778,1.00000000000000022~     ...
    ~4.99999999999999911,5.00000000000000089~     ...

Catatan: Pada interval iterasi stabil.


Iterasi berikut konvergen sangat lambat.


\>iterate("sqrt(x)",2,10)


    [2,  1.41421,  1.18921,  1.09051,  1.04427,  1.0219,  1.01089,
    1.00543,  1.00271,  1.00135,  1.00068]

Catatan: Suku mendekati 1 secara perlahan.


Kekonvergenan iterasi tersebut dapat dipercepat dengan percepatan Steffensen (fungsi
steffenson):


\>steffenson("sqrt(x)",2,10)


    [1.04888,  1.00028,  1,  1]

Catatan: Percepatan Steffensen mencapai 1 jauh lebih cepat.


# Iterasi menggunakan Loop yang ditulis Langsung

Berikut adalah beberapa contoh penggunaan loop untuk melakukan iterasi yang ditulis langsung
pada baris perintah.


\>x=2; repeat x=(x+2/x)/2; until x^2~=2; end; x,


    1.41421356237

Catatan: Perulangan berhenti saat x^2 hampir sama dengan 2.


Penggabungan matriks menggunakan tanda "|" dapat digunakan untuk menyimpan semua hasil iterasi.


\>v=[1]; for i=2 to 8; v=v|(v[i-1]\*i); end; v,


    [1,  2,  6,  24,  120,  720,  5040,  40320]

Catatan: Vektor faktorial dari 1! sampai 8!.


hasil iterasi juga dapat disimpan pada vektor yang sudah ada.


\>v=ones(1,100); for i=2 to cols(v); v[i]=v[i-1]\*i; end; ...  
\>   plot2d(v,logplot=1); textbox(latex(&log(n)),x=0.5):


![images/TugasAplikom6Alvina25030630110-229.png](images/TugasAplikom6Alvina25030630110-229.png)

Catatan: Menghitung 100 faktorial pertama.


\>A =[0.5,0.2;0.7,0.1]; b=[2;2]; ...  
\>   x=[1;1]; repeat xnew=A.x-b; until all(xnew~=x); x=xnew; end; ...  
\>   x,


         -7.09677 
         -7.74194 

Catatan: Matriks iterasi dan vektor b.


Catatan: Baris kosong berisi komentar.


# Iterasi di dalam Fungsi

Fungsi atau program juga dapat menggunakan iterasi dan dapat digunakan untuk melakukan iterasi.
Berikut adalah beberapa contoh iterasi di dalam fungsi.


Contoh berikut adalah suatu fungsi untuk menghitung berapa lama suatu iterasi konvergen. Nilai
fungsi tersebut adalah hasil akhir iterasi dan banyak iterasi sampai konvergen.


\>function map hiter(f$,x0) ...


    x=x0;
    maxiter=0;
    repeat
      xnew=f$(x);
      maxiter=maxiter+1;
      until xnew~=x;
      x=xnew;
    end;
    return maxiter;
    endfunction
</pre>
Catatan: Fungsi penghitung banyak iterasi.


Misalnya, berikut adalah iterasi untuk mendapatkan hampiran akar kuadrat 2, cukup cepat,
konvergen pada iterasi ke-5, jika dimulai dari hampiran awal 2.


\>hiter("(x+2/x)/2",2)


    5

Catatan: Lima iterasi dari tebakan awal 2.


Karena fungsinya didefinisikan menggunakan "map". maka nilai awalnya dapat berupa vektor.


\>x=1.5:0.1:10; hasil=hiter("(x+2/x)/2",x); ...  
\>     plot2d(x,hasil):


![images/TugasAplikom6Alvina25030630110-230.png](images/TugasAplikom6Alvina25030630110-230.png)

Catatan: Banyak iterasi naik bertingkat terhadap nilai awal.


Dari gambar di atas terlihat bahwa kekonvergenan iterasinya semakin lambat, untuk nilai awal
semakin besar, namun penambahannya tidak kontinu. Kita dapat menemukan kapan maksimum
iterasinya bertambah.


\>hasil[1:10]


    [4,  5,  5,  5,  5,  5,  6,  6,  6,  6]

Catatan: Banyak iterasi untuk sepuluh nilai awal pertama.


\>x[nonzeros(differences(hasil))]


    [1.5,  2,  3.4,  6.6]

Catatan: Titik-titik tempat banyak iterasi bertambah.


maksimum iterasi sampai konvergen meningkat pada saat nilai awalnya 1.5, 2, 3.4, dan 6.6.


Contoh berikutnya adalah metode Newton pada polinomial kompleks berderajat 3.


\>p &= x^3-1; newton &= x-p/diff(p,x); $newton


$$x-\frac{x^3-1}{3\,x^2}$$Catatan: Fungsi iterasi Newton untuk x^3-1.


Selanjutnya didefinisikan fungsi untuk melakukan iterasi (aslinya 10 kali).


\>function iterasi(f$,x,n=10) ...


    loop 1 to n; x=f$(x); end;
    return x;
    endfunction
</pre>
Catatan: Fungsi menjalankan iterasi n kali.


Kita mulai dengan menentukan titik-titik grid pada bidang kompleksnya.


\>r=1.5; x=linspace(-r,r,501); Z=x+I\*x'; W=iterasi(newton,Z);


Catatan: Iterasi dilakukan pada kisi bidang kompleks.


Berikut adalah akar-akar polinomial di atas.


\>z=&solve(p)()


    [ -0.5+0.866025i,  -0.5-0.866025i,  1+0i  ]

Catatan: Tiga akar pangkat tiga dari 1.


Untuk menggambar hasil iterasinya, dihitung jarak dari hasil iterasi ke-10 ke masing-masing
akar, kemudian digunakan untuk menghitung warna yang akan digambar, yang menunjukkan limit
untuk masing-masing nilai awal.


Fungsi plotrgb() menggunakan jendela gambar terkini untuk menggambar warna RGB sebagai matriks.


\>C=rgb(max(abs(W-z[1]),1),max(abs(W-z[2]),1),max(abs(W-z[3]),1)); ...  
\>     plot2d(none,-r,r,-r,r); plotrgb(C):


![images/TugasAplikom6Alvina25030630110-232.png](images/TugasAplikom6Alvina25030630110-232.png)

Catatan: Warna menunjukkan akar tujuan tiap titik awal; batasnya berbentuk fraktal.


# Iterasi Simbolik

Seperti sudah dibahas sebelumnya, untuk menghasilkan barisan ekspresi simbolik dengan Maxima
dapat digunakan fungsi makelist().


\>&powerdisp:true // untuk menampilkan deret pangkat mulai dari suku berpangkat terkecil


    
                                     true
    

Catatan: Mengatur agar suku berpangkat rendah ditampilkan lebih dahulu.


\>deret &= makelist(taylor(exp(x),x,0,k),k,1,3); $deret // barisan deret Taylor untuk e^x


$$\left[ 1+x , 1+x+\frac{x^2}{2} , 1+x+\frac{x^2}{2}+\frac{x^3}{6}
  \right] $$Catatan: Tiga polinom Taylor pertama e^x.


Untuk mengubah barisan deret tersebut menjadi vektor string di EMT digunakan fungsi mxm2str().
Selanjutnya, vektor string/ekspresi hasilnya dapat digambar seperti menggambar vektor eskpresi
pada EMT.


\>plot2d("exp(x)",0,3); // plot fungsi aslinya, e^x


Catatan: Grafik e^x.


\>plot2d(mxm2str("deret"),\>add,color=4:6): // plot ketiga deret taylor hampiran fungsi tersebut


![images/TugasAplikom6Alvina25030630110-234.png](images/TugasAplikom6Alvina25030630110-234.png)

Catatan: Polinom derajat lebih tinggi makin dekat ke e^x.


Selain cara di atas dapat juga dengan cara menggunakan indeks pada vektor/list yang dihasilkan.


\>$deret[3]


$$1+x+\frac{x^2}{2}+\frac{x^3}{6}$$Catatan: Elemen ketiga adalah polinom derajat 3.


\>plot2d(["exp(x)",&deret[1],&deret[2],&deret[3]],0,3,color=1:4):


![images/TugasAplikom6Alvina25030630110-236.png](images/TugasAplikom6Alvina25030630110-236.png)

Catatan: Perbandingan e^x dengan tiga polinom Taylornya.


\>$sum(sin(k\*x)/k,k,1,5)


$$\sin x+\frac{\sin \left(2\,x\right)}{2}+\frac{\sin \left(3\,x
 \right)}{3}+\frac{\sin \left(4\,x\right)}{4}+\frac{\sin \left(5\,x
 \right)}{5}$$Catatan: Lima suku deret sinus.


Berikut adalah cara menggambar kurva


\>plot2d(&sum(sin((2\*k+1)\*x)/(2\*k+1),k,0,20),0,2pi):


![images/TugasAplikom6Alvina25030630110-238.png](images/TugasAplikom6Alvina25030630110-238.png)

Catatan: Mendekati gelombang persegi; lonjakan di tepi disebut gejala Gibbs.


Hal serupa juga dapat dilakukan dengan menggunakan matriks, misalkan kita akan menggambar kurva


\>x=linspace(0,2pi,1000); k=1:100; y=sum(sin(k\*x')/k)'; plot2d(x,y):


![images/TugasAplikom6Alvina25030630110-239.png](images/TugasAplikom6Alvina25030630110-239.png)

Catatan: Mendekati (pi-x)/2, yaitu gelombang gigi gergaji.


## Tabel Fungsi

Terdapat cara menarik untuk menghasilkan barisan dengan ekspresi Maxima. Perintah mxmtable()
berguna untuk menampilkan dan menggambar barisan dan menghasilkan barisan sebagai vektor kolom.


Sebagai contoh berikut adalah barisan turunan ke-n x^x di x=1.


\>mxmtable("diffat(x^x,x=1,n)","n",1,8,frac=1);


            1 
            2 
            3 
            8 
           10 
           54 
          -42 
          944 

![images/TugasAplikom6Alvina25030630110-240.png](images/TugasAplikom6Alvina25030630110-240.png)

Catatan: Turunan ke-n dari x^x di x=1: 1, 2, 3, 8, 10, 54, -42, 944.


\>$'sum(k, k, 1, n) = factor(ev(sum(k, k, 1, n),simpsum=true)) // simpsum:menghitung deret secara simbolik


$$\sum_{k=1}^{n}{k}=\frac{n\,\left(1+n\right)}{2}$$Catatan: Rumus jumlah n bilangan asli pertama.


\>$'sum(1/(3^k+k), k, 0, inf) = factor(ev(sum(1/(3^k+k), k, 0, inf),simpsum=true))


$$\sum_{k=0}^{\infty }{\frac{1}{k+3^{k}}}=\sum_{k=0}^{\infty }{\frac{
 1}{k+3^{k}}}$$Catatan: Maxima tidak menemukan bentuk tertutup.


Di sini masih gagal, hasilnya tidak dihitung.


\>$'sum(1/x^2, x, 1, inf)= ev(sum(1/x^2, x, 1, inf),simpsum=true) // ev: menghitung nilai ekspresi


$$\sum_{x=1}^{\infty }{\frac{1}{x^2}}=\frac{\pi^2}{6}$$Catatan: Deret p dengan p=2 (masalah Basel): pi^2/6.


\>$'sum((-1)^(k-1)/k, k, 1, inf) = factor(ev(sum((-1)^(x-1)/x, x, 1, inf),simpsum=true))


$$\sum_{k=1}^{\infty }{\frac{\left(-1\right)^{-1+k}}{k}}=-\sum_{x=1
 }^{\infty }{\frac{\left(-1\right)^{x}}{x}}$$Catatan: Maxima tidak menghitungnya; nilai sebenarnya ln 2.


Di sini masih gagal, hasilnya tidak dihitung.


\>$'sum((-1)^k/(2\*k-1), k, 1, inf) = factor(ev(sum((-1)^k/(2\*k-1), k, 1, inf),simpsum=true))


$$\sum_{k=1}^{\infty }{\frac{\left(-1\right)^{k}}{-1+2\,k}}=\sum_{k=1
 }^{\infty }{\frac{\left(-1\right)^{k}}{-1+2\,k}}$$Catatan: Maxima tidak menghitungnya; nilai sebenarnya -pi/4.


\>$ev(sum(1/n!, n, 0, inf),simpsum=true)


$$\sum_{n=0}^{\infty }{\frac{1}{n!}}$$Catatan: Maxima tidak menyederhanakan; nilai sebenarnya e.


Di sini masih gagal, hasilnya tidak dihitung, harusnya hasilnya e.


\>&assume(abs(x)<1); $'sum(a\*x^k, k, 0, inf)=ev(sum(a\*x^k, k, 0, inf),simpsum=true), &forget(abs(x)<1);


$$a\,\sum_{k=0}^{\infty }{x^{k}}=\frac{a}{1-x}$$Catatan: Deret geometri konvergen ke a/(1-x) untuk |x|&lt;1.


Deret geometri tak hingga, dengan asumsi rasional antara -1 dan 1.


\>$'sum(x^k/k!,k,0,inf)=ev(sum(x^k/k!,k,0,inf),simpsum=true)


$$\sum_{k=0}^{\infty }{\frac{x^{k}}{k!}}=\sum_{k=0}^{\infty }{\frac{x
 ^{k}}{k!}}$$Catatan: Maxima tidak menyederhanakan; secara teori sama dengan e^x.


\>$limit(sum(x^k/k!,k,0,n),n,inf)


$$\lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{x^{k}}{k!}}}$$Catatan: Limit jumlah parsial juga tidak disederhanakan.


Pemeriksaan numerik untuk deret yang tidak dapat disederhanakan Maxima:


\>k=0:40; sum(1/(3^k+k))


    1.3920841325

\>k=1:100000; sum((-1)^(k-1)/k), log(2)


    0.693142180585
    0.69314718056

\>k=1:100000; sum((-1)^k/(2\*k-1)), -pi/4


    -0.785395663397
    -0.785398163397

\>k=0:20; sum(1/fak(k)), E


    Function fak not found.
    Try list ... to find functions!
    Error in:
    k=0:20; sum(1/fak(k)), E ...
                        ^

Catatan: Hasil yang diharapkan: sekitar 1,3921 untuk deret pertama; 0,69314 mendekati ln 2;
-0,78540 mendekati -pi/4; dan 2,71828.


\>function d(n) &= sum(1/(k^2-k),k,2,n); $'d(n)=d(n)


$$d\left(n\right)=\sum_{k=2}^{n}{\frac{1}{-k+k^2}}$$Catatan: Jumlah parsial deret teleskopik.


\>$d(10)=ev(d(10),simpsum=true)


$$\sum_{k=2}^{10}{\frac{1}{-k+k^2}}=\frac{9}{10}$$Catatan: d(10)=9/10 = 1-1/10.


\>$d(100)=ev(d(100),simpsum=true)


$$\sum_{k=2}^{100}{\frac{1}{-k+k^2}}=\frac{99}{100}$$Catatan: d(100)=99/100, sehingga deretnya konvergen ke 1.


## Contoh Soal Barisan dan Deret dari Buku Kalkulus

*** Soal 1: limit barisan


\>$showev('limit((3\*n^2+1)/(2\*n^2+n),n,inf))


$$\lim_{n\rightarrow \infty }{\frac{1+3\,n^2}{n+2\,n^2}}=\frac{3}{2}$$Catatan: Koefisien pangkat tertinggi menentukan limit.


*** Soal 2: bola memantul


Bola dijatuhkan dari 10 m dan setiap pantulan mencapai 3/4 tinggi sebelumnya. Panjang lintasan
total:


\>k=1:100; 10+2\*sum(10\*(3/4)^k)


    70

Catatan: Hasil yang diharapkan: 70 meter.


*** Soal 3: deret harmonik


\>k=1:1000; sum(1/k)


    7.48547086055

\>k=1:100000; sum(1/k)


    12.0901461299

Catatan: Hasil yang diharapkan sekitar 7,4855 dan 12,0901. Jumlah terus bertambah: deret
harmonik divergen walaupun sukunya menuju 0.


# Deret Taylor

Deret Taylor suatu fungsi f yang diferensiabel sampai tak hingga di sekitar x=a adalah:


\>$'e^x =taylor(exp(x),x,0,10) // deret Taylor e^x di sekitar x=0, sampai suku ke-11


$$e^{x}=1+x+\frac{x^2}{2}+\frac{x^3}{6}+\frac{x^4}{24}+\frac{x^5}{120
 }+\frac{x^6}{720}+\frac{x^7}{5040}+\frac{x^8}{40320}+\frac{x^9}{
 362880}+\frac{x^{10}}{3628800}$$Catatan: Deret Maclaurin e^x sampai suku x^10.


\>$'log(x)=taylor(log(x),x,1,10)// deret log(x) di sekitar x=1


$$\log x=-1-\frac{\left(-1+x\right)^2}{2}+\frac{\left(-1+x\right)^3}{
 3}-\frac{\left(-1+x\right)^4}{4}+\frac{\left(-1+x\right)^5}{5}-
 \frac{\left(-1+x\right)^6}{6}+\frac{\left(-1+x\right)^7}{7}-\frac{
 \left(-1+x\right)^8}{8}+\frac{\left(-1+x\right)^9}{9}-\frac{\left(-1
 +x\right)^{10}}{10}+x$$Catatan: Deret Taylor log x di x=1: (x-1)-(x-1)^2/2+... Tampilan Maxima "-1 - ... + x" setara
dengan bentuk ini.


## Contoh Deret Taylor

\>$taylor(sin(x),x,0,7)


$$x-\frac{x^3}{6}+\frac{x^5}{120}-\frac{x^7}{5040}$$\>$taylor(cos(x),x,0,6)


$$1-\frac{x^2}{2}+\frac{x^4}{24}-\frac{x^6}{720}$$\>plot2d(["sin(x)","x-x^3/6","x-x^3/6+x^5/120"],-pi,pi,color=[black,blue,red]):


![images/TugasAplikom6Alvina25030630110-258.png](images/TugasAplikom6Alvina25030630110-258.png)

\>0.5-0.5^3/6+0.5^5/120, sin(0.5)


    0.479427083333
    0.479425538604

Catatan: Hasil yang diharapkan: 0,479427 dan 0,479426. Polinom derajat 5 sudah sangat teliti di
dekat 0.


## Kesimpulan

EMT bersama Maxima dapat dipakai untuk menghitung limit, turunan, integral, barisan, dan deret
secara simbolik maupun numerik. Hasil perangkat lunak tetap perlu diperiksa: tanpa asumsi yang
tepat Maxima dapat gagal atau memberi jawaban keliru, dan grafik membantu memastikan
kebenarannya.


