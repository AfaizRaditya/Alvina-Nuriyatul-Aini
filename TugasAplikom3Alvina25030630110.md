# TugasAplikom3Alvina25030630110
NAMA : ALVINA NURIYATUL AINI


NIM  : 25030630110

{raw}
# EMT untuk Perhitungan Aljabar

Pada notebook ini Anda belajar menggunakan EMT untuk melakukan
berbagai perhitungan terkait dengan materi atau topik dalam Aljabar.
Kegiatan yang harus Anda lakukan adalah sebagai berikut:


* 
Membaca secara cermat dan teliti notebook ini;

* 
Menerjemahkan teks bahasa Inggris ke bahasa Indonesia;

* 
Mencoba contoh-contoh perhitungan (perintah EMT) dengan cara
* meng-ENTER setiap perintah EMT yang ada (pindahkan kursor ke baris
* perintah)

* 
Jika perlu Anda dapat memodifikasi perintah yang ada dan memberikan
* keterangan/penjelasan tambahan terkait hasilnya.

* 
Menyisipkan baris-baris perintah baru untuk mengerjakan soal-soal
* Aljabar dari file PDF yang saya berikan;

* 
Memberi catatan hasilnya.

* 
Jika perlu tuliskan soalnya pada teks notebook (menggunakan format
* LaTeX).

* 
Gunakan tampilan hasil semua perhitungan yang eksak atau simbolik
* dengan format LaTeX. (Seperti contoh-contoh pada notebook ini.)


## Contoh pertama

Menyederhanakan bentuk aljabar:


\>$&6\*x^(-3)\*y^5\*-7\*x^2\*y^(-9)


$$-\frac{42}{x\,y^4}$$Menjabarkan:


\>$&showev('expand((6\*x^(-3)+y^5)\*(-7\*x^2-y^(-9))))


$${\it expand}\left(\left(-\frac{1}{y^9}-7\,x^2\right)\,\left(y^5+
 \frac{6}{x^3}\right)\right)=-7\,x^2\,y^5-\frac{1}{y^4}-\frac{6}{x^3
 \,y^9}-\frac{42}{x}$$## Baris Perintah

Satu baris perintah Euler terdiri atas satu atau beberapa perintah Euler yang
diakhiri dengan titik koma ";" atau koma ",". Titik koma mencegah hasil dicetak.
Koma setelah perintah terakhir boleh dihilangkan.


Baris perintah berikut hanya akan mencetak hasil ekspresinya, bukan hasil penugasan
(assignment) maupun perintah format.


\>r:=2; h:=4; pi\*r^2\*h/3


    16.7551608191

Perintah-perintah harus dipisahkan dengan spasi. Baris perintah berikut mencetak
kedua hasilnya.


\>pi\*2\*r\*h, %+2\*pi\*r\*h // Ingat tanda % menyatakan hasil perhitungan terakhir sebelumnya


    50.2654824574
    100.530964915

Baris perintah dieksekusi sesuai urutan pengguna menekan tombol Enter. Jadi, Anda
akan mendapatkan nilai baru setiap kali Anda mengeksekusi baris kedua.


\>x := 1;

\>x := cos(x) // nilai cosinus (x dalam radian)


    0.540302305868

\>x := cos(x)


    0.857553215846

Jika dua baris dihubungkan dengan "..." maka kedua baris tersebut selalu dieksekusi
secara bersamaan.


\>x := 1.5; ...  
\>   x := (x+2/x)/2, x := (x+2/x)/2, x := (x+2/x)/2, 


    1.41666666667
    1.41421568627
    1.41421356237

Ini juga cara yang baik untuk memecah perintah yang panjang menjadi dua baris atau
lebih. Anda dapat menekan Ctrl+Return untuk memotong satu baris menjadi dua pada
posisi kursor, atau Ctrl+Back untuk menggabungkan kembali baris-barisnya.


Untuk melipat semua baris-majemuk (multi-line) tekan Ctrl+L. Baris-baris berikutnya
hanya akan terlihat jika salah satunya sedang difokuskan. Untuk melipat satu
multi-line saja, awali baris pertamanya dengan "%+ ".


\>%+ x=4+5; ...  
\>    // This line will not be visible once the cursor is off the line


Baris yang diawali dengan %% sama sekali tidak akan ditampilkan (tak terlihat).


    81

Euler mendukung perulangan (loop) pada baris perintah, selama masih muat dalam satu
baris atau satu multi-line. Di dalam program, batasan ini tentu saja tidak berlaku.
Untuk informasi lebih lanjut, bacalah pengantar berikut.


\>x=1; for i=1 to 5; x := (x+2/x)/2, end; // menghitung akar 2


    1.5
    1.41666666667
    1.41421568627
    1.41421356237
    1.41421356237

Penggunaan multi-line diperbolehkan. Pastikan baris diakhiri dengan " ...".


\>x := 1.5; // comments go here before the ...  
\>   repeat xnew:=(x+2/x)/2; until xnew~=x; ...  
\>      x := xnew; ...  
\>   end; ...  
\>   x,


    1.41421356237

Struktur kondisional (percabangan) juga dapat digunakan.


\>if E^pi\>pi^E; then "Thought so!", endif;


    Thought so!

Ketika Anda mengeksekusi perintah, kursor boleh berada di posisi mana pun pada baris
perintah. Anda dapat kembali ke perintah sebelumnya atau melompat ke perintah
berikutnya dengan tombol panah. Atau Anda dapat mengklik bagian komentar di atas
perintah untuk menuju ke perintah tersebut.


Ketika kursor digerakkan sepanjang baris, pasangan kurung buka dan kurung tutup akan
disorot. Perhatikan juga baris status. Setelah kurung buka fungsi sqrt(), baris
status akan menampilkan teks bantuan untuk fungsi tersebut. Eksekusi perintah dengan
tombol Enter.


\>sqrt(sin(10°)/cos(20°))


    0.429875017772

Untuk melihat bantuan bagi perintah terakhir, buka jendela bantuan dengan F1. Di
sana Anda dapat mengetikkan teks yang ingin dicari. Pada baris kosong, akan
ditampilkan bantuan untuk jendela bantuan itu sendiri. Tekan Escape untuk menghapus
baris atau menutup jendela bantuan.


Anda dapat mengklik dua kali perintah apa pun untuk membuka bantuan perintah
tersebut. Cobalah klik dua kali perintah exp pada baris perintah di bawah ini.


\>exp(log(2.5))


    2.5

Anda juga dapat menyalin dan menempel (copy-paste) di Euler. Gunakan Ctrl-C dan
Ctrl-V. Untuk menandai teks, seret dengan mouse atau gunakan Shift bersama tombol
kursor. Selain itu, Anda dapat menyalin kurung yang sedang disorot.


## Sintaks Dasar

Euler mengenal fungsi-fungsi matematika yang umum. Seperti telah Anda lihat di atas,
fungsi trigonometri bekerja dalam radian maupun derajat. Untuk mengubah ke derajat,
tambahkan simbol derajat (dengan tombol F7) di belakang nilainya, atau gunakan
fungsi rad(x). Fungsi akar kuadrat dinamai sqrt di Euler. Tentu saja, x^(1/2) juga
dapat digunakan.


Untuk mengisi variabel, gunakan "=" atau ":=". Demi kejelasan, pengantar ini
menggunakan bentuk yang kedua. Spasi tidak berpengaruh, tetapi spasi antarperintah
diperlukan.


Beberapa perintah dalam satu baris dipisahkan dengan "," atau ";". Titik koma
menyembunyikan keluaran perintah. Pada akhir baris perintah, "," dianggap ada jika
";" tidak ditulis.


\>g:=9.81; t:=2.5; 1/2\*g\*t^2


    30.65625

EMT menggunakan sintaks pemrograman untuk ekspresi. Untuk memasukkan


Anda harus memasang kurung yang benar dan menggunakan / untuk pecahan. Perhatikan
kurung yang disorot sebagai petunjuk. Perhatikan pula bahwa konstanta Euler e
dinamai E di EMT.


\>E^2\*(1/(3+4\*log(0.6))+1/7)


    8.77908249441

Untuk menghitung ekspresi rumit seperti


Anda perlu memasukkannya dalam bentuk baris (satu baris).


\>((1/7 + 1/8 + 2) / (1/3 + 1/2))^2 \* pi


    23.2671801626

Berhati-hatilah memasang kurung di sekeliling sub-ekspresi yang harus dihitung lebih
dahulu. EMT membantu Anda dengan menyorot ekspresi yang diselesaikan oleh kurung
tutup. Anda juga harus menuliskan nama "pi" untuk huruf Yunani pi.


Hasil perhitungan ini berupa bilangan floating point (bilangan desimal mesin).
Secara default, hasilnya dicetak dengan ketelitian sekitar 12 digit. Pada baris
perintah berikut, kita juga belajar bagaimana merujuk hasil sebelumnya di dalam
baris yang sama.


\>1/3+1/7, fraction %


    0.47619047619
    10/21

Perintah Euler dapat berupa ekspresi atau perintah primitif. Ekspresi tersusun dari
operator dan fungsi. Jika perlu, ekspresi harus memuat kurung untuk memaksa urutan
pengerjaan yang benar. Jika ragu, memasang kurung adalah ide yang baik. Perhatikan
bahwa EMT menampilkan pasangan kurung buka dan tutup saat Anda mengedit baris
perintah.


\>(cos(pi/4)+1)^3\*(sin(pi/4)+1)^2


    14.4978445072

Operator numerik Euler antara lain:


  +   operator plus (unary) atau penjumlahan  
  -   operator minus (unary) atau pengurangan  
  *, /  perkalian dan pembagian  
  .   hasil kali matriks  
  a^b   pangkat, untuk a positif atau b bilangan bulat (a**b juga dapat digunakan)  
  n!  operator faktorial  

dan masih banyak lagi.


Berikut beberapa fungsi yang mungkin Anda perlukan. Masih banyak fungsi lainnya.


  sin,cos,tan,atan,asin,acos,rad,deg  
  log,exp,log10,sqrt,logbase  
  bin,logbin,logfac,mod,floor,ceil,round,abs,sign  
  conj,re,im,arg,conj,real,complex  
  beta,betai,gamma,complexgamma,ellrf,ellf,ellrd,elle  
  bitand,bitor,bitxor,bitnot  

Beberapa perintah memiliki alias (nama lain), misalnya ln untuk log.


\>ln(E^2), arctan(tan(0.5))


    2
    0.5

\>sin(30°)


    0.5

Pastikan menggunakan tanda kurung (kurung bulat) setiap kali ada keraguan tentang
urutan pengerjaan! Ekspresi berikut tidak sama dengan (2^3)^4, padahal itulah yang
menjadi default untuk 2^3^4 di EMT (beberapa sistem numerik melakukannya dengan cara
sebaliknya).


\>2^3^4, (2^3)^4, 2^(3^4)


    2.41785163923e+24
    4096
    2.41785163923e+24

## Bilangan Real

Tipe data utama di Euler adalah bilangan real. Bilangan real direpresentasikan dalam
format IEEE dengan ketelitian sekitar 16 digit desimal.


\>longest 1/3


         0.3333333333333333 

Representasi dual (biner) internalnya memakai 8 byte.


\>printdual(1/3)


    1.0101010101010101010101010101010101010101010101010101*2^-2

\>printhex(1/3)


    5.5555555555554*16^-1

## String

String di Euler didefinisikan dengan "...".


\>"A string can contain anything."


    A string can contain anything.

String dapat digabung (konkatenasi) dengan | atau dengan +. Cara ini juga berlaku
untuk bilangan, yang dalam hal ini diubah menjadi string.


\>"The area of the circle with radius " + 2 + " cm is " + pi\*4 + " cm^2."


    The area of the circle with radius 2 cm is 12.5663706144 cm^2.

Fungsi print juga mengubah bilangan menjadi string. Fungsi ini dapat menerima jumlah
digit dan jumlah tempat desimal (0 untuk keluaran padat), serta, secara opsional,
sebuah satuan.


\>"Golden Ratio : " + print((1+sqrt(5))/2,5,0)


    Golden Ratio : 1.61803

Ada string khusus none, yang tidak dicetak. String ini dikembalikan oleh beberapa
fungsi ketika hasilnya tidak penting. (String ini otomatis dikembalikan jika fungsi
tidak memiliki pernyataan return.)


\>none


Untuk mengubah string menjadi bilangan, cukup evaluasi string tersebut. Cara ini
juga berlaku untuk ekspresi (lihat di bawah).


\>"1234.5"()


    1234.5

Untuk mendefinisikan vektor string, gunakan notasi vektor [...].


\>v:=["affe","charlie","bravo"]


    affe
    charlie
    bravo

Vektor string kosong dinyatakan dengan [none]. Vektor string dapat digabungkan.


\>w:=[none]; w|v|v


    affe
    charlie
    bravo
    affe
    charlie
    bravo

String dapat memuat karakter Unicode. Secara internal, string ini berisi kode UTF-8.
Untuk membuat string seperti itu, gunakan u"..." dan salah satu entitas HTML.


String Unicode dapat digabungkan seperti string lainnya.


\>u"&alpha; = " + 45 + u"&deg;" // pdfLaTeX mungkin gagal menampilkan secara benar


    Î± = 45Â°

I


Pada komentar, entitas yang sama seperti α, β dan seterusnya dapat
digunakan. Ini bisa menjadi alternatif cepat pengganti LaTeX. (Keterangan lebih
lanjut tentang komentar ada di bawah).


Ada beberapa fungsi untuk membuat atau menganalisis string Unicode. Fungsi
strtochar() mengenali string Unicode dan menerjemahkannya dengan benar.


\>v=strtochar(u"&Auml; is a German letter")


    [196,  32,  105,  115,  32,  97,  32,  71,  101,  114,  109,  97,  110,
    32,  108,  101,  116,  116,  101,  114]

Hasilnya berupa vektor bilangan Unicode. Fungsi kebalikannya adalah chartoutf().


\>v[1]=strtochar(u"&Uuml;")[1]; chartoutf(v)


    Ãœ is a German letter

Fungsi utf() dapat menerjemahkan string yang memuat entitas pada suatu variabel
menjadi string Unicode.


\>s="We have &alpha;=&beta;."; utf(s) // pdfLaTeX mungkin gagal menampilkan secara benar


    We have Î±=Î².

Entitas numerik juga dapat digunakan.


\>u"&#196;hnliches"


    Ã„hnliches

## Nilai Boolean

Nilai Boolean dinyatakan dengan 1=benar (true) atau 0=salah (false) di Euler. String
dapat dibandingkan, sama seperti bilangan.


\>2<1, "apel"<"banana"


    0
    1

Operator "dan" ditulis "&amp;&amp;" dan operator "atau" ditulis "||", seperti pada bahasa C.
(Kata "and" dan "or" hanya dapat digunakan pada kondisi "if".)


\>2<E && E<3


    1

Operator Boolean mengikuti aturan bahasa matriks.


\>(1:10)\>5, nonzeros(%)


    [0,  0,  0,  0,  0,  1,  1,  1,  1,  1]
    [6,  7,  8,  9,  10]

Anda dapat memakai fungsi nonzeros() untuk mengambil elemen-elemen tertentu dari
sebuah vektor. Pada contoh ini, kita menggunakan kondisi isprime(n).


\>N=2|3:2:99 // N berisi elemen 2 dan bilangan2 ganjil dari 3 s.d. 99


    [2,  3,  5,  7,  9,  11,  13,  15,  17,  19,  21,  23,  25,  27,  29,
    31,  33,  35,  37,  39,  41,  43,  45,  47,  49,  51,  53,  55,  57,
    59,  61,  63,  65,  67,  69,  71,  73,  75,  77,  79,  81,  83,  85,
    87,  89,  91,  93,  95,  97,  99]

\>N[nonzeros(isprime(N))] //pilih anggota2 N yang prima


    [2,  3,  5,  7,  11,  13,  17,  19,  23,  29,  31,  37,  41,  43,  47,
    53,  59,  61,  67,  71,  73,  79,  83,  89,  97]

## Format Keluaran

Format keluaran default EMT mencetak 12 digit. Untuk memastikan bahwa kita melihat
format default, kita atur ulang formatnya.


\>defformat; pi


    3.14159265359

Secara internal, EMT menggunakan standar IEEE untuk bilangan double dengan
ketelitian sekitar 16 digit desimal. Untuk melihat seluruh digitnya, gunakan
perintah "longestformat", atau gunakan operator "longest" untuk menampilkan hasil
dalam format terpanjang.


\>longest pi


          3.141592653589793 

Berikut representasi heksadesimal internal dari sebuah bilangan double.


\>printhex(pi)


    3.243F6A8885A30*16^0

Format keluaran dapat diubah secara permanen dengan perintah format.


\>format(12,5); 1/3, pi, sin(1)


        0.33333 
        3.14159 
        0.84147 

Defaultnya adalah format(12).


\>format(12); 1/3


         0.333333333333 

Fungsi-fungsi seperti "shortestformat", "shortformat", "longformat" bekerja untuk
vektor dengan cara berikut.


\>shortestformat; random(3,8)


      0.66    0.2   0.89   0.28   0.53   0.31   0.44    0.3 
      0.28   0.88   0.27    0.7   0.22   0.45   0.31   0.91 
      0.19   0.46  0.095    0.6   0.43   0.73   0.47   0.32 

Format default untuk skalar adalah format(12). Tetapi ini dapat diubah.


\>setscalarformat(5); pi


    3.1416

Fungsi "longestformat" juga mengatur format skalar.


\>longestformat; pi


    3.141592653589793

Sebagai acuan, berikut daftar format keluaran yang terpenting.


  shortestformat shortformat longformat, longestformat  
  format(panjang,digit) goodformat(panjang)  
  fracformat(panjang)  
  defformat  

Ketelitian internal EMT sekitar 16 tempat desimal, yaitu standar IEEE. Bilangan
disimpan dalam format internal ini.


Namun format keluaran EMT dapat diatur secara fleksibel.


\>longestformat; pi,


    3.141592653589793

\>format(10,5); pi


      3.14159 

Defaultnya adalah defformat().


\>defformat; // default


Ada operator singkat yang hanya mencetak satu nilai. Operator "longest" akan
mencetak semua digit valid dari sebuah bilangan.


\>longest pi^2/2


          4.934802200544679 

Ada pula operator singkat untuk mencetak hasil dalam format pecahan. Operator ini
sudah kita gunakan di atas.


\>fraction 1+1/2+1/3+1/4


    25/12

Karena format internal menyimpan bilangan secara biner, nilai 0.1 tidak dapat
direpresentasikan secara tepat. Galatnya terakumulasi sedikit demi sedikit, seperti
terlihat pada perhitungan berikut.


\>longest 0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1-1


     -1.110223024625157e-16 

Namun dengan "longformat" default, Anda tidak akan menyadarinya. Demi kenyamanan,
keluaran bilangan yang sangat kecil ditampilkan sebagai 0.


\>0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1-1


    0

# Ekspresi

String atau nama dapat digunakan untuk menyimpan ekspresi matematika, yang dapat
dievaluasi oleh EMT. Untuk itu, gunakan tanda kurung setelah ekspresinya. Jika Anda
ingin memakai string sebagai ekspresi, gunakan konvensi menamainya "fx" atau "fxy"
dan seterusnya. Ekspresi diprioritaskan di atas fungsi.


Variabel global dapat dipakai dalam evaluasi.


\>r:=2; fx:="pi\*r^2"; longest fx()


          12.56637061435917 

Parameter ditugaskan ke x, y, dan z secara berurutan. Parameter tambahan dapat
ditambahkan menggunakan parameter bernama (assigned parameters).


\>fx:="a\*sin(x)^2"; fx(5,a=-1)


    -0.919535764538

Perhatikan bahwa ekspresi selalu memakai variabel global, bahkan jika di dalam
fungsi ada variabel dengan nama yang sama. (Jika tidak, evaluasi ekspresi di dalam
fungsi dapat memberikan hasil yang sangat membingungkan bagi pengguna yang memanggil
fungsi tersebut.)


\>at:=4; function f(expr,x,at) := expr(x); ...  
\>   f("at\*x^2",3,5) // computes 4\*3^2 not 5\*3^2


    36

Jika Anda ingin memakai nilai "at" yang berbeda dari nilai globalnya, Anda perlu
menambahkan "at=nilai".


\>at:=4; function f(expr,x,a) := expr(x,at=a); ...  
\>   f("at\*x^2",3,5)


    45

Sebagai catatan, koleksi pemanggilan (call collections, dibahas di bagian lain)
dapat memuat ekspresi. Jadi contoh di atas dapat dibuat sebagai berikut.


\>at:=4; function f(expr,x) := expr(x); ...  
\>   f({{"at\*x^2",at=5}},3)


    45

Ekspresi dalam x sering dipakai seperti fungsi.
Perhatikan bahwa mendefinisikan fungsi dengan nama yang sama seperti ekspresi
simbolik global akan menghapus variabel tersebut untuk menghindari kerancuan antara
ekspresi simbolik dan fungsi.


\>f &= 5\*x;

\>function f(x) := 6\*x;

\>f(2)


    12

Menurut konvensi, ekspresi simbolik atau numerik sebaiknya dinamai fx, fxy, dan
seterusnya. Skema penamaan ini sebaiknya tidak dipakai untuk fungsi.


\>fx &= diff(x^x,x); $&fx


$$x^{x}\,\left(\log x+1\right)$$Bentuk khusus ekspresi memungkinkan variabel apa pun sebagai parameter tanpa nama
pada evaluasi ekspresi, tidak hanya "x", "y", dan sebagainya. Untuk itu, awali
ekspresi dengan "@(variabel) ...".


\>"@(a,b) a^2+b^2", %(4,5)


    @(a,b) a^2+b^2
    41

Hal ini memungkinkan kita memanipulasi ekspresi dalam variabel lain untuk
fungsi-fungsi EMT yang memerlukan ekspresi dalam "x".


Cara paling dasar untuk mendefinisikan fungsi sederhana adalah menyimpan rumusnya
dalam ekspresi simbolik atau numerik. Jika variabel utamanya x, ekspresi tersebut
dapat dievaluasi seperti fungsi.


Seperti terlihat pada contoh berikut, variabel global terlihat (dapat dipakai) saat
evaluasi.


\>fx &= x^3-a\*x;  ...  
\>   a=1.2; fx(0.5)


    -0.475

Semua variabel lain dalam ekspresi dapat ditentukan saat evaluasi menggunakan
parameter bernama.


\>fx(0.5,a=1.1)


    -0.425

Ekspresi tidak harus simbolik. Hal ini diperlukan jika ekspresi memuat fungsi yang
hanya dikenal oleh kernel numerik, bukan oleh Maxima.


# Matematika Simbolik

EMT melakukan matematika simbolik dengan bantuan Maxima. Untuk keterangan rinci,
mulailah dengan tutorial berikut, atau telusuri referensi Maxima. Pengguna ahli
Maxima perlu mencatat bahwa terdapat perbedaan sintaks antara sintaks asli Maxima
dan sintaks default ekspresi simbolik di EMT.


Matematika simbolik terintegrasi secara mulus ke dalam Euler dengan &amp;. Setiap
ekspresi yang diawali dengan &amp; adalah ekspresi simbolik. Ekspresi itu dievaluasi dan
dicetak oleh Maxima.


Pertama-tama, Maxima memiliki aritmetika "tak hingga" yang dapat menangani bilangan
yang sangat besar.


\>$&44!


$$2658271574788448768043625811014615890319638528000000000$$Dengan cara ini, Anda dapat menghitung hasil yang besar secara eksak. Mari kita
hitung


\>$& 44!/(34!\*10!) // nilai C(44,10)


$$2481256778$$Tentu saja, Maxima memiliki fungsi yang lebih efisien untuk ini (demikian pula
bagian numerik EMT).


\>$binomial(44,10) //menghitung C(44,10) menggunakan fungsi binomial()


$$2481256778$$Untuk mempelajari fungsi tertentu lebih lanjut, klik dua kali fungsinya. Misalnya,
coba klik dua kali "&amp;binomial" pada baris perintah sebelumnya. Ini akan membuka
dokumentasi Maxima yang disediakan oleh para penulis program tersebut.


Anda juga akan mengetahui bahwa perintah berikut dapat digunakan.


\>$binomial(x,3) // C(x,3)


$$\frac{\left(x-2\right)\,\left(x-1\right)\,x}{6}$$Jika Anda ingin mengganti x dengan nilai tertentu, gunakan "with".


\>$&binomial(x,3) with x=10 // substitusi x=10 ke C(x,3)


$$120$$Dengan cara itu Anda dapat memakai solusi suatu persamaan pada persamaan lain.


Ekspresi simbolik dicetak oleh Maxima dalam bentuk 2D. Alasannya adalah adanya
bendera (flag) simbolik khusus pada string tersebut.


Seperti telah Anda lihat pada contoh-contoh sebelumnya dan berikutnya, jika LaTeX
terpasang di komputer Anda, Anda dapat mencetak ekspresi simbolik dengan LaTeX. Jika
tidak, perintah berikut akan memunculkan pesan galat.


Untuk mencetak ekspresi simbolik dengan LaTeX, gunakan $ di depan &amp; (atau &amp; boleh
dihilangkan) sebelum perintah. Jangan jalankan perintah Maxima dengan $ jika LaTeX
tidak terpasang.


\>$(3+x)/(x^2+1)


$$\frac{x+3}{x^2+1}$$Ekspresi simbolik di-parse (diuraikan) oleh Euler. Jika Anda memerlukan sintaks yang
kompleks dalam satu ekspresi, Anda dapat mengapit ekspresi tersebut dengan "...".
Menggunakan lebih dari sekadar ekspresi sederhana dimungkinkan, tetapi sangat tidak
dianjurkan.


\>&"v := 5; v^2"


    
                                      25
    

Untuk kelengkapan, perlu dicatat bahwa ekspresi simbolik dapat dipakai di dalam
program, tetapi harus diapit tanda kutip. Selain itu, akan jauh lebih efektif
memanggil Maxima pada waktu kompilasi jika memungkinkan.


\>$&expand((1+x)^4), $&factor(diff(%,x)) // diff: turunan, factor: faktor


$$x^4+4\,x^3+6\,x^2+4\,x+1$$$$4\,\left(x+1\right)^3$$Sekali lagi, % merujuk pada hasil sebelumnya.


Agar lebih mudah, kita simpan solusinya pada variabel simbolik. Variabel simbolik
didefinisikan dengan "&amp;=".


\>fx &= (x+1)/(x^4+1); $&fx


$$\frac{x+1}{x^4+1}$$Ekspresi simbolik dapat dipakai di dalam ekspresi simbolik lainnya.


\>$&factor(diff(fx,x))


$$\frac{-3\,x^4-4\,x^3+1}{\left(x^4+1\right)^2}$$Perintah Maxima dapat dimasukkan secara langsung. Awali baris perintah dengan "::".
Sintaks Maxima disesuaikan dengan sintaks EMT (disebut "mode kompatibilitas").


\>&factor(20!)


    
                             2432902008176640000
    

\>::: factor(10!)


    
                                   8  4  2
                                  2  3  5  7
    

\>:: factor(20!)


    
                            18  8  4  2
                           2   3  5  7  11 13 17 19
    

Jika Anda ahli Maxima, Anda mungkin ingin memakai sintaks asli Maxima. Anda dapat
melakukannya dengan ":::".


\>::: av:g$ av^2;


    
                                       2
                                      g
    

\>fx &= x^3\*exp(x), $fx


    
                                     3  x
                                    x  E
    

$$x^3\,e^{x}$$Variabel seperti itu dapat dipakai dalam ekspresi simbolik lainnya. Perhatikan bahwa
pada perintah berikut, ruas kanan &amp;= dievaluasi sebelum penugasan ke fx.


\>&(fx with x=5), $%, &float(%)


    
                                         5
                                    125 E
    

$$125\,e^5$$    
                              18551.64488782208
    

\>fx(5)


    18551.6448878

Untuk mengevaluasi ekspresi dengan nilai variabel tertentu, Anda dapat memakai
operator "with".


Baris perintah berikut juga memperlihatkan bahwa Maxima dapat mengevaluasi ekspresi
secara numerik dengan float().


\>&(fx with x=10)-(fx with x=5), &float(%)


    
                                    10        5
                              1000 E   - 125 E
    
    
                             2.20079141499189e+7
    

\>$factor(diff(fx,x,2))


$$x\,\left(x^2+6\,x+6\right)\,e^{x}$$Untuk mendapatkan kode LaTeX suatu ekspresi, Anda dapat memakai perintah tex.


\>tex(fx)


    x^3\,e^{x}

Ekspresi simbolik dapat dievaluasi seperti ekspresi numerik.


\>fx(0.5)


    0.206090158838

Pada ekspresi simbolik, cara ini tidak berfungsi karena tidak didukung Maxima.
Sebagai gantinya, gunakan sintaks "with" (bentuk yang lebih bagus dari perintah
at(...) pada Maxima).


\>$&fx with x=1/2


$$\frac{\sqrt{e}}{8}$$Penugasannya juga dapat berupa simbolik.


\>$&fx with x=1+t


$$\left(t+1\right)^3\,e^{t+1}$$Perintah solve menyelesaikan ekspresi simbolik terhadap suatu variabel di Maxima.
Hasilnya berupa vektor solusi.


\>$&solve(x^2+x=4,x)


$$\left[ x=\frac{-\sqrt{17}-1}{2} , x=\frac{\sqrt{17}-1}{2} \right] $$Bandingkan dengan perintah "solve" numerik di Euler, yang memerlukan nilai awal,
dan, secara opsional, nilai target.


\>solve("x^2+x",1,y=4)


    1.56155281281

Nilai numerik dari solusi simbolik dapat dihitung dengan mengevaluasi hasil simbolik
tersebut. Euler akan mengabaikan penugasan x= dan sebagainya. Jika Anda tidak
memerlukan hasil numerik untuk perhitungan selanjutnya, Anda juga dapat meminta
Maxima mencari nilai numeriknya.


\>sol &= solve(x^2+2\*x=4,x); $&sol, sol(), $&float(sol)


$$\left[ x=-\sqrt{5}-1 , x=\sqrt{5}-1 \right] $$    [-3.23607,  1.23607]

$$\left[ x=-3.23606797749979 , x=1.23606797749979 \right] $$Untuk mendapatkan solusi simbolik tertentu, gunakan "with" dan indeks.


\>$&solve(x^2+x=1,x), x2 &= x with %[2]; $&x2


$$\left[ x=\frac{-\sqrt{5}-1}{2} , x=\frac{\sqrt{5}-1}{2} \right] $$$$\frac{\sqrt{5}-1}{2}$$Untuk menyelesaikan sistem persamaan, gunakan vektor persamaan. Hasilnya berupa
vektor solusi.


\>sol &= solve([x+y=3,x^2+y^2=5],[x,y]); $&sol, $&x\*y with sol[1]


$$\left[ \left[ x=2 , y=1 \right]  , \left[ x=1 , y=2 \right] 
  \right] $$$$2$$Ekspresi simbolik dapat memiliki bendera (flag), yang menandakan perlakuan khusus di
Maxima. Beberapa flag dapat dipakai sebagai perintah juga, sebagian lainnya tidak.
Flag ditambahkan dengan "|" (bentuk yang lebih bagus dari "ev(...,flags)").


\>$& diff((x^3-1)/(x+1),x) //turunan bentuk pecahan


$$\frac{3\,x^2}{x+1}-\frac{x^3-1}{\left(x+1\right)^2}$$\>$& diff((x^3-1)/(x+1),x) | ratsimp //menyederhanakan pecahan


$$\frac{2\,x^3+3\,x^2+1}{x^2+2\,x+1}$$\>$&factor(%)


$$\frac{2\,x^3+3\,x^2+1}{\left(x+1\right)^2}$$* Fungsi


Di EMT, fungsi adalah program yang didefinisikan dengan perintah "function". Fungsi
dapat berupa fungsi satu baris atau fungsi multibaris.
Fungsi satu baris dapat berupa numerik atau simbolik. Fungsi satu baris numerik
didefinisikan dengan ":=" .


\>function f(x) := x\*sqrt(x^2+1)


Sebagai gambaran, kami tunjukkan semua kemungkinan definisi fungsi satu baris.
Fungsi dapat dievaluasi seperti fungsi bawaan Euler mana pun.


\>f(2)


    4.472135955

Fungsi ini juga bekerja untuk vektor, mengikuti bahasa matriks Euler, karena
ekspresi yang dipakai dalam fungsi telah divektorisasi.


\>f(0:0.1:1)


    [0,  0.100499,  0.203961,  0.313209,  0.430813,  0.559017,  0.699714,
    0.854459,  1.0245,  1.21083,  1.41421]

Fungsi dapat digambar grafiknya. Sebagai pengganti ekspresi, kita cukup memberikan
nama fungsinya.


Berbeda dengan ekspresi simbolik atau numerik, nama fungsi harus diberikan dalam
bentuk string.


\>solve("f",1,y=1)


    0.786151377757

Secara default, jika Anda perlu menimpa (overwrite) fungsi bawaan, Anda harus
menambahkan kata kunci "overwrite". Menimpa fungsi bawaan berbahaya dan dapat
menimbulkan masalah bagi fungsi lain yang bergantung padanya.


Anda tetap dapat memanggil fungsi bawaan tersebut sebagai "_...", jika fungsi itu
ada di inti Euler.


\>function overwrite sin (x) := \_sin(x°) // redine sine in degrees

\>sin(45)


    0.707106781187

Sebaiknya kita hapus redefinisi sin ini.


\>forget sin; sin(pi/4)


    0.707106781187

## Parameter Default

Fungsi numerik dapat memiliki parameter default.


\>function f(x,a=1) := a\*x^2


Jika parameter ini dihilangkan, nilai defaultnya dipakai.


\>f(4)


    16

Jika parameter diisi, nilai default ditimpa.


\>f(4,5)


    80

Parameter bernama (assigned parameter) juga menimpanya. Cara ini dipakai oleh banyak
fungsi Euler seperti plot2d, plot3d.


\>f(4,a=1)


    16

Jika suatu variabel bukan parameter, variabel itu harus bersifat global. Fungsi satu
baris dapat melihat variabel global.


\>function f(x) := a\*x^2

\>a=6; f(2)


    24

Tetapi parameter bernama menimpa nilai global.


Jika argumen tidak ada dalam daftar parameter yang telah ditentukan, argumen itu
harus dideklarasikan dengan ":="!


\>f(2,a:=5)


    20

Fungsi simbolik didefinisikan dengan "&amp;=". Fungsi ini didefinisikan di Euler dan
Maxima, dan bekerja di kedua "dunia". Ekspresi pendefinisiannya diproses oleh Maxima
sebelum didefinisikan.


\>function g(x) &= x^3-x\*exp(-x); $&g(x)


$$x^3-x\,e^ {- x }$$Fungsi simbolik dapat dipakai dalam ekspresi simbolik.


\>$&diff(g(x),x), $&% with x=4/3


$$x\,e^ {- x }-e^ {- x }+3\,x^2$$$$\frac{e^ {- \frac{4}{3} }}{3}+\frac{16}{3}$$Fungsi simbolik juga dapat dipakai dalam ekspresi numerik. Tentu saja, ini hanya
berfungsi jika EMT dapat menafsirkan semua yang ada di dalam fungsi tersebut.


\>g(5+g(1))


    178.635099908

Fungsi simbolik dapat dipakai untuk mendefinisikan fungsi atau ekspresi simbolik
lainnya.


\>function G(x) &= factor(integrate(g(x),x)); $&G(c) // integrate: mengintegralkan


$$\frac{e^ {- c }\,\left(c^4\,e^{c}+4\,c+4\right)}{4}$$\>solve(&g(x),0.5)


    0.703467422498

Perintah berikut juga berfungsi, karena Euler memakai ekspresi simbolik dalam fungsi
g jika tidak menemukan variabel simbolik g, dan jika ada fungsi simbolik g.


\>solve(&g,0.5)


    0.703467422498

\>function P(x,n) &= (2\*x-1)^n; $&P(x,n)


$$\left(2\,x-1\right)^{n}$$\>function Q(x,n) &= (x+2)^n; $&Q(x,n)


$$\left(x+2\right)^{n}$$\>$&P(x,4), $&expand(%)


$$\left(2\,x-1\right)^4$$$$16\,x^4-32\,x^3+24\,x^2-8\,x+1$$\>P(3,4)


    625

\>$&P(x,4)+ Q(x,3), $&expand(%)


$$\left(2\,x-1\right)^4+\left(x+2\right)^3$$$$16\,x^4-31\,x^3+30\,x^2+4\,x+9$$\>$&P(x,4)-Q(x,3), $&expand(%), $&factor(%)


$$\left(2\,x-1\right)^4-\left(x+2\right)^3$$$$16\,x^4-33\,x^3+18\,x^2-20\,x-7$$$$16\,x^4-33\,x^3+18\,x^2-20\,x-7$$\>$&P(x,4)\*Q(x,3), $&expand(%), $&factor(%)


$$\left(x+2\right)^3\,\left(2\,x-1\right)^4$$$$16\,x^7+64\,x^6+24\,x^5-120\,x^4-15\,x^3+102\,x^2-52\,x+8$$$$\left(x+2\right)^3\,\left(2\,x-1\right)^4$$\>$&P(x,4)/Q(x,1), $&expand(%), $&factor(%)


$$\frac{\left(2\,x-1\right)^4}{x+2}$$$$\frac{16\,x^4}{x+2}-\frac{32\,x^3}{x+2}+\frac{24\,x^2}{x+2}-\frac{8
 \,x}{x+2}+\frac{1}{x+2}$$$$\frac{\left(2\,x-1\right)^4}{x+2}$$\>function f(x) &= x^3-x; $&f(x)


$$x^3-x$$Dengan &amp;= fungsi bersifat simbolik, dan dapat dipakai dalam ekspresi simbolik
lainnya.


\>$&integrate(f(x),x)


$$\frac{x^4}{4}-\frac{x^2}{2}$$Dengan := fungsi bersifat numerik. Contoh yang baik adalah integral tentu seperti


yang tidak dapat dievaluasi secara simbolik.


Jika kita mendefinisikan ulang fungsi dengan kata kunci "map", fungsi itu dapat
dipakai untuk vektor x. Secara internal, fungsi dipanggil sekali untuk setiap nilai
x, dan hasilnya disimpan dalam sebuah vektor.


\>function map f(x) := integrate("x^x",1,x)

\>f(0:0.5:2)


    [-0.783431,  -0.410816,  0,  0.676863,  2.05045]

Fungsi dapat memiliki nilai default untuk parameternya.


\>function mylog (x,base=10) := ln(x)/ln(base);


Sekarang fungsi dapat dipanggil dengan atau tanpa parameter "base".


\>mylog(100), mylog(2^6.7,2)


    2
    6.7

Selain itu, parameter bernama juga dapat digunakan.


\>mylog(E^2,base=E)


    2

Sering kali kita ingin memakai fungsi untuk vektor pada satu tempat, dan untuk
elemen tunggal di tempat lain. Hal ini dimungkinkan dengan parameter vektor.


\>function f([a,b]) &= a^2+b^2-a\*b+b; $&f(a,b), $&f(x,y)


$$b^2-a\,b+b+a^2$$$$y^2-x\,y+y+x^2$$Fungsi simbolik seperti itu dapat dipakai untuk variabel simbolik.


Tetapi fungsi tersebut juga dapat dipakai untuk vektor numerik.


\>v=[3,4]; f(v)


    17

Ada pula fungsi simbolik murni, yang tidak dapat dipakai secara numerik.


\>function lapl(expr,x,y) &&= diff(expr,x,2)+diff(expr,y,2)//turunan parsial kedua


    
                     diff(expr, y, 2) + diff(expr, x, 2)
    

\>$&realpart((x+I\*y)^4), $&lapl(%,x,y)


$$y^4-6\,x^2\,y^2+x^4$$$$0$$Tetapi tentu saja fungsi ini dapat dipakai dalam ekspresi simbolik atau dalam
definisi fungsi simbolik.


\>function f(x,y) &= factor(lapl((x+y^2)^5,x,y)); $&f(x,y)


$$10\,\left(y^2+x\right)^3\,\left(9\,y^2+x+2\right)$$Ringkasnya:


  - &amp;= mendefinisikan fungsi simbolik,  
  - := mendefinisikan fungsi numerik,  
  - &amp;&amp;= mendefinisikan fungsi simbolik murni.  

* Menyelesaikan Ekspresi


Ekspresi dapat diselesaikan secara numerik maupun simbolik.


Untuk menyelesaikan ekspresi sederhana dengan satu variabel, kita dapat memakai
fungsi solve(). Fungsi ini memerlukan nilai awal untuk memulai pencarian. Secara
internal, solve() memakai metode secant.


\>solve("x^2-2",1)


    1.41421356237

Cara ini juga berlaku untuk ekspresi simbolik. Perhatikan fungsi berikut.


\>$&solve(x^2=2,x)


$$\left[ x=-\sqrt{2} , x=\sqrt{2} \right] $$\>$&solve(x^2-2,x)


$$\left[ x=-\sqrt{2} , x=\sqrt{2} \right] $$\>$&solve(a\*x^2+b\*x+c=0,x)


$$\left[ x=\frac{-\sqrt{b^2-4\,a\,c}-b}{2\,a} , x=\frac{\sqrt{b^2-4\,
 a\,c}-b}{2\,a} \right] $$\>$&solve([a\*x+b\*y=c,d\*x+e\*y=f],[x,y])


$$\left[ \left[ x=-\frac{c\,e}{b\,\left(d-5\right)-a\,e} , y=\frac{c
 \,\left(d-5\right)}{b\,\left(d-5\right)-a\,e} \right]  \right] $$\>px &= 4\*x^8+x^7-x^4-x; $&px


$$4\,x^8+x^7-x^4-x$$Sekarang kita mencari titik di mana polinomial bernilai 2. Pada solve(), nilai
target default y=0 dapat diubah dengan variabel bernama.
Kita gunakan y=2 dan memeriksanya dengan mengevaluasi polinomial di titik hasil
sebelumnya.


\>solve(px,1,y=2), px(%)


    0.966715594851
    2

Menyelesaikan ekspresi simbolik dalam bentuk simbolik menghasilkan daftar solusi.
Kita memakai solver simbolik solve() yang disediakan oleh Maxima.


\>sol &= solve(x^2-x-1,x); $&sol


$$\left[ x=\frac{1-\sqrt{5}}{2} , x=\frac{\sqrt{5}+1}{2} \right] $$Cara termudah untuk mendapatkan nilai numeriknya adalah mengevaluasi solusi tersebut
secara numerik seperti sebuah ekspresi.


\>longest sol()


        -0.6180339887498949       1.618033988749895 

Untuk memakai solusi secara simbolik dalam ekspresi lain, cara termudah adalah
dengan "with".


\>$&x^2 with sol[1], $&expand(x^2-x-1 with sol[2])


$$\frac{\left(\sqrt{5}-1\right)^2}{4}$$$$0$$Sistem persamaan dapat diselesaikan secara simbolik dengan vektor persamaan dan
solver simbolik solve(). Jawabannya berupa daftar dari daftar persamaan.


\>$&solve([x+y=2,x^3+2\*y+x=4],[x,y])


$$\left[ \left[ x=-1 , y=3 \right]  , \left[ x=1 , y=1 \right]  , 
 \left[ x=0 , y=2 \right]  \right] $$Fungsi f() dapat melihat variabel global. Tetapi sering kali kita ingin memakai
parameter lokal. Misalnya untuk menyelesaikan persamaan


dengan a=3.


\>function f(x,a) := x^a-a^x;


Salah satu cara untuk meneruskan parameter tambahan ke f() adalah memakai daftar
(list) berisi nama fungsi dan parameternya (cara lain adalah parameter titik koma).


\>solve({{"f",3}},2,y=0.1)


    2.54116291558

Cara ini juga berlaku untuk ekspresi. Tetapi dalam hal ini harus dipakai elemen
daftar bernama. (Keterangan lebih lanjut tentang daftar ada pada tutorial tentang
sintaks EMT).


\>solve({{"x^a-a^x",a=3}},2,y=0.1)


    2.54116291558

# Menyelesaikan Pertidaksamaan

Untuk menyelesaikan pertidaksamaan, EMT tidak akan dapat melakukannya,
melainkan dengan bantuan Maxima, artinya secara eksak (simbolik).
Perintah Maxima yang digunakan adalah fourier_elim(), yang harus
dipanggil dengan perintah "load(fourier_elim)" terlebih dahulu.


\>&load(fourier\_elim)


    
            C:/Program Files/Euler x64/maxima/share/maxima/5.35.1/share/f\
    ourier_elim/fourier_elim.lisp
    

\>$&fourier\_elim([x^2 - 1\>0],[x]) // x^2-1 \> 0


$$\left[ 1<x \right] \lor \left[ x<-1 \right] $$\>$&fourier\_elim([x^2 - 1<0],[x]) // x^2-1 < 0


$$\left[ -1<x , x<1 \right] $$\>$&fourier\_elim([x^2 - 1 # 0],[x]) // x^-1 <\> 0


$$\left[ -1<x , x<1 \right] \lor \left[ 1<x \right] \lor \left[ x<-1
  \right] $$\>$&fourier\_elim([x # 6],[x])


$$\left[ x<6 \right] \lor \left[ 6<x \right] $$\>$&fourier\_elim([x < 1, x \> 1],[x]) // tidak memiliki penyelesaian


$${\it emptyset}$$\>$&fourier\_elim([minf < x, x < inf],[x]) // solusinya R


$${\it universalset}$$\>$&fourier\_elim([x^3 - 1 \> 0],[x])


$$\left[ 1<x , x^2+x+1>0 \right] \lor \left[ x<1 , -x^2-x-1>0
  \right] $$\>$&fourier\_elim([cos(x) < 1/2],[x]) // ??? gagal


$$\left[ 1-2\,\cos x>0 \right] $$\>$&fourier\_elim([y-x < 5, x - y < 7, 10 < y],[x,y]) // sistem pertidaksamaan


$$\left[ y-5<x , x<y+7 , 10<y \right] $$\>$&fourier\_elim([y-x < 5, x - y < 7, 10 < y],[y,x])


$$\left[ {\it max}\left(10 , x-7\right)<y , y<x+5 , 5<x \right] $$\>$&fourier\_elim((x + y < 5) and (x - y \>8),[x,y])


$$\left[ y+8<x , x<5-y , y<-\frac{3}{2} \right] $$\>$&fourier\_elim(((x + y < 5) and x < 1) or  (x - y \>8),[x,y])


$$\left[ y+8<x \right] \lor \left[ x<{\it min}\left(1 , 5-y\right)
  \right] $$\>&fourier\_elim([max(x,y) \> 6, x # 8, abs(y-1) \> 12],[x,y])


    
            [6 &lt; x, x &lt; 8, y &lt; - 11] or [8 &lt; x, y &lt; - 11]
     or [x &lt; 8, 13 &lt; y] or [x = y, 13 &lt; y] or [8 &lt; x, x &lt; y, 13 &lt; y]
     or [y &lt; x, 13 &lt; y]
    

\>$&fourier\_elim([(x+6)/(x-9) <= 6],[x])


$$\left[ x=12 \right] \lor \left[ 12<x \right] \lor \left[ x<9
  \right] $$# Bahasa Matriks

Dokumentasi inti EMT memuat pembahasan rinci tentang bahasa matriks Euler.


Vektor dan matriks dimasukkan dengan kurung siku, elemen dipisahkan dengan koma, dan
baris dipisahkan dengan titik koma.


\>A=[1,2;3,4]


                1             2 
                3             4 

Hasil kali matriks dinyatakan dengan tanda titik.


\>b=[3;4]


                3 
                4 

\>b' // transpose b


    [3,  4]

\>inv(A) //inverse A


               -2             1 
              1.5          -0.5 

\>A.b //perkalian matriks


               11 
               25 

\>A.inv(A)


                1             0 
                0             1 

Inti dari bahasa matriks adalah bahwa semua fungsi dan operator bekerja elemen demi
elemen.


\>A.A


                7            10 
               15            22 

\>A^2 //perpangkatan elemen2 A


                1             4 
                9            16 

\>A.A.A


               37            54 
               81           118 

\>power(A,3) //perpangkatan matriks


               37            54 
               81           118 

\>A/A //pembagian elemen-elemen matriks yang seletak


                1             1 
                1             1 

\>A/b //pembagian elemen2 A oleh elemen2 b kolom demi kolom (karena b vektor kolom)


         0.333333      0.666667 
             0.75             1 

\>A\\b // hasilkali invers A dan b, A^(-1)b 


               -2 
              2.5 

\>inv(A).b


               -2 
              2.5 

\>A\\A   //A^(-1)A


                1             0 
                0             1 

\>inv(A).A


                1             0 
                0             1 

\>A\*A //perkalin elemen-elemen matriks seletak


                1             4 
                9            16 

Ini bukan hasil kali matriks, melainkan perkalian elemen demi elemen. Hal yang sama
berlaku untuk vektor.


\>b^2 // perpangkatan elemen-elemen matriks/vektor


                9 
               16 

Jika salah satu operan adalah vektor atau skalar, operan itu diperluas secara wajar.


\>2\*A


                2             4 
                6             8 

Misalnya, jika operannya vektor kolom, elemen-elemennya dikenakan pada semua baris
A.


\>[1,2]\*A


                1             4 
                3             8 

Jika operannya vektor baris, vektor itu dikenakan pada semua kolom A.


\>A\*[2,3]


                2             6 
                6            12 

Perkalian ini dapat dibayangkan seakan-akan vektor baris v digandakan hingga
membentuk matriks yang berukuran sama dengan A.


\>dup([1,2],2) // dup: menduplikasi/menggandakan vektor [1,2] sebanyak 2 kali (baris)


                1             2 
                1             2 

\>A\*dup([1,2],2) 


                1             4 
                3             8 

Hal ini juga berlaku untuk dua vektor, yang satu vektor baris dan yang lain vektor
kolom. Kita hitung i*j untuk i,j dari 1 sampai 5. Triknya adalah mengalikan 1:5
dengan transposnya. Bahasa matriks Euler secara otomatis membuat tabel nilai.


\>(1:5)\*(1:5)' // hasilkali elemen-elemen vektor baris dan vektor kolom


                1             2             3             4             5 
                2             4             6             8            10 
                3             6             9            12            15 
                4             8            12            16            20 
                5            10            15            20            25 

Sekali lagi, ingat bahwa ini bukan hasil kali matriks!


\>(1:5).(1:5)' // hasilkali vektor baris dan vektor kolom


    55

\>sum((1:5)\*(1:5)) // sama hasilnya


    55

Bahkan operator seperti &lt; atau == bekerja dengan cara yang sama.


\>(1:10)<6 // menguji elemen-elemen yang kurang dari 6


    [1,  1,  1,  1,  1,  0,  0,  0,  0,  0]

Misalnya, kita dapat menghitung banyaknya elemen yang memenuhi syarat tertentu
dengan fungsi sum().


\>sum((1:10)<6) // banyak elemen yang kurang dari 6


    5

Euler memiliki operator perbandingan, seperti "==", yang memeriksa kesamaan.
Kita memperoleh vektor 0 dan 1, di mana 1 berarti benar.


\>t=(1:10)^2; t==25 //menguji elemen2 t yang sama dengan 25 (hanya ada 1)


    [0,  0,  0,  0,  1,  0,  0,  0,  0,  0]

Dari vektor seperti itu, "nonzeros" memilih elemen-elemen yang tidak nol.
Dalam hal ini, kita memperoleh indeks semua elemen yang lebih besar dari 50.


\>nonzeros(t\>50) //indeks elemen2 t yang lebih besar daripada 50


    [8,  9,  10]

Tentu saja, kita dapat memakai vektor indeks ini untuk mengambil nilai-nilai yang
bersesuaian di t.


\>t[nonzeros(t\>50)] //elemen2 t yang lebih besar daripada 50


    [64,  81,  100]

Sebagai contoh, mari kita cari semua kuadrat dari bilangan 1 sampai 1000 yang
bersisa 5 modulo 11 dan bersisa 3 modulo 13.


\>t=1:1000; nonzeros(mod(t^2,11)==5 && mod(t^2,13)==3)


    [4,  48,  95,  139,  147,  191,  238,  282,  290,  334,  381,  425,
    433,  477,  524,  568,  576,  620,  667,  711,  719,  763,  810,  854,
    862,  906,  953,  997]

EMT tidak sepenuhnya efektif untuk perhitungan bilangan bulat, karena secara
internal memakai bilangan floating point presisi ganda. Namun, EMT sering kali
sangat berguna.


Kita dapat memeriksa keprimaan. Mari kita cari tahu berapa banyak bilangan berbentuk
kuadrat ditambah 1 yang prima.


\>t=1:1000; length(nonzeros(isprime(t^2+1)))


    112

Fungsi nonzeros() hanya bekerja untuk vektor. Untuk matriks, ada mnonzeros().


\>seed(2); A=random(3,4)


         0.765761      0.401188      0.406347      0.267829 
          0.13673      0.390567      0.495975      0.952814 
         0.548138      0.006085      0.444255      0.539246 

Fungsi ini mengembalikan indeks elemen-elemen yang tidak nol.


\>k=mnonzeros(A<0.4) //indeks elemen2 A yang kurang dari 0,4


                1             4 
                2             1 
                2             2 
                3             2 

Indeks-indeks ini dapat dipakai untuk mengubah elemen-elemen menjadi suatu nilai.


\>mset(A,k,0) //mengganti elemen2 suatu matriks pada indeks tertentu


         0.765761      0.401188      0.406347             0 
                0             0      0.495975      0.952814 
         0.548138             0      0.444255      0.539246 

Fungsi mset() juga dapat mengganti elemen-elemen pada indeks tersebut dengan
entri-entri dari matriks lain.


\>mset(A,k,-random(size(A)))


         0.765761      0.401188      0.406347     -0.126917 
        -0.122404     -0.691673      0.495975      0.952814 
         0.548138     -0.483902      0.444255      0.539246 

Dan elemen-elemen tersebut dapat diambil sebagai sebuah vektor.


\>mget(A,k)


    [0.267829,  0.13673,  0.390567,  0.006085]

Fungsi lain yang berguna adalah extrema, yang mengembalikan nilai minimum dan
maksimum pada setiap baris matriks beserta posisinya.


\>ex=extrema(A)


         0.267829             4      0.765761             1 
          0.13673             1      0.952814             4 
         0.006085             2      0.548138             1 

Kita dapat memakainya untuk mengambil nilai maksimum pada setiap baris.


\>ex[,3]'


    [0.765761,  0.952814,  0.548138]

Tentu saja, ini sama dengan fungsi max().


\>max(A)'


    [0.765761,  0.952814,  0.548138]

Tetapi dengan mget(), kita dapat mengambil indeks dan memakai informasi ini untuk
mengambil elemen pada posisi yang sama dari matriks lain.


\>j=(1:rows(A))'|ex[,4], mget(-A,j)


                1             1 
                2             4 
                3             1 
    [-0.765761,  -0.952814,  -0.548138]

# Fungsi Matriks Lain (Membangun Matriks)

Untuk membangun matriks, kita dapat menumpuk satu matriks di atas matriks lain. Jika
banyak kolomnya tidak sama, matriks yang lebih pendek diisi dengan 0.


\>v=1:3; v\_v


                1             2             3 
                1             2             3 

Demikian pula, kita dapat menempelkan satu matriks di sisi matriks lain, jika banyak
barisnya sama.


\>A=random(3,4); A|v'


         0.032444     0.0534171      0.595713      0.564454             1 
          0.83916      0.175552      0.396988       0.83514             2 
        0.0257573      0.658585      0.629832      0.770895             3 

Jika banyak barisnya tidak sama, matriks yang lebih pendek diisi dengan 0.
Ada satu pengecualian untuk aturan ini. Bilangan real yang ditempelkan pada matriks
akan dipakai sebagai kolom yang seluruhnya berisi bilangan real tersebut.


\>A|1


         0.032444     0.0534171      0.595713      0.564454             1 
          0.83916      0.175552      0.396988       0.83514             1 
        0.0257573      0.658585      0.629832      0.770895             1 

Kita dapat membuat matriks dari vektor baris dan vektor kolom.


\>[v;v]


                1             2             3 
                1             2             3 

\>[v',v']


                1             1 
                2             2 
                3             3 

Tujuan utamanya adalah menafsirkan vektor ekspresi menjadi vektor kolom.


\>"[x,x^2]"(v')


                1             1 
                2             4 
                3             9 

Untuk mengetahui ukuran A, kita dapat memakai fungsi-fungsi berikut.


\>C=zeros(2,4); rows(C), cols(C), size(C), length(C)


    2
    4
    [2,  4]
    4

Untuk vektor, ada length().


\>length(2:10)


    9

Ada banyak fungsi lain yang membangkitkan matriks.


\>ones(2,2)


                1             1 
                1             1 

Fungsi ini juga dapat dipakai dengan satu parameter. Untuk mendapatkan vektor dengan
bilangan selain 1, gunakan cara berikut.


\>ones(5)\*6


    [6,  6,  6,  6,  6]

Matriks bilangan acak juga dapat dibangkitkan dengan random (distribusi seragam)
atau normal (distribusi Gauß).


\>random(2,2)


          0.66566      0.831835 
            0.977      0.544258 

Berikut fungsi lain yang berguna, yang menyusun ulang elemen-elemen suatu matriks
menjadi matriks lain.


\>redim(1:9,3,3) // menyusun elemen2 1, 2, 3, ..., 9 ke bentuk matriks 3x3


                1             2             3 
                4             5             6 
                7             8             9 

Dengan fungsi berikut, kita dapat memakai fungsi ini dan fungsi dup untuk menulis
fungsi rep(), yang mengulang suatu vektor sebanyak n kali.


\>function rep(v,n) := redim(dup(v,n),1,n\*cols(v))


Mari kita uji.


\>rep(1:3,5)


    [1,  2,  3,  1,  2,  3,  1,  2,  3,  1,  2,  3,  1,  2,  3]

Fungsi multdup() menggandakan elemen-elemen suatu vektor.


\>multdup(1:3,5), multdup(1:3,[2,3,2])


    [1,  1,  1,  1,  1,  2,  2,  2,  2,  2,  3,  3,  3,  3,  3]
    [1,  1,  2,  2,  2,  3,  3]

Fungsi flipx() dan flipy() membalik urutan baris atau kolom suatu matriks. Artinya,
fungsi flipx() membalik secara horizontal.


\>flipx(1:5) //membalik elemen2 vektor baris


    [5,  4,  3,  2,  1]

Untuk rotasi, Euler memiliki rotleft() dan rotright().


\>rotleft(1:5) // memutar elemen2 vektor baris


    [2,  3,  4,  5,  1]

Fungsi khusus drop(v,i) menghapus elemen-elemen dengan indeks i dari vektor v.


\>drop(10:20,3)


    [10,  11,  13,  14,  15,  16,  17,  18,  19,  20]

Perhatikan bahwa vektor i pada drop(v,i) merujuk pada indeks elemen di v, bukan
nilai elemennya. Jika Anda ingin menghapus elemen berdasarkan nilainya, Anda perlu
mencari elemen-elemen itu terlebih dahulu. Fungsi indexof(v,x) dapat dipakai untuk
mencari elemen x pada vektor v yang terurut.


\>v=primes(50), i=indexof(v,10:20), drop(v,i)


    [2,  3,  5,  7,  11,  13,  17,  19,  23,  29,  31,  37,  41,  43,  47]
    [0,  5,  0,  6,  0,  0,  0,  7,  0,  8,  0]
    [2,  3,  5,  7,  23,  29,  31,  37,  41,  43,  47]

Seperti terlihat, tidak masalah jika memasukkan indeks di luar jangkauan (seperti
0), indeks ganda, maupun indeks yang tidak terurut.


\>drop(1:10,shuffle([0,0,5,5,7,12,12]))


    [1,  2,  3,  4,  6,  8,  9,  10]

Ada beberapa fungsi khusus untuk mengatur diagonal atau membangkitkan matriks
diagonal. Kita mulai dengan matriks identitas.


\>A=id(5) // matriks identitas 5x5


                1             0             0             0             0 
                0             1             0             0             0 
                0             0             1             0             0 
                0             0             0             1             0 
                0             0             0             0             1 

Kemudian kita atur diagonal bawah (-1) menjadi 1:4.


\>setdiag(A,-1,1:4) //mengganti diagonal di bawah diagonal utama


                1             0             0             0             0 
                1             1             0             0             0 
                0             2             1             0             0 
                0             0             3             1             0 
                0             0             0             4             1 

Perhatikan bahwa kita tidak mengubah matriks A. Kita mendapatkan matriks baru
sebagai hasil setdiag().
Berikut fungsi yang mengembalikan matriks tridiagonal.


\>function tridiag (n,a,b,c) := setdiag(setdiag(b\*id(n),1,c),-1,a); ...  
\>   tridiag(5,1,2,3)


                2             3             0             0             0 
                1             2             3             0             0 
                0             1             2             3             0 
                0             0             1             2             3 
                0             0             0             1             2 

Diagonal suatu matriks juga dapat diambil dari matriksnya. Untuk memperagakannya,
kita susun ulang vektor 1:9 menjadi matriks 3x3.


\>A=redim(1:9,3,3)


                1             2             3 
                4             5             6 
                7             8             9 

Sekarang kita dapat mengambil diagonalnya.


\>d=getdiag(A,0)


    [1,  5,  9]

Misalnya, kita dapat membagi matriks dengan diagonalnya. Bahasa matriks memastikan
bahwa vektor kolom d dikenakan pada matriks baris demi baris.


\>fraction A/d'


            1         2         3 
          4/5         1       6/5 
          7/9       8/9         1 

# Vektorisasi

Hampir semua fungsi di Euler juga bekerja untuk masukan matriks dan vektor, selama
masuk akal.


Misalnya, fungsi sqrt() menghitung akar kuadrat semua elemen vektor atau matriks.


\>sqrt(1:3)


    [1,  1.41421,  1.73205]

Dengan demikian Anda dapat dengan mudah membuat tabel nilai. Ini adalah salah satu
cara menggambar grafik fungsi (cara lainnya memakai ekspresi).


\>x=1:0.01:5; y=log(x)/x^2; // terlalu panjang untuk ditampikan


Dengan cara ini dan operator titik dua a:delta:b, vektor nilai fungsi dapat dibuat
dengan mudah.


Pada contoh berikut, kita bangkitkan vektor nilai t[i] dengan jarak 0.1 dari -1
sampai 1. Kemudian kita bangkitkan vektor nilai fungsi


\>t=-1:0.1:1; s=t^3-t


    [0,  0.171,  0.288,  0.357,  0.384,  0.375,  0.336,  0.273,  0.192,
    0.099,  0,  -0.099,  -0.192,  -0.273,  -0.336,  -0.375,  -0.384,
    -0.357,  -0.288,  -0.171,  0]

EMT memperluas operator untuk skalar, vektor, dan matriks dengan cara yang wajar.


Misalnya, vektor kolom dikali vektor baris diperluas menjadi matriks jika suatu
operator dikenakan. Pada contoh berikut, v' adalah vektor transposnya (vektor
kolom).


\>shortest (1:5)\*(1:5)'


         1      2      3      4      5 
         2      4      6      8     10 
         3      6      9     12     15 
         4      8     12     16     20 
         5     10     15     20     25 

Perhatikan bahwa ini sangat berbeda dengan hasil kali matriks. Hasil kali matriks
dinyatakan dengan titik "." di EMT.


\>(1:5).(1:5)'


    55

Secara default, vektor baris dicetak dalam format yang ringkas.


\>[1,2,3,4]


    [1,  2,  3,  4]

Untuk matriks, operator khusus . menyatakan perkalian matriks, dan A' menyatakan
transpos. Matriks 1x1 dapat dipakai seperti bilangan real.


\>v:=[1,2]; v.v', %^2


    5
    25

Untuk mentranspos matriks, kita pakai tanda apostrof.


\>v=1:4; v'


                1 
                2 
                3 
                4 

Jadi kita dapat menghitung matriks A dikali vektor b.


\>A=[1,2,3,4;5,6,7,8]; A.v'


               30 
               70 

Perhatikan bahwa v masih berupa vektor baris. Jadi v'.v berbeda dengan v.v'.


\>v'.v


                1             2             3             4 
                2             4             6             8 
                3             6             9            12 
                4             8            12            16 

v.v' menghitung kuadrat norma v untuk vektor baris v. Hasilnya berupa vektor 1x1,
yang bekerja seperti bilangan real.


\>v.v'


    30

Ada pula fungsi norm (di samping banyak fungsi Aljabar Linear lainnya).


\>norm(v)^2


    30

Operator dan fungsi mengikuti bahasa matriks Euler.
Berikut ringkasan aturannya.


  - Fungsi yang dikenakan pada vektor atau matriks dikenakan pada setiap elemen.  
  - Operator yang bekerja pada dua matriks berukuran sama dikenakan secara berpasangan pada elemen-elemennya.  
  - Jika kedua matriks berbeda ukuran, keduanya diperluas dengan cara yang wajar sehingga berukuran sama.  

Misalnya, skalar dikali vektor mengalikan nilai tersebut dengan setiap elemen
vektor. Atau matriks dikali vektor (dengan *, bukan .) memperluas vektor menjadi
seukuran matriks dengan menggandakannya.


Berikut kasus sederhana dengan operator ^.


\>[1,2,3]^2


    [1,  4,  9]

Berikut kasus yang lebih rumit. Vektor baris dikali vektor kolom memperluas keduanya
dengan menggandakan.


\>v:=[1,2,3]; v\*v'


                1             2             3 
                2             4             6 
                3             6             9 

Perhatikan bahwa hasil kali skalar memakai hasil kali matriks, bukan *!


\>v.v'


    14

Ada banyak fungsi untuk matriks. Berikut daftar singkatnya. Anda sebaiknya membaca
dokumentasi untuk keterangan lebih lanjut tentang perintah-perintah ini.


  sum,prod       menghitung jumlah dan hasil kali setiap baris  
  cumsum,cumprod melakukan hal yang sama secara kumulatif  
  max,min        menghitung nilai ekstrem setiap baris  
  extrema        mengembalikan vektor berisi informasi nilai ekstrem  
  diag(A,i)      mengembalikan diagonal ke-i  
  setdiag(A,i,v) mengatur diagonal ke-i  
  id(n)          matriks identitas  
  det(A)         determinan  
  charpoly(A)    polinomial karakteristik  
  eigenvalues(A) nilai-nilai eigen  

\>v\*v, sum(v\*v), cumsum(v\*v)


    [1,  4,  9]
    14
    [1,  5,  14]

Operator : membangkitkan vektor baris dengan jarak sama, dan secara opsional dengan
ukuran langkah tertentu.


\>1:4, 1:2:10


    [1,  2,  3,  4]
    [1,  3,  5,  7,  9]

Untuk menggabungkan matriks dan vektor, ada operator "|" dan "_".


\>[1,2,3]|[4,5], [1,2,3]\_1


    [1,  2,  3,  4,  5]
                1             2             3 
                1             1             1 

Elemen matriks dirujuk dengan "A[i,j]".


\>A:=[1,2,3;4,5,6;7,8,9]; A[2,3]


    6

Untuk vektor baris atau kolom, v[i] adalah elemen ke-i vektor. Untuk matriks, ini
mengembalikan seluruh baris ke-i matriks.


\>v:=[2,4,6,8]; v[3], A[3]


    6
    [7,  8,  9]

Indeks juga dapat berupa vektor baris indeks. Tanda : menyatakan semua indeks.


\>v[1:2], A[:,2]


    [2,  4]
                2 
                5 
                8 

Bentuk singkat untuk : adalah menghilangkan indeks sama sekali.


\>A[,2:3]


                2             3 
                5             6 
                8             9 

Untuk keperluan vektorisasi, elemen-elemen matriks dapat diakses seakan-akan elemen
vektor.


\>A{4}


    4

Matriks juga dapat diratakan (flatten) dengan fungsi redim(). Hal ini
diimplementasikan pada fungsi flatten().


\>redim(A,1,prod(size(A))), flatten(A)


    [1,  2,  3,  4,  5,  6,  7,  8,  9]
    [1,  2,  3,  4,  5,  6,  7,  8,  9]

Untuk memakai matriks sebagai tabel, mari kita kembali ke format default dan
menghitung tabel nilai sinus dan kosinus. Perhatikan bahwa sudut secara default
dalam radian.


\>defformat; w=0°:45°:360°; w=w'; deg(w)


                0 
               45 
               90 
              135 
              180 
              225 
              270 
              315 
              360 

Sekarang kita tambahkan kolom-kolom pada matriks.


\>M = deg(w)|w|cos(w)|sin(w)


                0             0             1             0 
               45      0.785398      0.707107      0.707107 
               90        1.5708             0             1 
              135       2.35619     -0.707107      0.707107 
              180       3.14159            -1             0 
              225       3.92699     -0.707107     -0.707107 
              270       4.71239             0            -1 
              315       5.49779      0.707107     -0.707107 
              360       6.28319             1             0 

Dengan bahasa matriks, kita dapat membuat beberapa tabel dari beberapa fungsi
sekaligus.


Pada contoh berikut, kita hitung t[j]^i untuk i dari 1 sampai n. Kita memperoleh
matriks yang setiap barisnya adalah tabel t^i untuk satu nilai i. Artinya, matriks
tersebut memiliki elemen-elemen


Fungsi yang tidak bekerja untuk masukan vektor sebaiknya "divektorisasi". Hal ini
dapat dicapai dengan kata kunci "map" pada definisi fungsi. Dengan demikian fungsi
akan dievaluasi untuk setiap elemen parameter vektor.


Integral numerik integrate() hanya bekerja untuk batas interval skalar. Jadi kita
perlu memvektorisasinya.


\>function map f(x) := integrate("x^x",1,x)


Kata kunci "map" memvektorisasi fungsi. Fungsi sekarang akan bekerja untuk vektor
bilangan.


\>f([1:5])


    [0,  2.05045,  13.7251,  113.336,  1241.03]

# Submatriks dan Elemen Matriks

Untuk mengakses elemen matriks, gunakan notasi kurung siku.


\>A=[1,2,3;4,5,6;7,8,9], A[2,2]


                1             2             3 
                4             5             6 
                7             8             9 
    5

Kita dapat mengakses satu baris penuh dari matriks.


\>A[2]


    [4,  5,  6]

Pada vektor baris atau vektor kolom, ini mengembalikan satu elemen vektor.


\>v=1:3; v[2]


    2

Agar memperoleh baris pertama untuk matriks 1xn maupun mxn, tentukan semua kolom
dengan indeks kedua yang kosong.


\>A[2,]


    [4,  5,  6]

Jika indeksnya berupa vektor indeks, Euler akan mengembalikan baris-baris matriks
yang bersesuaian.
Di sini kita ingin baris pertama dan kedua dari A.


\>A[[1,2]]


                1             2             3 
                4             5             6 

Kita bahkan dapat mengurutkan ulang A dengan vektor indeks. Tepatnya, di sini kita
tidak mengubah A, melainkan menghitung versi A yang urutannya diubah.


\>A[[3,2,1]]


                7             8             9 
                4             5             6 
                1             2             3 

Trik indeks ini juga berlaku untuk kolom.
Contoh ini memilih semua baris A serta kolom kedua dan ketiga.


\>A[1:3,2:3]


                2             3 
                5             6 
                8             9 

Sebagai singkatan, ":" menyatakan semua indeks baris atau kolom.


\>A[:,3]


                3 
                6 
                9 

Alternatif lain, biarkan indeks pertama kosong.


\>A[,2:3]


                2             3 
                5             6 
                8             9 

Kita juga dapat mengambil baris terakhir A.


\>A[-1]


    [7,  8,  9]

Sekarang mari kita ubah elemen-elemen A dengan memberikan nilai pada suatu
submatriks A. Hal ini benar-benar mengubah matriks A yang tersimpan.


\>A[1,1]=4


                4             2             3 
                4             5             6 
                7             8             9 

Kita juga dapat memberikan nilai pada satu baris A.


\>A[1]=[-1,-1,-1]


               -1            -1            -1 
                4             5             6 
                7             8             9 

Kita bahkan dapat memberikan nilai pada submatriks jika ukurannya sesuai.


\>A[1:2,1:2]=[5,6;7,8]


                5             6            -1 
                7             8             6 
                7             8             9 

Selain itu, beberapa jalan pintas diperbolehkan.


\>A[1:2,1:2]=0


                0             0            -1 
                0             0             6 
                7             8             9 

Peringatan: indeks di luar batas mengembalikan matriks kosong atau pesan galat,
tergantung pengaturan sistem. Defaultnya adalah pesan galat. Namun ingat bahwa
indeks negatif dapat dipakai untuk mengakses elemen matriks dengan menghitung dari
belakang.


\>A[4]


    Row index 4 out of bounds!
    Error in:
    A[4] ...
        ^

# Pengurutan dan Pengacakan

Fungsi sort() mengurutkan vektor baris.


\>sort([5,6,4,8,1,9])


    [1,  4,  5,  6,  8,  9]

Sering kali kita perlu mengetahui indeks vektor yang telah terurut pada vektor
aslinya. Ini dapat dipakai untuk mengurutkan ulang vektor lain dengan cara yang
sama.
Mari kita acak sebuah vektor.


\>v=shuffle(1:10)


    [4,  5,  10,  6,  8,  9,  1,  7,  2,  3]

Indeks tersebut memuat urutan yang tepat dari v.


\>{vs,ind}=sort(v); v[ind]


    [1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

Hal ini juga berlaku untuk vektor string.


\>s=["a","d","e","a","aa","e"]


    a
    d
    e
    a
    aa
    e

\>{ss,ind}=sort(s); ss


    a
    a
    aa
    d
    e
    e

Seperti terlihat, posisi entri ganda agak acak.


\>ind


    [4,  1,  5,  2,  6,  3]

Fungsi unique mengembalikan daftar terurut elemen-elemen unik dari sebuah vektor.


\>intrandom(1,10,10), unique(%)


    [4,  4,  9,  2,  6,  5,  10,  6,  5,  1]
    [1,  2,  4,  5,  6,  9,  10]

Hal ini juga berlaku untuk vektor string.


\>unique(s)


    a
    aa
    d
    e

# Aljabar Linear

EMT memiliki banyak fungsi untuk menyelesaikan sistem linear, sistem renggang
(sparse), atau masalah regresi.


Untuk sistem linear Ax=b, Anda dapat memakai algoritma Gauss, matriks invers, atau
linear fit. Operator A\b memakai versi algoritma Gauss.


\>A=[1,2;3,4]; b=[5;6]; A\\b


               -4 
              4.5 

Sebagai contoh lain, kita bangkitkan matriks 200x200 dan jumlah baris-barisnya.
Kemudian kita selesaikan Ax=b dengan matriks invers. Kita ukur galatnya sebagai
simpangan maksimum semua elemen dari 1, yang tentu saja merupakan solusi yang benar.


\>A=normal(200,200); b=sum(A); longest totalmax(abs(inv(A).b-1))


      8.790745908981989e-13 

Jika sistem tidak memiliki solusi, linear fit meminimalkan norma galat Ax-b.


\>A=[1,2,3;4,5,6;7,8,9]


                1             2             3 
                4             5             6 
                7             8             9 

Determinan matriks ini adalah 0.


\>det(A)


    0

# Matriks Simbolik

Maxima memiliki matriks simbolik. Tentu saja Maxima dapat dipakai untuk soal-soal
aljabar linear sederhana seperti ini. Kita dapat mendefinisikan matriks untuk Euler
dan Maxima dengan &amp;:=, lalu memakainya dalam ekspresi simbolik. Bentuk [...] yang
biasa untuk mendefinisikan matriks dapat dipakai di Euler untuk mendefinisikan
matriks simbolik.


\>A &= [a,1,1;1,a,1;1,1,a]; $A


$$\begin{pmatrix}a & 1 & 1 \\ 1 & a & 1 \\ 1 & 1 & a \\ \end{pmatrix}$$\>$&det(A), $&factor(%)


$$a\,\left(a^2-1\right)-2\,a+2$$$$\left(a-1\right)^2\,\left(a+2\right)$$\>$&invert(A) with a=0


$$\begin{pmatrix}-\frac{1}{2} & \frac{1}{2} & \frac{1}{2} \\ \frac{1
 }{2} & -\frac{1}{2} & \frac{1}{2} \\ \frac{1}{2} & \frac{1}{2} & -
 \frac{1}{2} \\ \end{pmatrix}$$\>A &= [1,a;b,2]; $A


$$\begin{pmatrix}1 & a \\ b & 2 \\ \end{pmatrix}$$Seperti semua variabel simbolik, matriks-matriks ini dapat dipakai dalam ekspresi
simbolik lainnya.


\>$&det(A-x\*ident(2)), $&solve(%,x)


$$\left(1-x\right)\,\left(2-x\right)-a\,b$$$$\left[ x=\frac{3-\sqrt{4\,a\,b+1}}{2} , x=\frac{\sqrt{4\,a\,b+1}+3
 }{2} \right] $$Nilai eigen juga dapat dihitung secara otomatis. Hasilnya berupa vektor yang berisi
dua vektor: nilai-nilai eigen dan multiplisitasnya.


\>$&eigenvalues([a,1;1,a])


$$\left[ \left[ a-1 , a+1 \right]  , \left[ 1 , 1 \right]  \right] $$Untuk mengambil vektor eigen tertentu diperlukan pengindeksan yang cermat.


\>$&eigenvectors([a,1;1,a]), &%[2][1][1]


$$\left[ \left[ \left[ a-1 , a+1 \right]  , \left[ 1 , 1 \right] 
  \right]  , \left[ \left[ \left[ 1 , -1 \right]  \right]  , \left[ 
 \left[ 1 , 1 \right]  \right]  \right]  \right] $$    
                                   [1, - 1]
    

Matriks simbolik dapat dievaluasi secara numerik di Euler seperti ekspresi simbolik
lainnya.


\>A(a=4,b=5)


                1             4 
                5             2 

Pada ekspresi simbolik, gunakan with.


\>$&A with [a=4,b=5]


$$\begin{pmatrix}1 & 4 \\ 5 & 2 \\ \end{pmatrix}$$Akses ke baris-baris matriks simbolik bekerja seperti pada matriks numerik.


\>$&A[1]


$$\left[ 1 , a \right] $$Ekspresi simbolik dapat memuat penugasan. Dan penugasan itu mengubah matriks A.


\>&A[1,1]:=t+1; $&A


$$\begin{pmatrix}t+1 & a \\ b & 2 \\ \end{pmatrix}$$Ada fungsi simbolik di Maxima untuk membuat vektor dan matriks. Untuk itu, lihat
dokumentasi Maxima atau tutorial tentang Maxima di EMT.


\>v &= makelist(1/(i+j),i,1,3); $v


$$\left[ \frac{1}{j+1} , \frac{1}{j+2} , \frac{1}{j+3} \right] $$\>B &:= [1,2;3,4]; $B, $&invert(B)


$$\begin{pmatrix}1 & 2 \\ 3 & 4 \\ \end{pmatrix}$$$$\begin{pmatrix}-2 & 1 \\ \frac{3}{2} & -\frac{1}{2} \\ 
 \end{pmatrix}$$Hasilnya dapat dievaluasi secara numerik di Euler. Untuk informasi lebih lanjut
tentang Maxima, lihat pengantar Maxima.


\>$&invert(B)()


               -2             1 
              1.5          -0.5 

Euler juga memiliki fungsi xinv() yang andal, yang berusaha lebih keras dan
memperoleh hasil yang lebih eksak.


Perhatikan bahwa dengan &amp;:= matriks B didefinisikan sebagai simbolik pada ekspresi
simbolik dan sebagai numerik pada ekspresi numerik. Jadi kita dapat memakainya di
sini.


\>longest B.xinv(B)


                          1                       0 
                          0                       1 

Misalnya nilai-nilai eigen A dapat dihitung secara numerik.


\>A=[1,2,3;4,5,6;7,8,9]; real(eigenvalues(A))


    [16.1168,  -1.11684,  0]

Atau secara simbolik. Lihat tutorial tentang Maxima untuk keterangan lebih lanjut.


\>$&eigenvalues(@A)


$$\left[ \left[ \frac{15-3\,\sqrt{33}}{2} , \frac{3\,\sqrt{33}+15}{2}
  , 0 \right]  , \left[ 1 , 1 , 1 \right]  \right] $$* Nilai Numerik dalam Ekspresi Simbolik


Ekspresi simbolik hanyalah string yang berisi ekspresi. Jika kita ingin
mendefinisikan nilai untuk ekspresi simbolik sekaligus ekspresi numerik, kita harus
memakai "&amp;:=".


\>A &:= [1,pi;4,5]


                1       3.14159 
                4             5 

Masih ada perbedaan antara bentuk numerik dan bentuk simbolik. Ketika matriks
dipindahkan ke bentuk simbolik, bilangan real didekati dengan pecahan.


\>$&A


$$\begin{pmatrix}1 & \frac{1146408}{364913} \\ 4 & 5 \\ \end{pmatrix}$$Untuk menghindarinya, ada fungsi "mxmset(variabel)".


\>mxmset(A); $&A


$$\begin{pmatrix}1 & 3.141592653589793 \\ 4 & 5 \\ \end{pmatrix}$$Maxima juga dapat menghitung dengan bilangan floating point, bahkan bilangan
floating besar (big float) dengan 32 digit. Namun evaluasinya jauh lebih lambat.


\>$&bfloat(sqrt(2)), $&float(sqrt(2))


$$1.4142135623730950488016887242097_B \times 10^{0}$$$$1.414213562373095$$Ketelitian bilangan floating besar dapat diubah.


\>&fpprec:=100; &bfloat(pi)


    
            3.14159265358979323846264338327950288419716939937510582097494\
    4592307816406286208998628034825342117068b0
    

Variabel numerik dapat dipakai dalam ekspresi simbolik mana pun dengan "@var".
Perhatikan bahwa ini hanya diperlukan jika variabel tersebut didefinisikan dengan
":=" atau "=" sebagai variabel numerik.


\>B:=[1,pi;3,4]; $&det(@B)


$$-5.424777960769379$$* Demo - Suku Bunga


Berikut ini, kita memakai Euler Math Toolbox (EMT) untuk menghitung suku bunga. Kita
lakukan secara numerik dan simbolik untuk menunjukkan bagaimana Euler dapat dipakai
menyelesaikan masalah kehidupan nyata.


Misalkan Anda memiliki modal awal 5000 (katakanlah dalam dolar).


\>K=5000


    5000

Sekarang kita asumsikan suku bunga 3% per tahun. Mari kita tambahkan satu kali bunga
dan hitung hasilnya.


\>K\*1.03


    5150

Euler juga memahami sintaks berikut.


\>K+K\*3%


    5150

Tetapi lebih mudah memakai faktor pengali.


\>q=1+3%, K\*q


    1.03
    5150

Untuk 10 tahun, kita cukup mengalikan faktornya dan memperoleh nilai akhir dengan
bunga majemuk.


\>K\*q^10


    6719.58189672

Untuk keperluan kita, format dapat diatur menjadi 2 digit di belakang koma desimal.


\>format(12,2); K\*q^10


        6719.58 

Mari kita cetak hasil yang dibulatkan 2 digit itu dalam sebuah kalimat lengkap.


\>"Starting from " + K + "$ you get " + round(K\*q^10,2) + "$."


    Starting from 5000$ you get 6719.58$.

Bagaimana jika kita ingin mengetahui hasil antara dari tahun ke-1 sampai tahun ke-9?
Untuk ini, bahasa matriks Euler sangat membantu. Anda tidak perlu menulis loop,
cukup masukkan


\>K\*q^(0:10)


    Real 1 x 11 matrix
    
        5000.00     5150.00     5304.50     5463.64     ...

Bagaimana keajaiban ini bekerja? Pertama, ekspresi 0:10 menghasilkan vektor bilangan
bulat.


\>short 0:10


    [0,  1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

Kemudian semua operator dan fungsi di Euler dapat dikenakan pada vektor elemen demi
elemen. Jadi


\>short q^(0:10)


    [1,  1.03,  1.0609,  1.0927,  1.1255,  1.1593,  1.1941,  1.2299,
    1.2668,  1.3048,  1.3439]

adalah vektor faktor q^0 sampai q^10. Vektor ini dikalikan dengan K, dan kita
memperoleh vektor nilai.


\>VK=K\*q^(0:10);


Tentu saja, cara realistis menghitung bunga ini adalah dengan membulatkan ke sen
terdekat setiap tahun. Mari kita tambahkan fungsi untuk itu.


\>function oneyear (K) := round(K\*q,2)


Mari kita bandingkan kedua hasil, dengan dan tanpa pembulatan.


\>longest oneyear(1234.57), longest 1234.57\*q


                    1271.61 
                  1271.6071 

Sekarang tidak ada rumus sederhana untuk tahun ke-n, dan kita harus melakukan loop
atas tahun-tahunnya. Euler menyediakan banyak solusi untuk ini.
Cara termudah adalah fungsi iterate, yang mengiterasi suatu fungsi sebanyak beberapa
kali.


\>VKr=iterate("oneyear",5000,10)


    Real 1 x 11 matrix
    
        5000.00     5150.00     5304.50     5463.64     ...

Kita dapat mencetaknya dengan cara yang ramah, memakai format dengan tempat desimal
tetap.


\>VKr'


        5000.00 
        5150.00 
        5304.50 
        5463.64 
        5627.55 
        5796.38 
        5970.27 
        6149.38 
        6333.86 
        6523.88 
        6719.60 

Untuk mengambil elemen tertentu dari vektor, kita memakai indeks dalam kurung siku.


\>VKr[2], VKr[1:3]


        5150.00 
        5000.00     5150.00     5304.50 

Mengejutkannya, kita juga dapat memakai vektor indeks. Ingat bahwa 1:3 menghasilkan
vektor [1,2,3].


Mari kita bandingkan elemen terakhir dari nilai yang dibulatkan dengan nilai penuh.


\>VKr[-1], VK[-1]


        6719.60 
        6719.58 

Selisihnya sangat kecil.


# Menyelesaikan Persamaan

Sekarang kita ambil fungsi yang lebih lanjut, yang menambahkan sejumlah uang setiap
tahun.


\>function onepay (K) := K\*q+R


Kita tidak perlu menentukan q atau R pada definisi fungsi. Nilai-nilai ini baru
harus didefinisikan ketika perintah dijalankan. Kita pilih R=200.


\>R=200; iterate("onepay",5000,10)


    Real 1 x 11 matrix
    
        5000.00     5350.00     5710.50     6081.82     ...

Bagaimana jika kita mengambil jumlah yang sama setiap tahun?


\>R=-200; iterate("onepay",5000,10)


    Real 1 x 11 matrix
    
        5000.00     4950.00     4898.50     4845.45     ...

Kita lihat bahwa uangnya berkurang. Jelas, jika kita hanya memperoleh bunga 150 pada
tahun pertama, tetapi mengambil 200, kita rugi setiap tahun.


Bagaimana menentukan berapa tahun uang itu bertahan? Kita harus menulis loop untuk
ini. Cara termudah adalah mengiterasi cukup lama.


\>VKR=iterate("onepay",5000,50)


    Real 1 x 51 matrix
    
        5000.00     4950.00     4898.50     4845.45     ...

Dengan bahasa matriks, kita dapat menentukan nilai negatif pertama dengan cara
berikut.


\>min(nonzeros(VKR<0))


          48.00 

Alasannya, nonzeros(VKR&lt;0) mengembalikan vektor indeks i di mana VKR[i]&lt;0, dan min
menghitung indeks terkecil.


Karena vektor selalu dimulai dari indeks 1, jawabannya adalah 47 tahun.


Fungsi iterate() memiliki satu trik lagi. Fungsi ini dapat menerima syarat berhenti
sebagai argumen. Kemudian fungsi akan mengembalikan nilai dan banyak iterasinya.


\>{x,n}=iterate("onepay",5000,till="x<0"); x, n,


         -19.83 
          47.00 

Mari kita coba menjawab pertanyaan yang lebih tak pasti. Misalkan kita tahu bahwa
nilainya 0 setelah 50 tahun. Berapa suku bunganya?


Ini adalah pertanyaan yang hanya dapat dijawab secara numerik. Di bawah, kita akan
menurunkan rumus yang diperlukan. Kemudian Anda akan melihat bahwa tidak ada rumus
mudah untuk suku bunga. Tetapi untuk saat ini, kita menargetkan solusi numerik.


Langkah pertama adalah mendefinisikan fungsi yang melakukan iterasi sebanyak n kali.
Kita tambahkan semua parameter pada fungsi ini.


\>function f(K,R,P,n) := iterate("x\*(1+P/100)+R",K,n;P,R)[-1]


Iterasinya sama seperti di atas


Tetapi kita tidak lagi memakai nilai global R pada ekspresi kita. Fungsi seperti
iterate() memiliki trik khusus di Euler. Anda dapat meneruskan nilai variabel dalam
ekspresi sebagai parameter titik koma. Dalam hal ini P dan R.


Selain itu, kita hanya tertarik pada nilai terakhir. Jadi kita ambil indeks [-1].


Mari kita coba uji.


\>f(5000,-200,3,47)


         -19.83 

Sekarang kita dapat menyelesaikan masalah kita.


\>solve("f(5000,-200,x,50)",3)


           3.15 

Rutin solve menyelesaikan ekspresi=0 untuk variabel x. Jawabannya adalah 3,15% per
tahun. Kita ambil nilai awal 3% untuk algoritmanya. Fungsi solve() selalu memerlukan
nilai awal.


Kita dapat memakai fungsi yang sama untuk menjawab pertanyaan berikut: berapa banyak
yang dapat kita tarik per tahun agar modal awal habis setelah 20 tahun dengan suku
bunga 3% per tahun.


\>solve("f(5000,x,3,20)",-200)


        -336.08 

Perhatikan bahwa kita tidak dapat menyelesaikan banyaknya tahun, karena fungsi kita
mengasumsikan n bilangan bulat.


## Solusi Simbolik Masalah Suku Bunga

Kita dapat memakai bagian simbolik Euler untuk mempelajari masalah ini. Pertama kita
definisikan fungsi onepay() secara simbolik.


\>function op(K) &= K\*q+R; $&op(K)


$$R+q\,K$$Sekarang kita dapat mengiterasinya.


\>$&op(op(op(op(K)))), $&expand(%)


$$q\,\left(q\,\left(q\,\left(R+q\,K\right)+R\right)+R\right)+R$$$$q^3\,R+q^2\,R+q\,R+R+q^4\,K$$Kita melihat suatu pola. Setelah n periode kita memperoleh


Rumus tersebut adalah rumus jumlah deret geometri, yang dikenal oleh Maxima.


\>&sum(q^k,k,0,n-1); $& % = ev(%,simpsum)


$$\sum_{k=0}^{n-1}{q^{k}}=\frac{q^{n}-1}{q-1}$$Ini agak rumit. Jumlah dievaluasi dengan flag "simpsum" untuk menyederhanakannya
menjadi hasil bagi.


Mari kita buat fungsi untuk ini.


\>function fs(K,R,P,n) &= (1+P/100)^n\*K + ((1+P/100)^n-1)/(P/100)\*R; $&fs(K,R,P,n)


$$\frac{100\,\left(\left(\frac{P}{100}+1\right)^{n}-1\right)\,R}{P}+K
 \,\left(\frac{P}{100}+1\right)^{n}$$Fungsi ini melakukan hal yang sama seperti fungsi f kita sebelumnya. Tetapi lebih
efisien.


\>longest f(5000,-200,3,47), longest fs(5000,-200,3,47)


         -19.82504734650985 
         -19.82504734652684 

Sekarang kita dapat memakainya untuk menanyakan waktu n. Kapan modal kita habis?
Tebakan awal kita adalah 30 tahun.


\>solve("fs(5000,-330,3,x)",30)


          20.51 

Jawaban ini menyatakan bahwa nilainya menjadi negatif setelah 21 tahun.


Kita juga dapat memakai sisi simbolik Euler untuk menghitung rumus pembayaran.


Misalkan kita memperoleh pinjaman sebesar K, dan membayar n kali sebesar R (mulai
setelah tahun pertama) dengan sisa utang Kn (pada saat pembayaran terakhir).
Rumusnya jelas


\>equ &= fs(K,R,P,n)=Kn; $&equ


$$\frac{100\,\left(\left(\frac{P}{100}+1\right)^{n}-1\right)\,R}{P}+K
 \,\left(\frac{P}{100}+1\right)^{n}={\it Kn}$$Biasanya rumus ini dinyatakan dalam


\>equ &= (equ with P=100\*i); $&equ


$$\frac{\left(\left(i+1\right)^{n}-1\right)\,R}{i}+\left(i+1\right)^{
 n}\,K={\it Kn}$$Kita dapat menyelesaikan angsuran R secara simbolik.


\>$&solve(equ,R)


$$\left[ R=\frac{i\,{\it Kn}-i\,\left(i+1\right)^{n}\,K}{\left(i+1
 \right)^{n}-1} \right] $$Seperti terlihat dari rumus, fungsi ini mengembalikan galat floating point untuk
i=0. Euler tetap menggambarnya.


Tentu saja, kita memiliki limit berikut.


\>$&limit(R(5000,0,x,10),x,0)


$$\lim_{x\rightarrow 0}{R\left(5000 , 0 , x , 10\right)}$$Jelas, tanpa bunga kita harus membayar kembali 10 angsuran sebesar 500.


Persamaan tersebut juga dapat diselesaikan untuk n. Tampilannya lebih bagus jika
kita menerapkan penyederhanaan.


\>fn &= solve(equ,n) | ratsimp; $&fn


$$\left[ n=\frac{\log \left(\frac{R+i\,{\it Kn}}{R+i\,K}\right)}{
 \log \left(i+1\right)} \right] $$# Materi dan Latihan Aljabar (Chapter R, 3.2, 3.4, 3.5)

Bagian ini berisi uraian materi, soal-soal pilihan dari file AlgebraExcercises.pdf
(soal yang disorot), perintah EMT untuk menyelesaikannya, serta grafik yang
berkaitan. Semua hasil simbolik ditampilkan dengan LaTeX melalui perintah $&amp;
(Maxima). Hasil yang tertulis pada baris 'Hasil' adalah hasil yang telah
diverifikasi secara terpisah; jalankan setiap perintah dengan Enter untuk melihat
keluaran EMT.


## Eksponen Bilangan Bulat, Notasi Ilmiah, dan Urutan Operasi (R.2)

Untuk bilangan real a ? 0 dan bilangan bulat positif n, a^n adalah hasil kali n buah
faktor a. Selain itu didefinisikan a^0 = 1 dan a^(-n) = 1/a^n. Eksponen bulat
memenuhi aturan-aturan berikut.


Notasi ilmiah menuliskan bilangan sebagai N × 10^m dengan 1 = N &lt; 10 dan m bilangan
bulat. Bunga majemuk dihitung dengan rumus berikut, dengan P modal awal, r suku
bunga tahunan, n banyak periode bunga per tahun, dan t lama waktu (tahun).


Urutan operasi: (1) operasi di dalam tanda kurung, (2) eksponen, (3) perkalian dan
pembagian dari kiri ke kanan, (4) penjumlahan dan pengurangan dari kiri ke kanan. Di
EMT, a^b^c dihitung sebagai a^(b^c), sehingga kurung perlu dipasang secara
eksplisit.


Soal 17:


\>$&(x+3)^4\*(x+3)^(-2)


$$\left(x+3\right)^2$$Hasil:


Penjelasan: Basis sama, eksponen dijumlahkan: 4 + (-2) = 2.


Soal 27:


\>$&(2\*x)^4\*(3\*x)^3


$$432\,x^7$$Hasil:


Penjelasan: 16x4 · 27x³ = 432x7.


Soal 29:


\>$&(-2\*n)^3\*(5\*n)^2


$$-200\,n^5$$Hasil:


Penjelasan: (-8n³)(25n²) = -200n5.


Soal 33:


\>$&b^(-7)/b^12


$$\frac{1}{b^{19}}$$Hasil:


Penjelasan: Eksponen dikurangkan: -7 - 12 = -19, lalu eksponen negatif dibalik.


Soal 37:


\>$&(32\*x^(-4)\*y^3)/(4\*x^(-5)\*y^8)


$$\frac{8\,x}{y^5}$$Hasil:


Penjelasan: 32/4 = 8; x^(-4-(-5)) = x; y^(3-8) = y^(-5).


Soal 47:


\>$&((2\*x^(-3)\*y^7)/z^(-1))^3


$$\frac{8\,y^{21}\,z^3}{x^9}$$Hasil:


Penjelasan: Semua faktor dipangkatkan 3, kemudian eksponen negatif dibalik.


Soal 49:


\>$&((24\*a^10\*b^(-8)\*c^7)/(12\*a^6\*b^(-3)\*c^5))^(-5)


$$\frac{b^{25}}{32\,a^{20}\,c^{10}}$$Hasil:


Penjelasan: Bagian dalam kurung menjadi 2a4c²/b5, lalu dipangkatkan -5.


Soal 50:


\>$&((125\*p^12\*q^(-14)\*r^22)/(25\*p^8\*q^6\*r^(-15)))^(-4)


$$\frac{q^{80}}{625\,p^{16}\,r^{148}}$$Hasil:


Penjelasan: Bagian dalam kurung menjadi 5p4q?²°r³7, lalu dipangkatkan -4.


Soal 51:


\>16500000/10^7


           1.65 

Hasil:


Penjelasan: Koma desimal digeser 7 tempat ke kiri; hasil bagi 16500000/10^7 = 1,65
adalah N-nya.


Soal 53:


\>0.000000437\*10^7


           4.37 

Hasil:


Penjelasan: Koma digeser 7 tempat ke kanan, sehingga eksponennya -7.


Soal 71:


\>(4.2e7)\*(3.2e-2)


     1344000.00 

Hasil:


Penjelasan: 4,2 × 3,2 = 13,44 dan 10^(7-2) = 105, sehingga 13,44 × 105 = 1,344 ×
106.


Soal 75:


\>(6.4e-7)/(8.0e6)


           0.00 

Hasil:


Penjelasan: 6,4/8,0 = 0,8 dan 10^(-7-6) = 10?¹³, sehingga 0,8 × 10?¹³ = 8 × 10?¹4.


Soal 93:


\>K=3225; r=0.031; n=2; t=4; format(12,2); K\*(1+r/n)^(n\*t)


        3647.28 

Hasil:


Penjelasan: Rumus bunga majemuk dengan bunga semesteran (n = 2).


Soal 95:


\>K=4100; r=0.023; n=4; t=6; format(12,2); K\*(1+r/n)^(n\*t)


        4704.84 

Hasil:


Penjelasan: Bunga triwulanan (n = 4) selama 6 tahun.


Soal 87:


\>5\*3+8\*3^2+4\*(16-2)


         143.00 

Hasil:


Penjelasan: 15 + 72 + 56 = 143.


Soal 89:


\>16/4\*4/2\*256


        2048.00 

Hasil:


Penjelasan: Pembagian dan perkalian dikerjakan dari kiri ke kanan: 4 ? 16 ? 8 ?
2048.


Grafik: Pertumbuhan modal dengan bunga majemuk (soal 93)


\>format(12,2); plot2d("3225\*(1+0.031/2)^(2\*x)",0,10,title="Soal 93: A(t)=3225(1+0.0155)^(2t)",xl="t (tahun)",yl="A (rupiah/dolar)")

\>plot2d(4,3225\*(1+0.031/2)^8,\>points,\>add,color=red)


Penjelasan grafik: Kurva berbentuk eksponensial naik. Titik merah menandai t = 4
tahun dengan A ˜ 3647,28. Semakin lama modal diinvestasikan, semakin curam kurvanya
karena bunga ikut berbunga.


## Penjumlahan, Pengurangan, dan Perkalian Polinomial (R.3)

Polinomial dalam x adalah penjumlahan suku-suku berbentuk a·x^k dengan k bilangan
bulat tak negatif. Derajat polinomial adalah eksponen tertinggi dari variabelnya.
Penjumlahan dan pengurangan polinomial dilakukan dengan menggabungkan suku-suku
sejenis; pada pengurangan, tanda setiap suku polinomial yang dikurangkan dibalik
terlebih dahulu.
Perkalian polinomial memakai sifat distributif, yaitu setiap suku pada faktor
pertama dikalikan dengan setiap suku pada faktor kedua (pada dua binomial dikenal
sebagai metode FOIL). Hasil kali istimewa yang sering dipakai:


Soal 11:


\>$&expand((x^4-3\*x^2+4\*x)-(3\*x^3+x^2-5\*x+3))


$$x^4-3\,x^3-4\,x^2+9\,x-3$$Hasil:


Penjelasan: Tanda suku pada kurung kedua dibalik, kemudian suku sejenis digabung.


Soal 12:


\>$&expand((2\*x^4-3\*x^2+7\*x)-(5\*x^3+2\*x^2-3\*x+5))


$$2\,x^4-5\,x^3-5\,x^2+10\,x-5$$Hasil:


Penjelasan: Dengan cara yang sama seperti nomor 11.


Soal 16:


\>$&(-5\*m^4\*n^2)\*(6\*m^2\*n^3)


$$-30\,m^6\,n^5$$Hasil:


Penjelasan: Koefisien dikalikan dan eksponen variabel sama dijumlahkan.


Soal 17:


\>$&expand((a-b)\*(2\*a^3-a\*b+3\*b^2))


$$-3\,b^3+4\,a\,b^2-2\,a^3\,b-a^2\,b+2\,a^4$$Hasil:


Penjelasan: Setiap suku (a - b) dikalikan ke tiga suku faktor kedua.


Soal 25:


\>$&expand((2\*x+3\*y)\*(2\*x+y))


$$3\,y^2+8\,x\,y+4\,x^2$$Hasil:


Penjelasan: FOIL: 4x² + 2xy + 6xy + 3y².


Soal 35:


\>$&expand((2\*x^2-3\*y)^2)


$$9\,y^2-12\,x^2\,y+4\,x^4$$Hasil:


Penjelasan: Kuadrat binomial: A² - 2AB + B².


Soal 41:


\>$&expand((3\*x-2\*y)\*(3\*x+2\*y))


$$9\,x^2-4\,y^2$$Hasil:


Penjelasan: Selisih kuadrat: (3x)² - (2y)².


Soal 45:


\>$&expand((x+1)\*(x-1)\*(x^2+1))


$$x^4-1$$Hasil:


Penjelasan: (x+1)(x-1) = x² - 1, lalu (x²-1)(x²+1) = x4 - 1.


Soal 46:


\>$&expand((y-2)\*(y+2)\*(y^2+4))


$$y^4-16$$Hasil:


Penjelasan: Selisih kuadrat dua kali berturut-turut.


Grafik: Identitas (x+1)(x-1)(x²+1) = x4 - 1 (soal 45)


\>plot2d("x^4-1",-2,2,-2,5,color=blue,title="Soal 45: dua ekspresi yang sama")

\>plot2d("(x+1)\*(x-1)\*(x^2+1)",-2,2,color=red,style="--",\>add)


Penjelasan grafik: Kurva biru (bentuk terjabar x4 - 1) dan kurva merah putus-putus
(bentuk perkalian) berimpit sempurna, sehingga kedua ekspresi sama untuk semua x.
Grafik memotong sumbu-x di x = -1 dan x = 1.


## Pemfaktoran (R.4)

Memfaktorkan polinomial berarti menuliskannya sebagai hasil kali polinomial-
polinomial berderajat lebih rendah. Strategi umum: (A) selalu keluarkan faktor
persekutuan terbesar lebih dahulu; (B) lihat banyaknya suku: dua suku (selisih
kuadrat, jumlah atau selisih kubik), tiga suku (kuadrat sempurna atau metode
FOIL/pengelompokan), empat suku atau lebih (pengelompokan); (C) faktorkan sampai
tuntas.


Untuk trinomial x² + bx + c, cari dua bilangan p dan q dengan p + q = b dan p·q = c,
sehingga x² + bx + c = (x + p)(x + q).


Soal 7:


\>$&factor(a\*(b-2)+c\*(b-2))


$$\left(b-2\right)\,\left(c+a\right)$$Hasil:


Penjelasan: Faktor persekutuan binomial (b - 2) dikeluarkan.


Soal 9:


\>$&factor(3\*x^3-x^2+18\*x-6)


$$\left(3\,x-1\right)\,\left(x^2+6\right)$$Hasil:


Penjelasan: Pengelompokan: x²(3x - 1) + 6(3x - 1).


Soal 13:


\>$&factor(24\*x^3-36\*x^2+72\*x-108)


$$12\,\left(2\,x-3\right)\,\left(x^2+3\right)$$Hasil:


Penjelasan: Keluarkan 12, kemudian kelompokkan 2x³ - 3x² + 6x - 9.


Soal 15:


\>$&factor(x^3-x^2-5\*x+5)


$$\left(x-1\right)\,\left(x^2-5\right)$$Hasil:


Penjelasan: x²(x - 1) - 5(x - 1). Faktor x² - 5 tidak dapat difaktorkan lagi atas
bilangan bulat.


Soal 17:


\>$&factor(a^3-3\*a^2-2\*a+6)


$$\left(a-3\right)\,\left(a^2-2\right)$$Hasil:


Penjelasan: a²(a - 3) - 2(a - 3).


Soal 19:


\>$&factor(w^2-7\*w+10)


$$\left(w-5\right)\,\left(w-2\right)$$Hasil:


Penjelasan: p + q = -7 dan pq = 10, sehingga p = -5 dan q = -2.


Soal 21:


\>$&factor(x^2+6\*x+5)


$$\left(x+1\right)\,\left(x+5\right)$$Hasil:


Penjelasan: p + q = 6 dan pq = 5.


Soal 22:


\>$&factor(x^2-8\*x+12)


$$\left(x-6\right)\,\left(x-2\right)$$Hasil:


Penjelasan: p + q = -8 dan pq = 12.


Grafik: Akar-akar dari f(x) = x³ - x² - 5x + 5 (soal 15)


\>plot2d("x^3-x^2-5\*x+5",-3,3,-8,10,title="f(x)=(x-1)(x^2-5)")

\>plot2d([1,sqrt(5),-sqrt(5)],[0,0,0],\>points,\>add,color=red)


Penjelasan grafik: Grafik memotong sumbu-x tepat di tiga titik, yaitu x = -v5 ˜
-2,236; x = 1; dan x = v5 ˜ 2,236. Titik potong ini adalah nol dari faktor-faktor (x
- 1) dan (x² - 5) hasil pemfaktoran.


## Dasar-dasar Penyelesaian Persamaan Linear (R.5)

Persamaan linear satu variabel dapat diselesaikan dengan sifat penjumlahan (menambah
atau mengurangi kedua ruas dengan bilangan yang sama) dan sifat perkalian
(mengalikan atau membagi kedua ruas dengan bilangan tak nol yang sama). Langkah
umum: buka kurung, gabungkan suku sejenis, pindahkan suku variabel ke satu ruas,
lalu bagi dengan koefisiennya.
Rumus yang memuat beberapa variabel dapat diselesaikan untuk salah satu variabel,
misalnya A = P + Prt diselesaikan untuk P dengan memfaktorkan: A = P(1 + rt),
sehingga P = A/(1 + rt).


Soal 5:


\>$&solve(5\*y-12=3,y)


$$\left[ y=3 \right] $$Hasil:


Penjelasan: Tambahkan 12, lalu bagi dengan 5.


Soal 13:


\>$&solve(8\*x+48=3\*x-12,x)


$$\left[ x=-12 \right] $$Hasil:


Penjelasan: 5x = -60.


Soal 17:


\>$&solve(3\*x-4=5+12\*x,x)


$$\left[ x=-1 \right] $$Hasil:


Penjelasan: -9x = 9.


Soal 25:


\>$&solve(2\*(x+7)=5\*x+14,x)


$$\left[ x=0 \right] $$Hasil:


Penjelasan: 2x + 14 = 5x + 14 sehingga 3x = 0.


Soal 27:


\>$&solve(24=5\*(2\*t+5),t)


$$\left[ t=-\frac{1}{10} \right] $$Hasil:


Penjelasan: 24 = 10t + 25 sehingga t = -1/10.


Soal 29:


\>$&solve(5\*y-(2\*y-10)=25,y)


$$\left[ y=5 \right] $$Hasil:


Penjelasan: 3y + 10 = 25 sehingga y = 5.


Soal Contoh 5:


\>$&solve(A=P+P\*r\*t,P)


$$\left[ \begin{pmatrix}\left(-r\,t-1\right)\,P+1 & \frac{80143857-
 \left(25510582\,r\,t+25510582\right)\,P}{25510582} \\ \left(-r\,t-1
 \right)\,P+4 & \left(-r\,t-1\right)\,P+5 \\ \end{pmatrix}=0 \right] $$Hasil:


Penjelasan: Sama dengan P = A/(1 + rt).


Grafik: Perpotongan dua garis pada soal 13: y = 8x + 48 dan y = 3x - 12


\>plot2d(["8\*x+48","3\*x-12"],-20,0,-60,40,title="Soal 13: perpotongan di x = -12")

\>plot2d(-12,-48,\>points,\>add,color=red)


Penjelasan grafik: Penyelesaian persamaan 8x + 48 = 3x - 12 adalah absis titik
potong kedua garis. Kedua garis berpotongan di (-12, -48), sesuai dengan x = -12
hasil perhitungan.


## Ekspresi Rasional (R.6)

Ekspresi rasional adalah hasil bagi dua polinomial. Domainnya adalah semua bilangan
real yang tidak membuat penyebut sama dengan nol. Untuk menyederhanakan, faktorkan
pembilang dan penyebut, lalu coret faktor persekutuan.


Untuk menjumlahkan atau mengurangkan pecahan berpenyebut berbeda, samakan
penyebutnya dengan kelipatan persekutuan terkecil (KPK) penyebut-penyebutnya.


Soal 3 (domain):


\>$&solve(x\*(x-1)=0,x)


$$\left[ x=0 , x=1 \right] $$Hasil:


Penjelasan: Penyebut nol di x = 0 dan x = 1, sehingga domainnya semua bilangan real
kecuali 0 dan 1.


Soal 9:


\>$&factor(x^2-4)/factor(x^2-4\*x+4)


$$\frac{x+2}{x-2}$$\>$&ratsimp((x^2-4)/(x^2-4\*x+4))


$$\frac{x+2}{x-2}$$Hasil:


Penjelasan: (x-2)(x+2)/(x-2)² = (x+2)/(x-2).


Soal 11:


\>$&factor(x^3-6\*x^2+9\*x)/factor(x^3-3\*x^2)


$$\frac{x-3}{x}$$\>$&ratsimp((x^3-6\*x^2+9\*x)/(x^3-3\*x^2))


$$\frac{x-3}{x}$$Hasil:


Penjelasan: x(x-3)² / (x²(x-3)) = (x-3)/x, dengan x ? 0 dan x ? 3.


Soal 13:


\>$&ratsimp((6\*y^2+12\*y-48)/(3\*y^2-9\*y+6))


$$\frac{2\,y+8}{y-1}$$Hasil:


Penjelasan: 6(y+4)(y-2) / (3(y-1)(y-2)).


Soal 19:


\>$&ratsimp((x^2+2\*x-35)/(3\*x^3-2\*x^2)\*(9\*x^3-4\*x)/(7\*x+49))


$$\frac{3\,x^2-13\,x-10}{7\,x}$$\>$&factor(%)


$$\frac{\left(x-5\right)\,\left(3\,x+2\right)}{7\,x}$$Hasil:


Penjelasan: Setelah semua pembilang dan penyebut difaktorkan, faktor (x+7), (3x-2),
dan x dicoret.


Soal 31:


\>$&ratsimp(7/(5\*x)+3/(5\*x))


$$\frac{2}{x}$$Hasil:


Penjelasan: Penyebut sama: 10/(5x) = 2/x.


Soal 37:


\>$&ratsimp(3/(x+2)+2/(x^2-4))


$$\frac{3\,x-4}{x^2-4}$$Hasil:


Penjelasan: KPK = (x+2)(x-2): 3(x-2) + 2 = 3x - 4.


Soal 39:


\>$&ratsimp(y/(y^2-y-20)-2/(y+4))


$$\frac{10-y}{y^2-y-20}$$\>$&factor(%)


$$\frac{10-y}{\left(y-5\right)\,\left(y+4\right)}$$Hasil:


Penjelasan: KPK = (y-5)(y+4): y - 2(y-5) = -y + 10.


Soal 43:


\>$&ratsimp(y/(y-1)+2/(1-y))


$$\frac{y-2}{y-1}$$Hasil:


Penjelasan: 1 - y = -(y - 1), sehingga 2/(1-y) = -2/(y-1).


Grafik: Soal 11: y = (x³ - 6x² + 9x)/(x³ - 3x²) = (x - 3)/x


\>plot2d("(x^3-6\*x^2+9\*x)/(x^3-3\*x^2)",-6,8,-6,6,title="Soal 11: asimtot tegak x=0, lubang di x=3")

\>plot2d(3,0,\>points,\>add,color=red)


Penjelasan grafik: Grafik memiliki asimtot tegak x = 0 (penyebut nol dan tidak
tercoret) dan asimtot datar y = 1. Di x = 3 terdapat 'lubang' (titik kosong) di (3,
0) karena faktor (x - 3) tercoret pada penyederhanaan, tetapi x = 3 tetap tidak
termasuk domain.


## Notasi Radikal dan Eksponen Rasional (R.7)

Akar ke-n dari a ditulis nva. Untuk n genap dan a = 0 akar tersebut tak negatif;
untuk n ganjil ada tepat satu akar real. Khususnya v(a²) = |a| untuk sebarang
bilangan real a, sedangkan ?(a³) = a.


Aturan eksponen bulat tetap berlaku untuk eksponen rasional (a &gt; 0).


Soal 1:


\>$&sqrt((-21)^2)


$$21$$Hasil:


Penjelasan: v(a²) = |a|, sehingga hasilnya 21, bukan -21.


Soal 3:


\>$&sqrt(9\*y^2)


$$3\,\left| y\right| $$Hasil:


Penjelasan: Tanda nilai mutlak diperlukan karena y dapat bernilai negatif.


Soal 5:


\>$&sqrt((a-2)^2)


$$\left| a-2\right| $$Hasil:


Penjelasan: v(A²) = |A| dengan A = a - 2.


Soal 7:


\>$&expand((-3\*x)^3)


$$-27\,x^3$$Hasil:


Penjelasan: Untuk akar pangkat ganjil tidak perlu nilai mutlak. Pemeriksaan: (-3x)³
= -27x³.


Soal 9:


\>$&expand((3\*x^2)^4)


$$81\,x^8$$Hasil:


Penjelasan: Pemeriksaan: (3x²)4 = 81x8 dan 3x² = 0, jadi tidak perlu nilai mutlak.


Soal 10:


\>$&expand((2\*abs(z)^3)^4)


$$16\,z^{12}$$Hasil:


Penjelasan: Pemeriksaan: (2|z|³)4 = 16z¹². Karena z³ dapat negatif, hasilnya 2|z³|.


Soal Contoh 7b:


\>$&8^(-5/3)


$$\frac{1}{32}$$\>8^(-5/3)


           0.03 

Hasil:


Penjelasan: 8^(1/3) = 2, sehingga 8^(-5/3) = 1/25 = 1/32.


Soal Contoh 7d:


\>solve("x^5+32",-1)


          -2.00 

\>(-2)^2


           4.00 

Hasil:


Penjelasan: Akar kelima real dari -32 adalah -2, kemudian dikuadratkan menjadi 4
(Maxima memberi akar kompleks utama, sehingga dihitung secara numerik).


Grafik: Fungsi akar: y = v(2x+5) dan y = x - 5 (soal 60, Bagian 3.4)


\>plot2d(["sqrt(2\*x+5)","x-5"],-2.5,12,-6,8,title="Soal 60: akar dan garis berpotongan di x=10")

\>plot2d([10,2],[5,-3],\>points,\>add,color=red)


Penjelasan grafik: Persamaan v(2x+5) = x - 5 dikuadratkan menjadi x² - 12x + 20 = 0
dengan akar x = 2 dan x = 10. Grafik menunjukkan kedua kurva hanya berpotongan di
(10, 5). Titik x = 2 adalah solusi asing karena v9 = 3 ? -3.


## Persamaan Kuadrat dan Model Fungsi Kuadrat (3.2)

Persamaan kuadrat berbentuk ax² + bx + c = 0 dengan a ? 0. Penyelesaiannya dapat
memakai pemfaktoran, akar kuadrat, atau rumus kuadrat (rumus abc):


Nilai D = b² - 4ac disebut diskriminan: D &gt; 0 berarti dua akar real berbeda, D = 0
satu akar real kembar, dan D &lt; 0 dua akar kompleks. Persamaan yang berbentuk kuadrat
dalam suatu ekspresi (misalnya u = 2t² + t) dapat diselesaikan dengan substitusi u
terlebih dahulu.


Soal 93:


\>$&solve((2\*t^2+t)^2-4\*(2\*t^2+t)+3=0,t)


$$\left[ t=\frac{1}{2} , t=-1 , t=1 , t=-\frac{3}{2} \right] $$Hasil:


Penjelasan: Misalkan u = 2t² + t, maka u² - 4u + 3 = 0 sehingga u = 1 atau u = 3;
selanjutnya selesaikan 2t² + t = 1 dan 2t² + t = 3.


Soal 94:


\>$&solve(12=(m^2-5\*m)^2+(m^2-5\*m),m)


$$\left[ m=1 , m=4 , m=\frac{5-\sqrt{37}}{2} , m=\frac{\sqrt{37}+5}{2
 } \right] $$Hasil:


Penjelasan: Misalkan u = m² - 5m, maka u² + u - 12 = 0 sehingga u = 3 atau u = -4; u
= -4 memberi m = 1 atau m = 4, dan u = 3 memberi m = (5 ± v37)/2.


Soal 95:


\>$&solve(0.012\*x^2-0.583\*x+35.727=40,x)


$$\left[ x=\frac{583-\sqrt{544993}}{24} , x=\frac{\sqrt{544993}+583}{
 24} \right] $$\>solve("0.012\*x^2-0.583\*x+35.727",55,y=40)


          55.05 

Hasil:


Penjelasan: Akar positifnya x ˜ 55,05 tahun setelah 1940, yaitu sekitar tahun 1995.
Akar negatif (x ˜ -6,47) tidak berarti.


Soal 96:


\>$&solve(0.012\*x^2-0.583\*x+35.727=55,x)


$$\left[ x=\frac{583-\sqrt{1264993}}{24} , x=\frac{\sqrt{1264993}+583
 }{24} \right] $$\>solve("0.012\*x^2-0.583\*x+35.727",70,y=55)


          71.15 

Hasil:


Penjelasan: Akar positifnya x ˜ 71,15 tahun setelah 1940, yaitu sekitar tahun 2011.


Grafik: Model h(x) = 0,012x² - 0,583x + 35,727 (soal 95 dan 96)


\>plot2d("0.012\*x^2-0.583\*x+35.727",0,80,30,70,title="Rumah tangga multigenerasi (juta)",xl="x (tahun sejak 1940)")

\>plot2d(["40","55"],0,80,color=red,\>add)

\>plot2d([55.05,71.15],[40,55],\>points,\>add,color=red)


Penjelasan grafik: Parabola membuka ke atas dengan titik terendah sekitar x ˜ 24,3
(kira-kira tahun 1964). Garis y = 40 memotong kurva di x ˜ 55,05, dan garis y = 55
memotong kurva di x ˜ 71,15, sesuai dengan hasil penyelesaian persamaan kuadrat.


## Persamaan Radikal dan Rumus (3.4)

Untuk menyelesaikan persamaan radikal: (1) isolasi satu radikal di salah satu ruas,
(2) pangkatkan kedua ruas sesuai indeks radikal, (3) ulangi jika masih ada radikal,
(4) selesaikan persamaan yang diperoleh, dan (5) WAJIB memeriksa semua solusi pada
persamaan awal, karena pemangkatan dapat menimbulkan solusi asing (extraneous).
Rumus yang memuat pecahan dapat diselesaikan untuk suatu variabel dengan mengalikan
kedua ruas dengan KPK penyebut lalu mengisolasi variabel tersebut.


Soal 60:


\>$&solve(sqrt(2\*x+5)=x-5,x)


$$\left[ x=\sqrt{2\,x+5}+5 \right] $$\>x=10; sqrt(2\*x+5), x-5


           5.00 
           5.00 

Hasil:


Penjelasan: Kuadratkan: 2x + 5 = x² - 10x + 25 sehingga x = 2 atau x = 10; x = 2
gagal pada pemeriksaan sehingga hanya x = 10.


Soal 61:


\>$&solve(sqrt(5\*x+1)=x-1,x)


$$\left[ x=\sqrt{5\,x+1}+1 \right] $$\>x=7; sqrt(5\*x+1), x-1


           6.00 
           6.00 

Hasil:


Penjelasan: Kuadratkan: x² - 7x = 0 sehingga x = 0 atau x = 7; x = 0 asing.


Soal 62:


\>$&solve(sqrt(7\*x+4)=x+2,x)


$$\left[ x=\sqrt{7\,x+4}-2 \right] $$Hasil:


Penjelasan: Kuadratkan: x² - 3x = 0; kedua nilai memenuhi persamaan awal (2 = 2 dan
5 = 5).


Soal 63:


\>$&solve(sqrt(x-3)+sqrt(x+2)=5,x)


$$\left[ \sqrt{x+2}=5-\sqrt{x-3} \right] $$\>x=7; sqrt(x-3)+sqrt(x+2)


           5.00 

Hasil:


Penjelasan: Pemeriksaan: v4 + v9 = 2 + 3 = 5.


Soal 72:


\>$&solve(sqrt(y+7)+sqrt(y+16)=9,y)


$$\left[ \sqrt{y+16}=9-\sqrt{y+7} \right] $$\>y=9; sqrt(y+7)+sqrt(y+16)


           9.00 

Hasil:


Penjelasan: Pemeriksaan: v16 + v25 = 4 + 5 = 9.


Soal 73:


\>$&solve(sqrt(x+5)+sqrt(x+2)=3,x)


$$\left[ \sqrt{x+5}=3-\sqrt{x+2} \right] $$\>x=-1; sqrt(x+5)+sqrt(x+2)


           3.00 

Hasil:


Penjelasan: Pemeriksaan: v4 + v1 = 2 + 1 = 3.


Soal 79:


\>$&solve(P1\*V1/T1=P2\*V2/T2,T1)


$$\left[ {\it T_1}=\frac{{\it P_1}\,{\it T_2}\,{\it V_1}}{{\it P_2}\,
 {\it V_2}} \right] $$Hasil:


Penjelasan: Silang-kalikan lalu bagi dengan P2V2.


Soal 83:


\>$&solve(1/R=1/R1+1/R2,R2)


$$\left[ {\it R_2}=\frac{R\,{\it R_1}}{{\it R_1}-R} \right] $$Hasil:


Penjelasan: Samakan penyebut kemudian isolasi R2.


Grafik: Soal 62: y = v(7x+4) dan y = x + 2


\>plot2d(["sqrt(7\*x+4)","x+2"],-0.5,5,0,7,title="Soal 62: dua titik potong")

\>plot2d([0,3],[2,5],\>points,\>add,color=red)


Penjelasan grafik: Garis y = x + 2 memotong kurva akar di dua titik, yaitu (0, 2)
dan (3, 5). Kedua titik potong ini sesuai dengan solusi x = 0 dan x = 3, yang
keduanya lolos pemeriksaan.


## Persamaan dan Pertidaksamaan Nilai Mutlak (3.5)

Nilai mutlak |x| adalah jarak x dari 0 pada garis bilangan. Untuk p &gt; 0 berlaku
sifat-sifat berikut.


Pada persamaan nilai mutlak, isolasi dahulu bentuk |X| di salah satu ruas sebelum
memakai sifat di atas. Pertidaksamaan diselesaikan dengan perintah fourier_elim()
pada Maxima, setelah dipanggil dengan load(fourier_elim).


Soal 23:


\>$&solve(x+3=10,x), $&solve(x+3=-10,x)


$$\left[ x=7 \right] $$$$\left[ x=-13 \right] $$Hasil:


Penjelasan: |x + 3| = 10 sehingga x + 3 = 10 atau x + 3 = -10.


Soal 25:


\>$&solve(3\*x+1=3,x), $&solve(3\*x+1=-3,x)


$$\left[ x=\frac{2}{3} \right] $$$$\left[ x=-\frac{4}{3} \right] $$Hasil:


Penjelasan: |3x + 1| = 3.


Soal 27:


\>$&solve(4\*x-3=6,x), $&solve(4\*x-3=-6,x)


$$\left[ x=\frac{9}{4} \right] $$$$\left[ x=-\frac{3}{4} \right] $$Hasil:


Penjelasan: |4x - 3| = 6.


Soal 29:


\>$&solve(x+6=7,x), $&solve(x+6=-7,x)


$$\left[ x=1 \right] $$$$\left[ x=-13 \right] $$Hasil:


Penjelasan: |x + 6| = 7.


Soal 31:


\>$&solve(2\*x-1=1,x), $&solve(2\*x-1=-1,x)


$$\left[ x=1 \right] $$$$\left[ x=0 \right] $$Hasil:


Penjelasan: |2x - 1| = 1.


Soal 33:


\>&load(fourier\_elim)


    
            C:/Program Files/Euler x64/maxima/share/maxima/5.35.1/share/f\
    ourier_elim/fourier_elim.lisp
    

\>$&fourier\_elim([abs(x)<7],[x])


$$\left[ -7<x , x<7 \right] $$Hasil:


Penjelasan: Interval: -7 &lt; x &lt; 7.


Soal 39:


\>$&fourier\_elim([abs(x)\>3],[x])


$$\left[ x<-3 \right] \lor \left[ 3<x \right] $$Hasil:


Penjelasan: x &lt; -3 atau x &gt; 3.


Soal 41:


\>$&fourier\_elim([abs(3\*x)<1],[x])


$$\left[ x=0 \right] \lor \left[ 0<x , x<\frac{1}{3} \right] \lor 
 \left[ -\frac{1}{3}<x , x<0 \right] $$Hasil:


Penjelasan: -1 &lt; 3x &lt; 1 sehingga -1/3 &lt; x &lt; 1/3.


Grafik: Soal 23: y = |x + 3| - 2 dan y = 8


\>plot2d("abs(x+3)-2",-16,10,-4,14,title="Soal 23: |x+3|-2=8")

\>plot2d("8",-16,10,color=red,\>add)

\>plot2d([7,-13],[8,8],\>points,\>add,color=red)


Penjelasan grafik: Kurva berbentuk huruf V dengan titik terendah (-3, -2). Garis
mendatar y = 8 memotong kurva di x = -13 dan x = 7. Kedua absis ini adalah solusi
persamaan |x + 3| - 2 = 8.

{end raw}
