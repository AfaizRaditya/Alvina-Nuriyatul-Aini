# TugasAplikom8Alvina25030630110
Nama : Alvina Nuriyatul Aini


NIM : 25030630110


Kelas : Matematika F


# EMT untuk Statistika

Dalam notebook ini, kita mendemonstrasikan plot, uji, dan distribusi
statistika yang utama di Euler.


Mari kita mulai dengan beberapa statistika deskriptif. Ini bukan
pengantar statistika, sehingga Anda mungkin memerlukan sedikit latar
belakang untuk memahami detailnya.


Misalkan kita memiliki hasil pengukuran berikut. Kita ingin menghitung
nilai rata-rata (rerata) dan simpangan baku hasil pengukuran.


\>M=[1000,1004,998,997,1002,1001,998,1004,998,997]; ...  
\>   median(M), mean(M), dev(M),


    999
    999.9
    2.72641400622

Kita dapat membuat plot kotak-garis (box-and-whiskers plot) untuk data tersebut. Pada contoh
ini tidak ada pencilan (outlier).


\>aspect(1.75); boxplot(M):


![images/TugasAplikom8Alvina25030630110-001.png](images/TugasAplikom8Alvina25030630110-001.png)

Kita menghitung peluang bahwa suatu nilai lebih besar dari 1005, dengan mengasumsikan nilai-
nilai hasil pengukuran berasal dari distribusi normal.


Semua fungsi distribusi di Euler berakhiran ...dis dan menghitung fungsi distribusi
kumulatif (CDF).


Kita mencetak hasilnya dalam % dengan ketelitian 2 angka desimal menggunakan fungsi print.


\>print((1-normaldis(1005,mean(M),dev(M)))\*100,2,unit=" %")


          3.07 %

Untuk contoh berikutnya, misalkan terdapat jumlah laki-laki pada rentang tinggi badan
tertentu.


\>r=155.5:4:187.5; v=[22,71,136,169,139,71,32,8];


Berikut adalah plot distribusinya.


\>plot2d(r,v,a=150,b=200,c=0,d=190,bar=1,style="\\/"):


![images/TugasAplikom8Alvina25030630110-002.png](images/TugasAplikom8Alvina25030630110-002.png)

Kita dapat memasukkan data mentah seperti itu ke dalam sebuah tabel.


Tabel adalah salah satu cara untuk menyimpan data statistika. Tabel kita memuat tiga kolom:
batas bawah kelas, batas atas kelas, dan banyaknya laki-laki pada kelas tersebut
(frekuensi).


Tabel dapat dicetak dengan judul kolom. Kita menggunakan vektor string untuk menentukan
judul kolom.


\>T:=r[1:8]' | r[2:9]' | v'; writetable(T,labc=["BB","BA","Frek"])


            BB        BA      Frek
         155.5     159.5        22
         159.5     163.5        71
         163.5     167.5       136
         167.5     171.5       169
         171.5     175.5       139
         175.5     179.5        71
         179.5     183.5        32
         183.5     187.5         8

Jika kita memerlukan rerata dan statistik lain dari tinggi badan, kita perlu menghitung
titik tengah setiap kelas. Kita dapat memakai dua kolom pertama tabel untuk ini.


Simbol "|" digunakan untuk memisahkan kolom, fungsi "writetable" digunakan untuk menuliskan
tabel, dan opsi "labc" digunakan untuk menentukan judul kolom.


\>(T[,1]+T[,2])/2 // the midpoint of each interval


            157.5 
            161.5 
            165.5 
            169.5 
            173.5 
            177.5 
            181.5 
            185.5 

Namun lebih mudah jika kita melipat (fold) vektor batas kelas dengan vektor [1/2,1/2].


\>M=fold(r,[0.5,0.5])


    [157.5,  161.5,  165.5,  169.5,  173.5,  177.5,  181.5,  185.5]

Sekarang kita dapat menghitung rerata dan simpangan baku sampel dengan frekuensi yang
diberikan.


\>{m,d}=meandev(M,v); m, d,


    169.901234568
    5.98912964449

Mari kita tambahkan distribusi normal dari data tersebut ke plot batang di atas. Rumus
distribusi normal dengan rerata m dan simpangan baku d adalah:


Karena nilainya berada di antara 0 dan 1, agar dapat digambar pada plot batang, nilainya
harus dikalikan dengan 4 kali jumlah seluruh data (4 adalah lebar kelas).


\>plot2d("qnormal(x,m,d)\*sum(v)\*4", ...  
\>     xmin=min(r),xmax=max(r),thickness=3,add=1):


![images/TugasAplikom8Alvina25030630110-003.png](images/TugasAplikom8Alvina25030630110-003.png)

# Tabel

Pada direktori notebook ini terdapat sebuah file berisi tabel. Data tersebut merupakan hasil
sebuah survei. Berikut adalah empat baris pertama file tersebut. Data berasal dari buku
daring berbahasa Jerman "Einführung in die Statistik mit R" karya A. Handl.


\>printfile("table.dat",4);


    Could not open the file
    table.dat
    for reading!
    Try "trace errors" to inspect local variables after errors.
    printfile:
        open(filename,"r");

Tabel tersebut memuat 7 kolom berisi angka atau token (string). Kita ingin membaca tabel
dari file. Pertama, kita menggunakan terjemahan token buatan kita sendiri.


Untuk itu, kita mendefinisikan himpunan token. Fungsi strtokens() menghasilkan vektor string
token dari sebuah string.


\>mf:=["m","f"]; yn:=["y","n"]; ev:=strtokens("g vg m b vb");


Sekarang kita membaca tabel dengan terjemahan tersebut.


Argumen tok2, tok4, dan seterusnya adalah terjemahan token untuk kolom-kolom tabel. Argumen
ini tidak ada dalam daftar parameter readtable(), sehingga Anda perlu memberikannya dengan
":=".


\>{MT,hd}=readtable("table.dat",tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);


    Could not open the file
    table.dat
    for reading!
    Try "trace errors" to inspect local variables after errors.
    readtable:
        if filename!=none then open(filename,"r"); endif;

\>load over statistics;


Untuk mencetak, kita perlu menentukan himpunan token yang sama. Kita hanya mencetak empat
baris pertama.


\>writetable(MT[1:10],labc=hd,wc=5,tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);


    MT is not a variable!
    Error in:
    writetable(MT[1:10],labc=hd,wc=5,tok2:=mf,tok4:=yn,tok5:=ev,to ...
                       ^

Titik "." menyatakan nilai yang tidak tersedia.


Jika kita tidak ingin menentukan token terjemahan terlebih dahulu, kita cukup menentukan
kolom mana yang berisi token (bukan angka).


\>ctok=[2,4,5,7]; {MT,hd,tok}=readtable("table.dat",ctok=ctok);


    Could not open the file
    table.dat
    for reading!
    Try "trace errors" to inspect local variables after errors.
    readtable:
        if filename!=none then open(filename,"r"); endif;

Fungsi readtable() sekarang mengembalikan himpunan token.


\>tok


    Variable tok not found!
    Error in:
    tok ...
       ^

Tabel berisi isi file dengan token yang sudah diterjemahkan menjadi angka.


String khusus NA="." ditafsirkan sebagai "Not Available" (tidak tersedia) dan diberi nilai
NAN (bukan angka) dalam tabel. Terjemahan ini dapat diubah dengan parameter NA dan NAval.


\>MT[1]


    MT is not a variable!
    Error in:
    MT[1] ...
         ^

Berikut isi tabel dengan angka yang belum diterjemahkan.


\>writetable(MT,wc=5)


    Variable or function MT not found.
    Error in:
    writetable(MT,wc=5) ...
                 ^

Untuk kemudahan, Anda dapat memasukkan keluaran readtable() ke dalam sebuah list.


\>Table={{readtable("table.dat",ctok=ctok)}};


    Could not open the file
    table.dat
    for reading!
    Try "trace errors" to inspect local variables after errors.
    readtable:
        if filename!=none then open(filename,"r"); endif;

Dengan kolom token dan token yang sama hasil pembacaan file, kita dapat mencetak tabel. Kita
dapat menentukan ctok, tok, dan seterusnya, atau memakai list Table.


\>writetable(Table,ctok=ctok,wc=5);


    Variable or function Table not found.
    Error in:
    writetable(Table,ctok=ctok,wc=5); ...
                    ^

Fungsi tablecol() mengembalikan nilai-nilai kolom tabel, dengan melewati baris-baris yang
berisi NAN ("." dalam file), beserta indeks baris yang memuat nilai-nilai tersebut.


\>{c,i}=tablecol(MT,[5,6]);


    Variable or function MT not found.
    Error in:
    {c,i}=tablecol(MT,[5,6]); ...
                     ^

Kita dapat memakai ini untuk mengambil kolom-kolom dari tabel untuk membuat tabel baru.


\>j=[1,5,6]; writetable(MT[i,j],labc=hd[j],ctok=[2],tok=tok)


    Variable or function i not found.
    Error in:
    j=[1,5,6]; writetable(MT[i,j],labc=hd[j],ctok=[2],tok=tok) ...
                              ^

Dalam hal ini, tentu saja kita perlu mengambil tabel itu sendiri dari list Table.


\>MT=Table[1];


    Table is not a variable!
    Error in:
    MT=Table[1]; ...
               ^

Tentu saja kita juga dapat memakainya untuk menentukan rerata suatu kolom atau nilai
statistik lainnya.


\>mean(tablecol(MT,6))


    Variable or function MT not found.
    Error in:
    mean(tablecol(MT,6)) ...
                    ^

Fungsi getstatistics() mengembalikan elemen-elemen dalam suatu vektor beserta banyaknya.
Kita menerapkannya pada nilai "m" dan "f" di kolom kedua tabel.


\>{xu,count}=getstatistics(tablecol(MT,2)); xu, count,


    Variable or function MT not found.
    Error in:
    {xu,count}=getstatistics(tablecol(MT,2)); xu, count, ...
                                        ^

Kita dapat mencetak hasilnya dalam tabel baru.


\>writetable(count',labr=tok[xu])


    Variable count not found!
    Error in:
    writetable(count',labr=tok[xu]) ...
                     ^

Fungsi selecttable() mengembalikan tabel baru dengan baris-baris yang nilai pada satu
kolomnya dipilih dari suatu vektor. Pertama kita mencari indeks dua nilai dalam tabel token.


\>v:=indexof(tok,["g","vg"])


    Variable or function tok not found.
    Error in:
    v:=indexof(tok,["g","vg"]) ...
                  ^

Sekarang kita dapat memilih baris-baris tabel yang memiliki salah satu nilai v pada kolom
ke-5.


\>MT1:=MT[selectrows(MT,5,v)]; i:=sortedrows(MT1,5);


    Variable or function MT not found.
    Error in:
    MT1:=MT[selectrows(MT,5,v)]; i:=sortedrows(MT1,5); ...
                         ^

Sekarang kita dapat mencetak tabel dengan nilai-nilai terpilih yang diurutkan berdasarkan
kolom ke-5.


\>writetable(MT1[i],labc=hd,ctok=ctok,tok=tok,wc=7);


    Variable or function i not found.
    Error in:
    writetable(MT1[i],labc=hd,ctok=ctok,tok=tok,wc=7); ...
                    ^

Untuk statistik berikutnya, kita ingin menghubungkan dua kolom tabel. Karena itu kita ambil
kolom 2 dan 4, lalu mengurutkan tabel.


\>i=sortedrows(MT,[2,4]);  ...  
\>     writetable(tablecol(MT[i],[2,4])',ctok=[1,2],tok=tok)


    Variable or function MT not found.
    Error in:
    i=sortedrows(MT,[2,4]);    writetable(tablecol(MT[i],[2,4])',c ...
                   ^

Dengan getstatistics(), kita juga dapat menghubungkan banyaknya data pada dua kolom tabel
(tabel kontingensi).


\>MT24=tablecol(MT,[2,4]); ...  
\>   {xu1,xu2,count}=getstatistics(MT24[1],MT24[2]); ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2])


    Variable or function MT not found.
    Error in:
    MT24=tablecol(MT,[2,4]); {xu1,xu2,count}=getstatistics(MT24[1] ...
                    ^

Tabel dapat dituliskan ke dalam file.


\>filename="test.dat"; ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2],file=filename);


    Variable or function count not found.
    Error in:
    filename="test.dat"; writetable(count,labr=tok[xu1],labc=tok[x ...
                                         ^

Kemudian kita dapat membaca kembali tabel dari file tersebut.


\>{MT2,hd,tok2,hdr}=readtable(filename,\>clabs,\>rlabs); ...  
\>   writetable(MT2,labr=hdr,labc=hd)


    Could not open the file
    test.dat
    for reading!
    Try "trace errors" to inspect local variables after errors.
    readtable:
        if filename!=none then open(filename,"r"); endif;

Lalu menghapus file tersebut.


\>fileremove(filename);


# Distribusi

Dengan plot2d, terdapat cara yang sangat mudah untuk menggambar distribusi data hasil
percobaan.


\>p=normal(1,1000); //1000 random normal-distributed sample p

\>plot2d(p,distribution=20,style="\\/"); // plot the random sample p

\>plot2d("qnormal(x,0,1)",add=1): // add the standard normal distribution plot


![images/TugasAplikom8Alvina25030630110-004.png](images/TugasAplikom8Alvina25030630110-004.png)

Perhatikan perbedaan antara plot batang (sampel) dan kurva normal (distribusi sebenarnya).
Masukkan kembali ketiga perintah tersebut untuk melihat hasil pengambilan sampel yang lain.


Berikut perbandingan 10 simulasi masing-masing 1000 nilai berdistribusi normal menggunakan
plot kotak (box plot). Plot ini menunjukkan median, kuartil 25% dan 75%, nilai minimum dan
maksimum, serta pencilan.


\>p=normal(10,1000); boxplot(p):


![images/TugasAplikom8Alvina25030630110-005.png](images/TugasAplikom8Alvina25030630110-005.png)

Untuk membangkitkan bilangan bulat acak, Euler memiliki intrandom. Mari kita simulasikan
pelemparan dadu dan menggambar distribusinya.


Kita memakai fungsi getmultiplicities(v,x) yang menghitung seberapa sering elemen-elemen v
muncul dalam x. Kemudian kita menggambar hasilnya dengan columnsplot().


\>k=intrandom(1,6000,6);  ...  
\>   columnsplot(getmultiplicities(1:6,k));  ...  
\>   ygrid(1000,color=red):


![images/TugasAplikom8Alvina25030630110-006.png](images/TugasAplikom8Alvina25030630110-006.png)

Sementara intrandom(n,m,k) menghasilkan bilangan bulat berdistribusi seragam dari 1 sampai
k, kita dapat memakai distribusi bilangan bulat lain dengan randpint().


Pada contoh berikut, peluang untuk 1, 2, 3 berturut-turut adalah 0,4; 0,1; 0,5.


\>randpint(1,1000,[0.4,0.1,0.5]); getmultiplicities(1:3,%)


    [378,  102,  520]

Euler dapat membangkitkan nilai acak dari lebih banyak distribusi. Lihat referensinya.


Misalnya, kita coba distribusi eksponensial. Peubah acak kontinu X dikatakan berdistribusi
eksponensial jika fungsi kepadatan peluangnya (PDF) berbentuk


dengan parameter


\>plot2d(randexponential(1,1000,2),\>distribution):


![images/TugasAplikom8Alvina25030630110-007.png](images/TugasAplikom8Alvina25030630110-007.png)

Untuk banyak distribusi, Euler dapat menghitung fungsi distribusi dan inversnya.


\>plot2d("normaldis",-4,4): 


![images/TugasAplikom8Alvina25030630110-008.png](images/TugasAplikom8Alvina25030630110-008.png)

Berikut salah satu cara menggambar kuantil.


\>plot2d("qnormal(x,1,1.5)",-4,6);  ...  
\>   plot2d("qnormal(x,1,1.5)",a=2,b=5,\>add,\>filled):


![images/TugasAplikom8Alvina25030630110-009.png](images/TugasAplikom8Alvina25030630110-009.png)

Peluang berada pada daerah berwarna hijau adalah sebagai berikut.


\>normaldis(5,1,1.5)-normaldis(2,1,1.5)


    0.248662156979

Ini dapat dihitung secara numerik dengan integral berikut.


\>gauss("qnormal(x,1,1.5)",2,5)


    0.248662156979

Mari kita bandingkan distribusi binomial dengan distribusi normal yang rerata dan simpangan
bakunya sama. Fungsi invbindis() menyelesaikan interpolasi linear di antara nilai-nilai
bilangan bulat.


\>invbindis(0.95,1000,0.5), invnormaldis(0.95,500,0.5\*sqrt(1000))


    525.516721219
    526.007419394

Fungsi qchidis() adalah fungsi kepadatan distribusi khi-kuadrat. Seperti biasa, Euler
memetakan vektor ke fungsi ini. Dengan demikian kita mudah mendapatkan plot semua distribusi
khi-kuadrat dengan derajat bebas 5 sampai 50 dengan cara berikut.


\>plot2d("qchidis(x,(5:5:50)')",0,50):


![images/TugasAplikom8Alvina25030630110-010.png](images/TugasAplikom8Alvina25030630110-010.png)

Euler memiliki fungsi yang akurat untuk mengevaluasi distribusi. Mari kita periksa chidis()
dengan sebuah integral.


Penamaannya berusaha konsisten. Misalnya,


* 
distribusi khi-kuadrat adalah chidis(),

* 
fungsi inversnya adalah invchidis(),

* 
fungsi kepadatannya adalah qchidis().


Komplemen distribusi (ekor atas) adalah chicdis().


\>chidis(1.5,2), integrate("qchidis(x,2)",0,1.5)


    0.527633447259
    0.527633447259

# Distribusi Diskret

Untuk mendefinisikan distribusi diskret Anda sendiri, Anda dapat memakai cara berikut.


Pertama kita menetapkan fungsi distribusinya.


\>wd = 0|((1:6)+[-0.01,0.01,0,0,0,0])/6


    [0,  0.165,  0.335,  0.5,  0.666667,  0.833333,  1]

Artinya, dengan peluang wd[i+1]-wd[i] kita menghasilkan nilai acak i.


Ini hampir merupakan distribusi seragam. Mari kita definisikan pembangkit bilangan acak
untuk ini. Fungsi find(v,x) mencari nilai x dalam vektor v dan juga bekerja untuk vektor x.


\>function wrongdice (n,m) := find(wd,random(n,m))


Kesalahan ini begitu kecil sehingga baru terlihat dengan iterasi yang sangat banyak.


\>columnsplot(getmultiplicities(1:6,wrongdice(1,1000000))):


![images/TugasAplikom8Alvina25030630110-011.png](images/TugasAplikom8Alvina25030630110-011.png)

Berikut fungsi sederhana untuk memeriksa keseragaman distribusi nilai 1...K dalam v. Kita
menerima hasilnya jika untuk semua frekuensi


\>function checkrandom (v, delta=1) ...


      K=max(v); n=cols(v);
      fr=getfrequencies(v,1:K);
      return max(fr/n-1/K)<delta/sqrt(n);
      endfunction
</pre>
Memang fungsi tersebut menolak distribusi seragam.


\>checkrandom(wrongdice(1,1000000))


    0

Dan fungsi tersebut menerima pembangkit bilangan acak bawaan.


\>checkrandom(intrandom(1,1000000,6))


    1

Kita dapat menghitung distribusi binomial. Pertama ada bindis(), yang mengembalikan peluang
i keberhasilan atau kurang dari n percobaan.


\>bindis(410,1000,0.4)


    0.751401349654

Fungsi invers Beta digunakan untuk menghitung interval kepercayaan Clopper-Pearson bagi
parameter p. Tingkat default-nya adalah alpha.


Artinya, jika p berada di luar interval tersebut, hasil pengamatan 410 dari 1000 merupakan
kejadian langka.


\>clopperpearson(410,1000)


    [0.37932,  0.441212]

Perintah-perintah berikut adalah cara langsung untuk mendapatkan hasil di atas. Namun untuk
n besar, penjumlahan langsung tidak akurat dan lambat.


\>p=0.4; i=0:410; n=1000; sum(bin(n,i)\*p^i\*(1-p)^(n-i))


    0.751401349655

Omong-omong, invbindis() menghitung invers dari bindis().


\>invbindis(0.75,1000,0.4)


    409.932733047

Dalam permainan Bridge, misalkan terdapat 5 kartu tersisa (dari 52) pada dua tangan (26
kartu). Mari kita hitung peluang pembagian yang lebih buruk daripada 3:2 (misalnya 0:5, 1:4,
4:1 atau 5:0).


\>2\*hypergeomsum(1,5,13,26)


    0.321739130435

Terdapat pula simulasi distribusi multinomial.


\>randmultinomial(10,1000,[0.4,0.1,0.5])


              381           100           519 
              376            91           533 
              417            80           503 
              440            94           466 
              406           112           482 
              408            94           498 
              395           107           498 
              399            96           505 
              428            87           485 
              400            99           501 

# Memplot Data

Untuk memplot data, kita coba hasil pemilihan umum Jerman sejak 1990, yang diukur dalam
jumlah kursi.


\>BW := [ ...  
\>   1990,662,319,239,79,8,17; ...  
\>   1994,672,294,252,47,49,30; ...  
\>   1998,669,245,298,43,47,36; ...  
\>   2002,603,248,251,47,55,2; ...  
\>   2005,614,226,222,61,51,54; ...  
\>   2009,622,239,146,93,68,76; ...  
\>   2013,631,311,193,0,63,64];


Untuk nama partai, kita memakai vektor string.


\>P:=["CDU/CSU","SPD","FDP","Gr","Li"];


Mari kita cetak persentasenya dengan rapi.


Pertama kita ambil kolom-kolom yang diperlukan. Kolom 3 sampai 7 adalah jumlah kursi tiap
partai, dan kolom 2 adalah jumlah seluruh kursi. Kolom 1 adalah tahun pemilihan umum.


\>BT:=BW[,3:7]; BT:=BT/sum(BT); YT:=BW[,1]';


Kemudian kita cetak statistiknya dalam bentuk tabel. Kita memakai nama partai sebagai judul
kolom, dan tahun sebagai judul baris. Lebar kolom default adalah wc=10, tetapi kita memilih
keluaran yang lebih rapat. Kolom akan diperlebar untuk label kolom jika diperlukan.


\>writetable(BT\*100,wc=6,dc=0,\>fixed,labc=P,labr=YT)


           CDU/CSU   SPD   FDP    Gr    Li
      1990      48    36    12     1     3
      1994      44    38     7     7     4
      1998      37    45     6     7     5
      2002      41    42     8     9     0
      2005      37    36    10     8     9
      2009      38    23    15    11    12
      2013      49    31     0    10    10

Perkalian matriks berikut mengambil jumlah persentase dua partai besar, yang menunjukkan
bahwa partai-partai kecil memperoleh tambahan kursi di parlemen hingga tahun 2009.


\>BT1:=(BT.[1;1;0;0;0])'\*100


    [84.29,  81.25,  81.1659,  82.7529,  72.9642,  61.8971,  79.8732]

Ada pula plot statistik sederhana. Kita memakainya untuk menampilkan garis dan titik
sekaligus. Alternatifnya adalah memanggil plot2d dua kali dengan &gt;add.


\>statplot(YT,BT1,"b"):


![images/TugasAplikom8Alvina25030630110-012.png](images/TugasAplikom8Alvina25030630110-012.png)

Mendefinisikan warna untuk tiap partai.


\>CP:=[rgb(0.5,0.5,0.5),red,yellow,green,rgb(0.8,0,0)];


Sekarang kita dapat menggambar hasil pemilu 2009 dan perubahannya dalam satu plot
menggunakan figure. Kita dapat menambahkan vektor kolom pada setiap plot.


\>figure(2,1);  ...  
\>   figure(1); columnsplot(BW[6,3:7],P,color=CP); ...  
\>   figure(2); columnsplot(BW[6,3:7]-BW[5,3:7],P,color=CP);  ...  
\>   figure(0):


![images/TugasAplikom8Alvina25030630110-013.png](images/TugasAplikom8Alvina25030630110-013.png)

Plot data (dataplot) menggabungkan baris-baris data statistik dalam satu plot.


\>J:=BW[,1]'; DP:=BW[,3:7]'; ...  
\>   dataplot(YT,BT',color=CP);  ...  
\>   labelbox(P,colors=CP,styles="[]",\>points,w=0.2,x=0.3,y=0.4):


![images/TugasAplikom8Alvina25030630110-014.png](images/TugasAplikom8Alvina25030630110-014.png)

Plot kolom 3D menampilkan baris-baris data statistik dalam bentuk kolom. Kita memberikan
label untuk baris dan kolom. angle adalah sudut pandang.


\>columnsplot3d(BT,scols=P,srows=YT, ...  
\>     angle=30°,ccols=CP):


![images/TugasAplikom8Alvina25030630110-015.png](images/TugasAplikom8Alvina25030630110-015.png)

Representasi lain adalah plot mosaik. Perhatikan bahwa kolom pada plot mewakili kolom
matriks. Karena label CDU/CSU panjang, kita memakai jendela yang lebih kecil dari biasanya.


\>shrinkwindow(\>smaller);  ...  
\>   mosaicplot(BT',srows=YT,scols=P,color=CP,style="#"); ...  
\>   shrinkwindow():


![images/TugasAplikom8Alvina25030630110-016.png](images/TugasAplikom8Alvina25030630110-016.png)

Kita juga dapat membuat diagram lingkaran. Karena partai hitam dan kuning membentuk koalisi,
kita mengurutkan ulang elemennya.


\>i=[1,3,5,4,2]; piechart(BW[6,3:7][i],color=CP[i],lab=P[i]):


![images/TugasAplikom8Alvina25030630110-017.png](images/TugasAplikom8Alvina25030630110-017.png)

Berikut jenis plot yang lain.


\>starplot(normal(1,10)+4,lab=1:10,\>rays):


![images/TugasAplikom8Alvina25030630110-018.png](images/TugasAplikom8Alvina25030630110-018.png)

Beberapa plot di plot2d baik untuk statistika. Berikut plot impuls dari data acak
berdistribusi seragam pada [0,1].


\>plot2d(makeimpulse(1:10,random(1,10)),\>bar):


![images/TugasAplikom8Alvina25030630110-019.png](images/TugasAplikom8Alvina25030630110-019.png)

Namun untuk data berdistribusi eksponensial, kita mungkin memerlukan plot logaritmik.


\>logimpulseplot(1:10,-log(random(1,10))\*10):


![images/TugasAplikom8Alvina25030630110-020.png](images/TugasAplikom8Alvina25030630110-020.png)

Fungsi columnsplot() lebih mudah digunakan karena hanya memerlukan vektor nilai. Selain itu,
label-labelnya dapat diatur sesuka kita, seperti yang sudah didemonstrasikan dalam tutorial
ini.


Berikut aplikasi lain, yaitu menghitung banyaknya huruf dalam sebuah kalimat dan memplot
statistiknya.


\>v=strtochar("the quick brown fox jumps over the lazy dog"); ...  
\>   w=ascii("a"):ascii("z"); x=getmultiplicities(w,v); ...  
\>   cw=[]; for k=w; cw=cw|char(k); end; ...  
\>   columnsplot(x,lab=cw,width=0.05):


![images/TugasAplikom8Alvina25030630110-021.png](images/TugasAplikom8Alvina25030630110-021.png)

Sumbu juga dapat diatur secara manual.


\>n=10; p=0.4; i=0:n; x=bin(n,i)\*p^i\*(1-p)^(n-i); ...  
\>   columnsplot(x,lab=i,width=0.05,<frame,<grid); ...  
\>   yaxis(0,0:0.1:1,style="-\>",\>left); xaxis(0,style="."); ...  
\>   label("p",0,0.25), label("i",11,0); ...  
\>   textbox(["Binomial distribution","with p=0.4"]):


![images/TugasAplikom8Alvina25030630110-022.png](images/TugasAplikom8Alvina25030630110-022.png)

Berikut cara untuk memplot frekuensi bilangan dalam sebuah vektor.


Kita membuat vektor bilangan bulat acak.


\>v:=intrandom(1,10,10)


    [8,  5,  8,  8,  6,  8,  8,  3,  5,  5]

Kemudian mengambil bilangan-bilangan yang berbeda (unik) dalam v.


\>vu:=unique(v)


    [3,  5,  6,  8]

Dan memplot frekuensinya dalam plot kolom.


\>columnsplot(getmultiplicities(vu,v),lab=vu,style="/"):


![images/TugasAplikom8Alvina25030630110-023.png](images/TugasAplikom8Alvina25030630110-023.png)

Kita ingin mendemonstrasikan fungsi untuk distribusi empiris nilai-nilai data.


\>x=normal(1,20);


Fungsi empdist(x,vs) memerlukan larik nilai yang terurut. Jadi kita harus mengurutkan x
sebelum memakainya.


\>xs=sort(x);


Kemudian kita memplot distribusi empiris dan beberapa batang kepadatan dalam satu plot.
Sebagai ganti plot batang untuk distribusi, kali ini kita memakai plot gigi gergaji.


\>figure(2,1); ...  
\>   figure(1); plot2d("empdist",-4,4;xs); ...  
\>   figure(2); plot2d(histo(x,v=-4:0.2:4,<bar));  ...  
\>   figure(0):


![images/TugasAplikom8Alvina25030630110-024.png](images/TugasAplikom8Alvina25030630110-024.png)

Plot pencar (scatter plot) mudah dibuat di Euler dengan plot titik biasa. Grafik berikut
menunjukkan bahwa X dan X+Y berkorelasi positif dengan jelas.


\>x=normal(1,100); plot2d(x,x+rotright(x),\>points,style=".."):


![images/TugasAplikom8Alvina25030630110-025.png](images/TugasAplikom8Alvina25030630110-025.png)

Sering kali kita ingin membandingkan dua sampel dari distribusi yang berbeda. Hal ini dapat
dilakukan dengan plot kuantil-kuantil (Q-Q plot).


Sebagai percobaan, kita coba distribusi student-t dan distribusi normal.


\>x=randt(1,1000,5); y=randnormal(1,1000,mean(x),dev(x)); ...  
\>   plot2d("x",r=6,style="--",yl="normal",xl="student-t",\>vertical); ...  
\>   plot2d(sort(x),sort(y),\>points,color=red,style="x",\>add):


![images/TugasAplikom8Alvina25030630110-026.png](images/TugasAplikom8Alvina25030630110-026.png)

Plot tersebut menunjukkan dengan jelas bahwa nilai-nilai berdistribusi normal cenderung
lebih kecil pada kedua ujung ekstrem.


Jika kedua distribusi berukuran berbeda, kita dapat memperbesar yang lebih kecil atau
memperkecil yang lebih besar. Fungsi berikut baik untuk keduanya. Fungsi ini mengambil
nilai-nilai median dengan persentase antara 0 dan 1.


\>function medianexpand (x,n) := median(x,p=linspace(0,1,n-1));


Mari kita bandingkan dua distribusi yang sama.


\>x=random(1000); y=random(400); ...  
\>   plot2d("x",0,1,style="--"); ...  
\>   plot2d(sort(medianexpand(x,400)),sort(y),\>points,color=red,style="x",\>add):


![images/TugasAplikom8Alvina25030630110-027.png](images/TugasAplikom8Alvina25030630110-027.png)

# Regresi dan Korelasi

Regresi linear dapat dilakukan dengan fungsi polyfit() atau berbagai fungsi fit lainnya.


Sebagai permulaan, kita mencari garis regresi untuk data univariat dengan polyfit(x,y,1).


\>x=1:10; y=[2,3,1,5,6,3,7,8,9,8]; writetable(x'|y',labc=["x","y"])


             x         y
             1         2
             2         3
             3         1
             4         5
             5         6
             6         3
             7         7
             8         8
             9         9
            10         8

Kita ingin membandingkan hasil fit tanpa bobot dan dengan bobot. Pertama koefisien fit
linear.


\>p=polyfit(x,y,1)


    [0.733333,  0.812121]

Sekarang koefisien dengan bobot yang menekankan nilai-nilai terakhir.


\>w &= "exp(-(x-10)^2/10)"; pw=polyfit(x,y,1,w=w(x))


    [4.71566,  0.38319]

Kita menyatukan semuanya dalam satu plot untuk titik data dan garis regresi, serta untuk
bobot yang digunakan.


\>figure(2,1);  ...  
\>   figure(1); statplot(x,y,"b",xl="Regression"); ...  
\>     plot2d("evalpoly(x,p)",\>add,color=blue,style="--"); ...  
\>     plot2d("evalpoly(x,pw)",5,10,\>add,color=red,style="--"); ...  
\>   figure(2); plot2d(w,1,10,\>filled,style="/",fillcolor=red,xl=w); ...  
\>   figure(0):


![images/TugasAplikom8Alvina25030630110-028.png](images/TugasAplikom8Alvina25030630110-028.png)

Sebagai contoh lain, kita membaca dari sebuah file hasil survei mahasiswa: umur mereka, umur
orang tua mereka, dan jumlah saudara kandung.


Tabel ini memuat "m" dan "f" pada kolom kedua. Kita memakai variabel tok2 untuk menetapkan
terjemahan yang tepat, bukan membiarkan readtable() mengumpulkan terjemahannya.


\>{MS,hd}:=readtable("table1.dat",tok2:=["m","f"]);  ...  
\>   writetable(MS,labc=hd,tok2:=["m","f"]);


    Could not open the file
    table1.dat
    for reading!
    Try "trace errors" to inspect local variables after errors.
    readtable:
        if filename!=none then open(filename,"r"); endif;

Bagaimana umur-umur tersebut saling bergantung? Kesan pertama diperoleh dari plot pencar
berpasangan.


\>scatterplots(tablecol(MS,3:5),hd[3:5]):


    Variable or function MS not found.
    Error in:
    scatterplots(tablecol(MS,3:5),hd[3:5]): ...
                            ^

Jelas bahwa umur ayah dan ibu saling bergantung. Mari kita tentukan dan gambar garis
regresinya.


\>cs:=MS[,4:5]'; ps:=polyfit(cs[1],cs[2],1)


    MS is not a variable!
    Error in:
    cs:=MS[,4:5]'; ps:=polyfit(cs[1],cs[2],1) ...
                ^

Ini jelas model yang salah. Garis regresinya adalah s=17+0,74t, dengan t umur ibu dan s umur
ayah. Selisih umur mungkin sedikit bergantung pada umur, tetapi tidak terlalu besar.


Sebaliknya, kita menduga fungsi berbentuk s=a+t. Maka a adalah rerata dari s-t, yaitu rata-
rata selisih umur antara ayah dan ibu.


\>da:=mean(cs[2]-cs[1])


    cs is not a variable!
    Error in:
    da:=mean(cs[2]-cs[1]) ...
                  ^

Mari kita gambar ini dalam satu plot pencar.


\>plot2d(cs[1],cs[2],\>points);  ...  
\>   plot2d("evalpoly(x,ps)",color=red,style=".",\>add);  ...  
\>   plot2d("x+da",color=blue,\>add):


    cs is not a variable!
    Error in:
    plot2d(cs[1],cs[2],&gt;points);  plot2d("evalpoly(x,ps)",color=re ...
                ^

Berikut plot kotak untuk kedua umur. Plot ini hanya menunjukkan bahwa umurnya berbeda.


\>boxplot(cs,["mothers","fathers"]):


    Variable or function cs not found.
    Error in:
    boxplot(cs,["mothers","fathers"]): ...
              ^

Menarik bahwa selisih median tidak sebesar selisih rerata.


\>median(cs[2])-median(cs[1])


    cs is not a variable!
    Error in:
    median(cs[2])-median(cs[1]) ...
                ^

Koefisien korelasi menunjukkan adanya korelasi positif.


\>correl(cs[1],cs[2])


    cs is not a variable!
    Error in:
    correl(cs[1],cs[2]) ...
                ^

Korelasi peringkat merupakan ukuran kesamaan urutan pada kedua vektor. Nilainya juga cukup
positif.


\>rankcorrel(cs[1],cs[2])


    cs is not a variable!
    Error in:
    rankcorrel(cs[1],cs[2]) ...
                    ^

# Membuat Fungsi Baru

Tentu saja bahasa EMT dapat dipakai untuk memprogram fungsi baru. Misalnya, kita
mendefinisikan fungsi kemencengan (skewness).


dengan m adalah rerata x.


\>function skew (x:vector) ...


    m=mean(x);
    return sqrt(cols(x))*sum((x-m)^3)/(sum((x-m)^2))^(3/2);
    endfunction
</pre>
Seperti yang Anda lihat, kita dapat dengan mudah memakai bahasa matriks untuk mendapatkan
implementasi yang sangat singkat dan efisien. Mari kita coba fungsi ini.


\>data=normal(20); skew(normal(10))


    -0.198710316203

Berikut fungsi lain, yang disebut koefisien kemencengan Pearson.


\>function skew1 (x) := 3\*(mean(x)-median(x))/dev(x)

\>skew1(data)


    -0.0801873249135

# Simulasi Monte Carlo

Euler dapat dipakai untuk mensimulasikan kejadian acak. Kita telah melihat contoh sederhana
di atas. Berikut contoh lain, yaitu mensimulasikan 1000 kali pelemparan 3 dadu, lalu
menanyakan distribusi jumlah mata dadunya.


\>ds:=sum(intrandom(1000,3,6))';  fs=getmultiplicities(3:18,ds)


    [5,  17,  35,  44,  75,  97,  114,  116,  143,  116,  104,  53,  40,
    22,  13,  6]

Sekarang kita dapat menggambarnya.


\>columnsplot(fs,lab=3:18):


![images/TugasAplikom8Alvina25030630110-029.png](images/TugasAplikom8Alvina25030630110-029.png)

Menentukan distribusi harapan tidaklah mudah. Kita memakai rekursi tingkat lanjut untuk ini.


Fungsi berikut menghitung banyaknya cara bilangan k dapat dinyatakan sebagai jumlah n
bilangan pada rentang 1 sampai m. Fungsi ini bekerja secara rekursif dengan cara yang jelas.


\>function map countways (k; n, m) ...


      if n==1 then return k>=1 && k<=m
      else
        sum=0; 
        loop 1 to m; sum=sum+countways(k-#,n-1,m); end;
        return sum;
      end;
    endfunction
</pre>
Berikut hasil untuk tiga kali pelemparan dadu.


\>countways(5:25,5,5)


    [1,  5,  15,  35,  70,  121,  185,  255,  320,  365,  381,  365,  320,
    255,  185,  121,  70,  35,  15,  5,  1]

\>cw=countways(3:18,3,6)


    [1,  3,  6,  10,  15,  21,  25,  27,  27,  25,  21,  15,  10,  6,  3,
    1]

Kita menambahkan nilai harapan pada plot.


\>plot2d(cw/6^3\*1000,\>add); plot2d(cw/6^3\*1000,\>points,\>add):


![images/TugasAplikom8Alvina25030630110-030.png](images/TugasAplikom8Alvina25030630110-030.png)

Untuk simulasi lain, simpangan baku rerata n peubah acak berdistribusi normal baku (0,1)
adalah 1/sqrt(n).


\>longformat; 1/sqrt(10)


    0.316227766017

Mari kita periksa ini dengan simulasi. Kita membangkitkan 10000 kali vektor acak berukuran
10.


\>M=normal(10000,10); dev(mean(M)')


    0.319493614817

\>plot2d(mean(M)',\>distribution):


![images/TugasAplikom8Alvina25030630110-031.png](images/TugasAplikom8Alvina25030630110-031.png)

Median dari 10 bilangan acak normal baku memiliki simpangan baku yang lebih besar.


\>dev(median(M)')


    0.374460271535

Karena kita dapat dengan mudah membangkitkan jalan acak (random walk), kita dapat
mensimulasikan proses Wiener. Kita mengambil 1000 langkah dari 1000 proses. Kemudian kita
memplot simpangan baku dan rerata pada langkah ke-n dari proses-proses tersebut bersama
nilai harapannya (warna merah).


\>n=1000; m=1000; M=cumsum(normal(n,m)/sqrt(m)); ...  
\>   t=(1:n)/n; figure(2,1); ...  
\>   figure(1); plot2d(t,mean(M')'); plot2d(t,0,color=red,\>add); ...  
\>   figure(2); plot2d(t,dev(M')'); plot2d(t,sqrt(t),color=red,\>add); ...  
\>   figure(0):


![images/TugasAplikom8Alvina25030630110-032.png](images/TugasAplikom8Alvina25030630110-032.png)

# Uji Hipotesis

Uji hipotesis adalah alat penting dalam statistika. Di Euler, banyak uji yang telah
diimplementasikan. Semua uji ini mengembalikan peluang galat (nilai-p) yang kita terima jika
kita menolak hipotesis nol.


Sebagai contoh, kita menguji keseragaman pelemparan dadu. Pada 600 kali pelemparan, kita
memperoleh nilai-nilai berikut, yang kita masukkan ke dalam uji khi-kuadrat.


\>chitest([90,103,114,101,103,89],dup(100,6)')


    0.498830517952

Uji khi-kuadrat juga memiliki mode yang memakai simulasi Monte Carlo untuk menguji
statistiknya. Hasilnya seharusnya hampir sama. Parameter &gt;p menafsirkan vektor y sebagai
vektor peluang.


\>chitest([90,103,114,101,103,89],dup(1/6,6)',\>p,\>montecarlo)


    0.526

Nilai ini terlalu besar untuk menolak hipotesis, sehingga kita tidak dapat menolak
distribusi seragam. Ini tidak membuktikan bahwa dadu kita adil, tetapi kita tidak dapat
menolak hipotesis kita.


Selanjutnya kita membangkitkan 1000 pelemparan dadu menggunakan pembangkit bilangan acak,
dan melakukan uji yang sama.


\>n=1000; t=random([1,n\*6]); chitest(count(t\*6,6),dup(n,6)')


    0.528028118442

Mari kita uji nilai rerata 100 dengan uji-t.


\>s=200+normal([1,100])\*10; ...  
\>   ttest(mean(s),dev(s),100,200)


    0.0218365848476

Fungsi ttest() memerlukan nilai rerata, simpangan baku, banyaknya data, dan nilai rerata
yang diuji.


Sekarang mari kita periksa apakah dua hasil pengukuran memiliki rerata yang sama. Kita
menolak hipotesis bahwa keduanya memiliki rerata sama jika hasilnya &lt;0,05.


\>tcomparedata(normal(1,10),normal(1,10))


    0.38722000942

Jika kita menambahkan bias pada salah satu distribusi, penolakan akan lebih sering terjadi.
Ulangi simulasi ini beberapa kali untuk melihat efeknya.


\>tcomparedata(normal(1,10),normal(1,10)+2)


    5.60009101758e-07

Pada contoh berikut, kita membangkitkan 20 lemparan dadu acak sebanyak 100 kali dan
menghitung banyaknya angka satu. Rata-ratanya seharusnya 20/6=3,3 kali.


\>R=random(100,20); R=sum(R\*6<=1)'; mean(R)


    3.28

Sekarang kita bandingkan banyaknya angka satu dengan distribusi binomial. Pertama kita plot
distribusi banyaknya angka satu.


\>plot2d(R,distribution=max(R)+1,even=1,style="\\/"):


![images/TugasAplikom8Alvina25030630110-033.png](images/TugasAplikom8Alvina25030630110-033.png)

\>t=count(R,21);


Kemudian kita menghitung nilai harapan.


\>n=0:20; b=bin(20,n)\*(1/6)^n\*(5/6)^(20-n)\*100;


Kita harus menggabungkan beberapa kategori agar diperoleh kategori yang cukup besar.


\>t1=sum(t[1:2])|t[3:7]|sum(t[8:21]); ...  
\>   b1=sum(b[1:2])|b[3:7]|sum(b[8:21]);


Uji khi-kuadrat menolak hipotesis bahwa distribusi kita adalah distribusi binomial jika
hasilnya &lt;0,05.


\>chitest(t1,b1)


    0.53921579764

Contoh berikut memuat hasil dua kelompok orang (misalnya laki-laki dan perempuan) yang
memilih satu dari enam partai.


\>A=[23,37,43,52,64,74;27,39,41,49,63,76];  ...  
\>     writetable(A,wc=6,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m    23    37    43    52    64    74
         f    27    39    41    49    63    76

Kita ingin menguji kebebasan (independensi) pilihan terhadap jenis kelamin. Uji tabel khi-
kuadrat melakukan hal ini. Hasilnya terlalu besar untuk menolak independensi. Jadi dari data
ini kita tidak dapat mengatakan bahwa pilihan bergantung pada jenis kelamin.


\>tabletest(A)


    0.990701632326

Berikut tabel harapan, jika kita mengasumsikan frekuensi pilihan yang teramati.


\>writetable(expectedtable(A),wc=6,dc=1,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m  24.9  37.9  41.9  50.3  63.3  74.7
         f  25.1  38.1  42.1  50.7  63.7  75.3

Kita dapat menghitung koefisien kontingensi terkoreksi. Karena nilainya sangat dekat dengan
0, kita simpulkan bahwa pilihan tidak bergantung pada jenis kelamin.


\>contingency(A)


    0.0427225484717

# Beberapa Uji Lainnya

Selanjutnya kita memakai analisis variansi (uji-F) untuk menguji apakah tiga sampel data
berdistribusi normal memiliki rerata yang sama. Metode ini disebut ANOVA (analysis of
variance). Di Euler digunakan fungsi varanalysis().


\>x1=[109,111,98,119,91,118,109,99,115,109,94]; mean(x1),


    106.545454545

\>x2=[120,124,115,139,114,110,113,120,117]; mean(x2),


    119.111111111

\>x3=[120,112,115,110,105,134,105,130,121,111]; mean(x3)


    116.3

\>varanalysis(x1,x2,x3)


    0.0138048221371

Ini berarti kita menolak hipotesis bahwa rerata ketiganya sama, dengan peluang galat 1,3%.


Ada pula uji median, yang menolak sampel data dengan distribusi berbeda dengan menguji
median dari gabungan sampel.


\>a=[56,66,68,49,61,53,45,58,54];

\>b=[72,81,51,73,69,78,59,67,65,71,68,71];

\>mediantest(a,b)


    0.0241724220052

Uji lain untuk kesamaan adalah uji peringkat. Uji ini jauh lebih tajam daripada uji median.


\>ranktest(a,b)


    0.00199969612469

Pada contoh berikut, kedua distribusi memiliki rerata yang sama.


\>ranktest(random(1,100),random(1,50)\*3-1)


    0.129608141484

Sekarang mari kita simulasikan dua perlakuan a dan b yang diberikan kepada orang yang
berbeda.


\>a=[8.0,7.4,5.9,9.4,8.6,8.2,7.6,8.1,6.2,8.9];

\>b=[6.8,7.1,6.8,8.3,7.9,7.2,7.4,6.8,6.8,8.1];


Uji tanda (signum test) memutuskan apakah a lebih baik daripada b.


\>signtest(a,b)


    0.0546875

Galatnya terlalu besar. Kita tidak dapat menolak bahwa a sama baiknya dengan b.


Uji Wilcoxon lebih tajam daripada uji tanda, tetapi bergantung pada nilai kuantitatif
selisihnya.


\>wilcoxon(a,b)


    0.0296680599405

Mari kita coba dua uji lagi menggunakan deret yang dibangkitkan.


\>wilcoxon(normal(1,20),normal(1,20)-1)


    0.0068706451766

\>wilcoxon(normal(1,20),normal(1,20))


    0.275145971064

# Bilangan Acak

Berikut adalah uji untuk pembangkit bilangan acak. Euler memakai pembangkit yang sangat
baik, sehingga kita tidak perlu mengkhawatirkan masalah.


Pertama kita membangkitkan sepuluh juta bilangan acak pada [0,1].


\>n:=10000000; r:=random(1,n);


Selanjutnya kita menghitung jarak antara dua bilangan yang kurang dari 0,05.


\>a:=0.05; d:=differences(nonzeros(r<a));


Terakhir, kita memplot berapa kali setiap jarak muncul, dan membandingkannya dengan nilai
harapan.


\>m=getmultiplicities(1:100,d); plot2d(m); ...  
\>     plot2d("n\*(1-a)^(x-1)\*a^2",color=red,\>add):


![images/TugasAplikom8Alvina25030630110-034.png](images/TugasAplikom8Alvina25030630110-034.png)

Menghapus data.


\>remvalue n;


# Pengantar untuk Pengguna R Project

Jelas EMT tidak bersaing dengan R sebagai paket statistika. Namun, banyak prosedur dan
fungsi statistika yang juga tersedia di EMT, sehingga EMT dapat memenuhi kebutuhan dasar.
Lagi pula, EMT dilengkapi paket numerik dan sistem aljabar komputer.


Notebook ini ditujukan bagi Anda yang sudah familier dengan R tetapi perlu mengetahui
perbedaan sintaks EMT dan R. Kami mencoba memberikan gambaran tentang hal-hal yang jelas
maupun yang kurang jelas yang perlu Anda ketahui.


Selain itu, kita melihat cara bertukar data antara kedua sistem.


Catatan: ini masih dalam pengembangan.


# Sintaks Dasar

Hal pertama yang Anda pelajari di R adalah membuat vektor. Di EMT, perbedaan utamanya adalah
operator : dapat memakai ukuran langkah. Selain itu operator ini memiliki daya ikat yang
rendah.


\>n=10; 0:n/20:n-1


    [0,  0.5,  1,  1.5,  2,  2.5,  3,  3.5,  4,  4.5,  5,  5.5,  6,  6.5,
    7,  7.5,  8,  8.5,  9]

Fungsi c() tidak ada. Kita dapat memakai vektor untuk menggabungkan sesuatu.


Contoh berikut, seperti banyak contoh lain, berasal dari "Introduction to R" yang disertakan
dalam R project. Jika Anda membaca PDF tersebut, Anda akan melihat bahwa tutorial ini
mengikuti alurnya.


\>x=[10.4, 5.6, 3.1, 6.4, 21.7]; [x,0,x]


    [10.4,  5.6,  3.1,  6.4,  21.7,  0,  10.4,  5.6,  3.1,  6.4,  21.7]

Operator titik dua dengan ukuran langkah di EMT digantikan oleh fungsi seq() di R. Kita
dapat menuliskan fungsi ini di EMT.


\>function seq(a,b,c) := a:b:c; ...  
\>   seq(0,-0.1,-1)


    [0,  -0.1,  -0.2,  -0.3,  -0.4,  -0.5,  -0.6,  -0.7,  -0.8,  -0.9,  -1]

Fungsi rep() dari R tidak ada di EMT. Untuk masukan berupa vektor, fungsi ini dapat ditulis
sebagai berikut.


\>function rep(x:vector,n:index) := flatten(dup(x,n)); ...  
\>   rep(x,2)


    [10.4,  5.6,  3.1,  6.4,  21.7,  10.4,  5.6,  3.1,  6.4,  21.7]

Perhatikan bahwa "=" atau ":=" dipakai untuk penugasan, sedangkan operator "-&gt;" dipakai
untuk satuan di EMT.


\>125km -\> " miles"


    77.6713990297 miles

Operator "&lt;-" untuk penugasan memang membingungkan dan bukan ide yang baik dari R. Berikut
ini akan membandingkan a dan -4 di EMT.


\>a=2; a<-4


    0

Di R, "a&lt;-4&lt;3" berfungsi, tetapi "a&lt;-4&lt;-3" tidak. Saya juga mengalami ambiguitas serupa di
EMT, tetapi berusaha menghilangkannya sedikit demi sedikit.


EMT dan R memiliki vektor bertipe boolean. Namun di EMT, bilangan 0 dan 1 dipakai untuk
menyatakan salah dan benar. Di R, nilai true dan false tetap dapat dipakai dalam aritmetika
biasa seperti di EMT.


\>x<5, %\*x


    [0,  0,  1,  0,  0]
    [0,  0,  3.1,  0,  0]

EMT menghasilkan galat atau NAN tergantung pada flag "errors".


\>errors off; 0/0, isNAN(sqrt(-1)), errors on;


    NAN
    1

String di R dan EMT sama. Keduanya memakai locale saat ini, bukan Unicode.


Di R ada paket untuk Unicode. Di EMT, string dapat berupa string Unicode. String Unicode
dapat diterjemahkan ke pengodean lokal dan sebaliknya. Selain itu, u"..." dapat memuat
entitas HTML.


\>u"&#169; Ren&eacut; Grothmann"


    Â© RenÃ© Grothmann

Yang berikut mungkin tampil benar atau tidak di sistem Anda sebagai huruf A dengan titik dan
garis di atasnya. Hal ini bergantung pada font yang Anda gunakan.


\>chartoutf([480])


    Ç 

Penyambungan string dilakukan dengan "+" atau "|". Penyambungan dapat menyertakan angka,
yang akan dicetak dengan format saat ini.


\>"pi = "+pi


    pi = 3.14159265359

# Pengindeksan

Sebagian besar waktu, ini bekerja seperti di R.


Namun EMT menafsirkan indeks negatif sebagai penghitungan dari belakang vektor, sedangkan R
menafsirkan x[n] sebagai x tanpa elemen ke-n.


\>x, x[1:3], x[-2]


    [10.4,  5.6,  3.1,  6.4,  21.7]
    [10.4,  5.6,  3.1]
    6.4

Perilaku R dapat diperoleh di EMT dengan drop().


\>drop(x,2)


    [10.4,  3.1,  6.4,  21.7]

Vektor logika tidak diperlakukan secara khusus sebagai indeks di EMT, berbeda dengan R. Di
EMT Anda perlu mengambil elemen tak nol terlebih dahulu.


\>x, x\>5, x[nonzeros(x\>5)]


    [10.4,  5.6,  3.1,  6.4,  21.7]
    [1,  1,  0,  1,  1]
    [10.4,  5.6,  6.4,  21.7]

Seperti di R, vektor indeks dapat memuat pengulangan.


\>x[[1,2,2,1]]


    [10.4,  5.6,  5.6,  10.4]

Namun nama untuk indeks tidak dimungkinkan di EMT. Untuk paket statistika, hal ini sering
diperlukan untuk memudahkan akses elemen vektor.


Untuk meniru perilaku ini, kita dapat mendefinisikan fungsi sebagai berikut.


\>function sel (v,i,s) := v[indexof(s,i)]; ...  
\>   s=["first","second","third","fourth"]; sel(x,["first","third"],s)


    
    Trying to overwrite protected function sel!
    Error in:
    function sel (v,i,s) := v[indexof(s,i)]; ... ...
                 ^
    
    Trying to overwrite protected function sel!
    Error in:
    function sel (v,i,s) := v[indexof(s,i)]; ... ...
                 ^
    [10.4,  3.1]

# Tipe Data

EMT memiliki lebih banyak tipe data tetap daripada R. Di R terdapat vektor yang dapat
bertambah panjang: Anda dapat membuat vektor numerik kosong v dan memberi nilai pada elemen
v[17]. Hal ini tidak mungkin di EMT.


Cara berikut agak tidak efisien.


\>v=[]; for i=1 to 10000; v=v|i; end;


EMT akan membuat vektor dengan v dan i yang ditambahkan pada stack, lalu menyalin vektor itu
kembali ke variabel global v.


Cara yang lebih efisien adalah mendefinisikan vektor terlebih dahulu.


\>v=zeros(10000); for i=1 to 10000; v[i]=i; end;


Untuk mengubah tipe data di EMT, Anda dapat memakai fungsi seperti complex().


\>complex(1:4)


    [ 1+0i ,  2+0i ,  3+0i ,  4+0i  ]

Konversi ke string hanya dimungkinkan untuk tipe data dasar. Format saat ini dipakai untuk
penyambungan string sederhana. Namun ada fungsi seperti print() atau frac().


Untuk vektor, Anda dapat dengan mudah menulis fungsi sendiri.


\>function tostr (v) ...


    s="[";
    loop 1 to length(v);
       s=s+print(v[#],2,0);
       if #<length(v) then s=s+","; endif;
    end;
    return s+"]";
    endfunction
</pre>
\>tostr(linspace(0,1,10))


    [0.00,0.10,0.20,0.30,0.40,0.50,0.60,0.70,0.80,0.90,1.00]

Untuk komunikasi dengan Maxima, ada fungsi convertmxm(), yang juga dapat dipakai untuk
memformat vektor sebagai keluaran.


\>convertmxm(1:10)


    [1,2,3,4,5,6,7,8,9,10]

Untuk LaTeX, perintah tex dapat dipakai untuk memperoleh perintah LaTeX.


\>tex(&[1,2,3])


    \left[ 1 , 2 , 3 \right] 

# Faktor dan Tabel

Pada pengantar R terdapat contoh dengan apa yang disebut faktor.


Berikut daftar wilayah dari 30 negara bagian.


\>austates = ["tas", "sa", "qld", "nsw", "nsw", "nt", "wa", "wa", ...  
\>   "qld", "vic", "nsw", "vic", "qld", "qld", "sa", "tas", ...  
\>   "sa", "nt", "wa", "vic", "qld", "nsw", "nsw", "wa", ...  
\>   "sa", "act", "nsw", "vic", "vic", "act"];


Misalkan kita memiliki pendapatan yang bersesuaian di setiap negara bagian.


\>incomes = [60, 49, 40, 61, 64, 60, 59, 54, 62, 69, 70, 42, 56, ...  
\>   61, 61, 61, 58, 51, 48, 65, 49, 49, 41, 48, 52, 46, ...  
\>   59, 46, 58, 43];


Sekarang kita ingin menghitung rerata pendapatan di setiap wilayah. Sebagai program
statistika, R memiliki factor() dan tapply() untuk ini.


EMT dapat melakukannya dengan mencari indeks wilayah dalam daftar wilayah yang unik.


\>auterr=sort(unique(austates)); f=indexofsorted(auterr,austates)


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
    8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]

Pada titik ini, kita dapat menulis fungsi loop sendiri untuk mengerjakan satu faktor saja.


Atau kita dapat meniru fungsi tapply() dengan cara berikut.


\>function map tappl (i; f$:call, cat, x) ...


    u=sort(unique(cat));
    f=indexof(u,cat);
    return f$(x[nonzeros(f==indexof(u,i))]);
    endfunction
</pre>
Fungsi ini agak tidak efisien karena menghitung wilayah unik untuk setiap i, tetapi
berfungsi.


\>tappl(auterr,"mean",austates,incomes)


    [44.5,  57.3333333333,  55.5,  53.6,  55,  60.5,  56,  52.25]

Perhatikan bahwa fungsi ini bekerja untuk setiap vektor wilayah.


\>tappl(["act","nsw"],"mean",austates,incomes)


    [44.5,  57.3333333333]

Sekarang, paket statistika EMT mendefinisikan tabel seperti di R. Fungsi readtable() dan
writetable() dapat dipakai untuk masukan dan keluaran.


Jadi kita dapat mencetak rata-rata pendapatan tiap wilayah dengan tampilan yang rapi.


\>writetable(tappl(auterr,"mean",austates,incomes),labc=auterr,wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
       44.5  57.33   55.5   53.6     55   60.5     56  52.25

Kita juga dapat mencoba meniru perilaku R sepenuhnya.


Faktor sebaiknya disimpan dalam sebuah collection berisi data, kategori (negara bagian dan
wilayah pada contoh kita). Untuk EMT, kita menambahkan indeks yang telah dihitung
sebelumnya.


\>function makef (t) ...


    ## Factor data
    ## Returns a collection with data t, unique data, indices.
    ## See: tapply
    u=sort(unique(t));
    return {{t,u,indexofsorted(u,t)}};
    endfunction
</pre>
\>statef=makef(austates);


Sekarang elemen ketiga collection tersebut akan memuat indeks.


\>statef[3]


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
    8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]

Sekarang kita dapat meniru tapply() dengan cara berikut. Fungsi ini akan mengembalikan tabel
sebagai collection berisi data tabel dan judul kolom.


\>function tapply (t:vector,tf,f$:call) ...


    ## Makes a table of data and factors
    ## tf : output of makef()
    ## See: makef
    uf=tf[2]; f=tf[3]; x=zeros(length(uf));
    for i=1 to length(uf);
       ind=nonzeros(f==i);
       if length(ind)==0 then x[i]=NAN;
       else x[i]=f$(t[ind]);
       endif;
    end;
    return {{x,uf}};
    endfunction
</pre>
Kita tidak menambahkan banyak pemeriksaan tipe di sini. Satu-satunya tindakan pencegahan
adalah untuk kategori (faktor) yang tidak memiliki data. Namun seharusnya diperiksa juga
panjang t dan kebenaran collection tf.


Tabel ini dapat dicetak sebagai tabel dengan writetable().


\>writetable(tapply(incomes,statef,"mean"),wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
       44.5  57.33   55.5   53.6     55   60.5     56  52.25

# Larik (Array)

EMT hanya memiliki dua dimensi untuk larik. Tipe datanya disebut matriks. Namun akan mudah
menulis fungsi untuk dimensi yang lebih tinggi atau pustaka C untuk ini.


R memiliki lebih dari dua dimensi. Di R, larik adalah vektor dengan bidang dimensi.


Di EMT, vektor adalah matriks dengan satu baris. Vektor dapat diubah menjadi matriks dengan
redim().


\>shortformat; X=redim(1:20,4,5)


            1         2         3         4         5 
            6         7         8         9        10 
           11        12        13        14        15 
           16        17        18        19        20 

Pengambilan baris dan kolom, atau submatriks, sangat mirip dengan R.


\>X[,2:3]


            2         3 
            7         8 
           12        13 
           17        18 

Namun di R dimungkinkan menetapkan nilai pada daftar indeks tertentu dari vektor. Hal yang
sama di EMT hanya dapat dilakukan dengan loop.


\>function setmatrixvalue (M, i, j, v) ...


    loop 1 to max(length(i),length(j),length(v))
       M[i{#},j{#}] = v{#};
    end;
    endfunction
</pre>
Kita mendemonstrasikan ini untuk menunjukkan bahwa matriks dikirim sebagai referensi di EMT.
Jika Anda tidak ingin mengubah matriks asli M, Anda perlu menyalinnya di dalam fungsi.


\>setmatrixvalue(X,1:3,3:-1:1,0); X,


            1         2         0         4         5 
            6         0         8         9        10 
            0        12        13        14        15 
           16        17        18        19        20 

Hasil kali luar (outer product) di EMT hanya dapat dilakukan antara vektor. Hal ini otomatis
karena bahasa matriks. Satu vektor harus berupa vektor kolom dan yang lain vektor baris.


\>(1:5)\*(1:5)'


            1         2         3         4         5 
            2         4         6         8        10 
            3         6         9        12        15 
            4         8        12        16        20 
            5        10        15        20        25 

Pada PDF pengantar R terdapat contoh yang menghitung distribusi ab-cd untuk a,b,c,d yang
dipilih secara acak dari 0 sampai n. Penyelesaian di R adalah membentuk matriks 4 dimensi
dan menjalankan table() padanya.


Tentu saja ini dapat dicapai dengan loop. Namun loop tidak efektif di EMT maupun R. Di EMT,
kita dapat menulis loop dalam C dan itu akan menjadi solusi tercepat.


Tetapi kita ingin meniru perilaku R. Untuk itu, kita perlu meratakan (flatten) perkalian ab
dan membuat matriks ab-cd.


\>a=0:6; b=a'; p=flatten(a\*b); q=flatten(p-p'); ...  
\>   u=sort(unique(q)); f=getmultiplicities(u,q); ...  
\>   statplot(u,f,"h"):


![images/TugasAplikom8Alvina25030630110-035.png](images/TugasAplikom8Alvina25030630110-035.png)

Selain multiplisitas eksak, EMT dapat menghitung frekuensi dalam vektor.


\>getfrequencies(q,-50:10:50)


    [0,  23,  132,  316,  602,  801,  333,  141,  53,  0]

Cara paling mudah untuk memplot ini sebagai distribusi adalah sebagai berikut.


\>plot2d(q,distribution=11):


![images/TugasAplikom8Alvina25030630110-036.png](images/TugasAplikom8Alvina25030630110-036.png)

Namun kita juga dapat menghitung terlebih dahulu banyaknya data pada interval yang dipilih.
Tentu saja cara berikut memakai getfrequencies() secara internal.


Karena fungsi histo() mengembalikan frekuensi, kita perlu menskalakannya agar luas di bawah
grafik batang sama dengan 1.


\>{x,y}=histo(q,v=-55:10:55); y=y/sum(y)/differences(x); ...  
\>   plot2d(x,y,\>bar,style="/"):


![images/TugasAplikom8Alvina25030630110-037.png](images/TugasAplikom8Alvina25030630110-037.png)

# List

EMT memiliki dua jenis list. Yang satu adalah list global yang dapat diubah (mutable), dan
yang lain adalah tipe list yang tidak dapat diubah (immutable). Kita tidak membahas list
global di sini.


Tipe list yang tidak dapat diubah disebut collection di EMT. Collection berperilaku seperti
struktur di C, tetapi elemen-elemennya hanya bernomor dan tidak bernama.


\>L={{"Fred","Flintstone",40,[1990,1992]}}


    Fred
    Flintstone
    40
    [1990,  1992]

Saat ini elemen-elemen tidak memiliki nama, meskipun nama dapat ditetapkan untuk keperluan
khusus. Elemen diakses dengan nomor.


\>(L[4])[2]


    1992

# Masukan dan Keluaran File (Membaca dan Menulis Data)

Anda sering kali ingin mengimpor matriks data dari sumber lain ke EMT. Tutorial ini
menjelaskan berbagai cara untuk melakukannya. Fungsi sederhananya adalah writematrix() dan
readmatrix().


Mari kita demonstrasikan cara membaca dan menulis vektor bilangan real ke sebuah file.


\>a=random(1,100); mean(a), dev(a),


    0.49815
    0.28037

Untuk menulis data ke file, kita memakai fungsi writematrix().


Karena pengantar ini kemungkinan besar berada di direktori yang tidak dapat Anda tulisi,
kita menulis data ke direktori home pengguna. Untuk notebook Anda sendiri hal ini tidak
perlu, karena file data akan ditulis ke direktori yang sama.


\>filename="test.dat";


Sekarang kita menulis vektor kolom a' ke file. Ini menghasilkan satu angka pada setiap baris
file.


\>writematrix(a',filename);


Untuk membaca data, kita memakai readmatrix().


\>a=readmatrix(filename)';


Dan menghapus file tersebut.


\>fileremove(filename);

\>mean(a), dev(a),


    0.49815
    0.28037

Fungsi writematrix() atau writetable() dapat dikonfigurasi untuk bahasa lain.


Misalnya, jika Anda memiliki sistem Indonesia (pemisah desimal berupa koma), Excel Anda
memerlukan nilai dengan koma desimal yang dipisahkan titik koma dalam file csv (defaultnya
adalah comma separated values). File "test.csv" berikut akan muncul di folder kerja Anda.


\>filename="test.csv"; ...  
\>   writematrix(random(5,3),file=filename,separator=",");


Sekarang Anda dapat membuka file ini langsung dengan Excel versi Indonesia.


\>fileremove(filename);


Kadang-kadang kita memiliki string dengan token seperti berikut.


\>s1:="f m m f m m m f f f m m f";  ...  
\>   s2:="f f f m m f f";


Untuk menguraikannya menjadi token, kita mendefinisikan vektor token.


\>tok:=["f","m"]


    f
    m

Kemudian kita dapat menghitung berapa kali setiap token muncul dalam string, dan memasukkan
hasilnya ke dalam tabel.


\>M:=getmultiplicities(tok,strtokens(s1))\_ ...  
\>     getmultiplicities(tok,strtokens(s2));


Menulis tabel dengan judul token.


\>writetable(M,labc=tok,labr=1:2,wc=8)


                   f       m
           1       6       7
           2       5       2

Untuk statistika, EMT dapat membaca dan menulis tabel.


\>file="test.dat"; open(file,"w"); ...  
\>   writeln("A,B,C"); writematrix(random(3,3)); ...  
\>   close();


File tersebut tampak seperti ini.


\>printfile(file)


    A,B,C
    0.7003664386138074,0.1875530821001213,0.3262339279660414
    0.5926249243193858,0.1522927283984059,0.368140583062521
    0.8065535209872989,0.7265910840408142,0.7332619844597152
    

Fungsi readtable() dalam bentuk paling sederhana dapat membaca ini dan mengembalikan
collection berisi nilai-nilai dan baris judul.


\>L=readtable(file,\>list);


Collection ini dapat dicetak dengan writetable() ke notebook atau ke file.


\>writetable(L,wc=10,dc=5)


             A         B         C
       0.70037   0.18755   0.32623
       0.59262   0.15229   0.36814
       0.80655   0.72659   0.73326

Matriks nilai adalah elemen pertama L. Perhatikan bahwa mean() di EMT menghitung rerata
baris-baris suatu matriks.


\>mean(L[1])


      0.40472 
      0.37102 
      0.75547 

# File CSV

Pertama, mari kita tulis sebuah matriks ke dalam file. Untuk keluarannya, kita membuat file
di direktori kerja saat ini.


\>file="test.csv";  ...  
\>   M=random(3,3); writematrix(M,file);


Berikut isi file tersebut.


\>printfile(file)


    0.8221197733097619,0.821531098722547,0.7771240608094004
    0.8482947121863489,0.3237767724883862,0.6501422353377985
    0.1482301827518109,0.3297459716109594,0.6261901074210923
    

CSV ini dapat dibuka di sistem berbahasa Inggris ke dalam Excel dengan klik ganda. Jika Anda
menerima file seperti ini di sistem berbahasa Jerman, Anda perlu mengimpor data ke Excel
dengan memperhatikan titik desimal.


Namun titik desimal juga merupakan format default EMT. Anda dapat membaca matriks dari file
dengan readmatrix().


\>readmatrix(file)


      0.82212   0.82153   0.77712 
      0.84829   0.32378   0.65014 
      0.14823   0.32975   0.62619 

Dimungkinkan menulis beberapa matriks ke dalam satu file. Perintah open() dapat membuka file
untuk penulisan dengan parameter "w". Default-nya adalah "r" untuk membaca.


\>open(file,"w"); writematrix(M); writematrix(M'); close();


Matriks-matriks dipisahkan oleh baris kosong. Untuk membaca matriks-matriks tersebut, buka
file dan panggil readmatrix() beberapa kali.


\>open(file); A=readmatrix(); B=readmatrix(); A==B, close();


            1         0         0 
            0         1         0 
            0         0         1 

Pada Excel atau spreadsheet serupa, Anda dapat mengekspor matriks sebagai CSV (comma
separated values). Pada Excel 2007, gunakan "save as" dan "other formats", lalu pilih "CSV".
Pastikan tabel saat ini hanya memuat data yang ingin Anda ekspor.


Berikut contohnya.


\>printfile("excel-data.csv")


    Could not open the file
    excel-data.csv
    for reading!
    Try "trace errors" to inspect local variables after errors.
    printfile:
        open(filename,"r");

Seperti yang Anda lihat, sistem Jerman saya memakai titik koma sebagai pemisah dan koma
desimal. Anda dapat mengubahnya pada pengaturan sistem atau di Excel, tetapi hal itu tidak
perlu untuk membaca matriks ke EMT.


Cara termudah membaca ini ke Euler adalah readmatrix(). Semua koma diganti titik dengan
parameter &gt;comma. Untuk CSV berbahasa Inggris, cukup hilangkan parameter ini.


\>M=readmatrix("excel-data.csv",\>comma)


    Could not open the file
    excel-data.csv
    for reading!
    Try "trace errors" to inspect local variables after errors.
    readmatrix:
        if filename&lt;&gt;"" then open(filename,"r"); endif;

Mari kita plot ini.


\>plot2d(M'[1],M'[2:3],\>points,color=[red,green]'):


![images/TugasAplikom8Alvina25030630110-038.png](images/TugasAplikom8Alvina25030630110-038.png)

Ada cara yang lebih dasar untuk membaca data dari file. Anda dapat membuka file dan membaca
angka baris demi baris. Fungsi getvectorline() akan membaca angka dari satu baris data.
Secara default fungsi ini mengharapkan titik desimal, tetapi dapat juga memakai koma desimal
jika Anda memanggil setdecimaldot(",") sebelum memakai fungsi ini.


Fungsi berikut adalah contohnya. Fungsi ini akan berhenti pada akhir file atau baris kosong.


\>function myload (file) ...


    open(file);
    M=[];
    repeat
       until eof();
       v=getvectorline(3);
       if length(v)>0 then M=M_v; else break; endif;
    end;
    return M;
    close(file);
    endfunction
</pre>
\>myload(file)


      0.82212         0   0.82153         0   0.77712 
      0.84829         0   0.32378         0   0.65014 
      0.14823         0   0.32975         0   0.62619 

Kita juga dapat membaca semua angka dalam file tersebut dengan getvector().


\>open(file); v=getvector(10000); close(); redim(v[1:9],3,3)


      0.82212         0   0.82153 
            0   0.77712   0.84829 
            0   0.32378         0 

Jadi sangat mudah menyimpan vektor nilai, satu nilai pada setiap baris, dan membaca kembali
vektor tersebut.


\>v=random(1000); mean(v)


    0.50303

\>writematrix(v',file); mean(readmatrix(file)')


    0.50303

# Menggunakan Tabel

Tabel dapat dipakai untuk membaca atau menulis data numerik. Sebagai contoh, kita menulis
tabel dengan judul baris dan kolom ke sebuah file.


\>file="test.tab"; M=random(3,3);  ...  
\>   open(file,"w");  ...  
\>   writetable(M,separator=",",labc=["one","two","three"]);  ...  
\>   close(); ...  
\>   printfile(file)


    one,two,three
          0.09,      0.39,      0.86
          0.39,      0.86,      0.71
           0.2,      0.02,      0.83

Ini dapat diimpor ke Excel.


Untuk membaca file tersebut di EMT, kita memakai readtable().


\>{M,headings}=readtable(file,\>clabs); ...  
\>   writetable(M,labc=headings)


           one       two     three
          0.09      0.39      0.86
          0.39      0.86      0.71
           0.2      0.02      0.83

# Menganalisis Satu Baris

Kita bahkan dapat mengevaluasi setiap baris secara manual. Misalkan kita memiliki baris
dengan format berikut.


\>line="2020-11-03,Tue,1'114.05"


    2020-11-03,Tue,1'114.05

Pertama kita dapat menguraikan baris menjadi token.


\>vt=strtokens(line)


    2020-11-03
    Tue
    1'114.05

Kemudian kita dapat mengevaluasi setiap elemen baris dengan evaluasi yang sesuai.


\>day(vt[1]),  ...  
\>   indexof(["mon","tue","wed","thu","fri","sat","sun"],tolower(vt[2])),  ...  
\>   strrepl(vt[3],"'","")()


    7.3816e+05
    2
    1114

Dengan ekspresi reguler (regular expression), kita dapat mengekstrak hampir semua informasi
dari satu baris data.


Misalkan kita memiliki baris berikut dalam dokumen HTML.


\>line="<tr\><td\>1145.45</td\><td\>5.6</td\><td\>-4.5</td\><tr\>"


    &lt;tr&gt;&lt;td&gt;1145.45&lt;/td&gt;&lt;td&gt;5.6&lt;/td&gt;&lt;td&gt;-4.5&lt;/td&gt;&lt;tr&gt;

Untuk mengekstraknya, kita memakai ekspresi reguler yang mencari


* 
tanda kurung penutup &gt;,

* 
string apa saja yang tidak memuat tanda kurung, dengan sub-kecocokan "(...)",

* 
tanda kurung pembuka dan penutup dengan solusi terpendek,

* 
sekali lagi string apa saja yang tidak memuat tanda kurung,

* 
dan tanda kurung pembuka &lt;.


Ekspresi reguler agak sulit dipelajari tetapi sangat ampuh.


\>{pos,s,vt}=strxfind(line,"\>([^<\>]+)<.+?\>([^<\>]+)<");


Hasilnya adalah posisi kecocokan, string yang cocok, dan vektor string untuk sub-kecocokan.


\>for k=1:length(vt); vt[k](), end;


    1145.5
    5.6

Berikut fungsi yang membaca semua item numerik di antara &lt;td&gt; dan &lt;/td&gt;.


\>function readtd (line) ...


    v=[]; cp=0;
    repeat
       {pos,s,vt}=strxfind(line,"<td.*?>(.+?)</td>",cp);
       until pos==0;
       if length(vt)>0 then v=v|vt[1]; endif;
       cp=pos+strlen(s);
    end;
    return v;
    endfunction
</pre>
\>readtd(line+"<td\>non-numerical</td\>")


    1145.45
    5.6
    -4.5
    non-numerical

# Membaca dari Web

Situs web atau file dengan URL dapat dibuka di EMT dan dibaca baris demi baris.


Pada contoh ini, kita membaca versi terkini dari situs EMT. Kita memakai ekspresi reguler
untuk mencari "Version ..." pada sebuah judul.


\>function readversion () ...


    urlopen("http://www.euler-math-toolbox.de/Programs/Changes.html");
    repeat
      until urleof();
      s=urlgetline();
      k=strfind(s,"Version ",1);
      if k>0 then substring(s,k,strfind(s,"<",k)-1), break; endif;
    end;
    urlclose();
    endfunction
</pre>
\>readversion


    Version 2024-01-12

# Masukan dan Keluaran Variabel

Anda dapat menulis variabel dalam bentuk definisi Euler ke file atau ke baris perintah.


\>writevar(pi,"mypi");


    mypi = 3.141592653589793;

Sebagai percobaan, kita membuat file Euler di direktori kerja EMT.


\>file="test.e"; ...  
\>   writevar(random(2,2),"M",file); ...  
\>   printfile(file,3)


    M = [ ..
    0.5991820585590205, 0.7960280262224293;
    0.5167243983231363, 0.2996684599070898];

Sekarang kita dapat memuat file tersebut. File ini akan mendefinisikan matriks M.


\>load(file); show M,


    M = 
      0.59918   0.79603 
      0.51672   0.29967 

Omong-omong, jika writevar() dipakai pada suatu variabel, fungsi ini akan mencetak definisi
variabel dengan nama variabel tersebut.


\>writevar(M); writevar(inch$)


    M = [ ..
    0.5991820585590205, 0.7960280262224293;
    0.5167243983231363, 0.2996684599070898];
    inch$ = 0.0254;

Kita juga dapat membuka file baru atau menambahkan pada file yang sudah ada. Pada contoh ini
kita menambahkan pada file yang dibuat sebelumnya.


\>open(file,"a"); ...  
\>   writevar(random(2,2),"M1"); ...  
\>   writevar(random(3,1),"M2"); ...  
\>   close();

\>load(file); show M1; show M2;


    M1 = 
      0.30287   0.15372 
       0.7504   0.75401 
    M2 = 
      0.27213 
     0.053211 
      0.70249 

Untuk menghapus file, gunakan fileremove().


\>fileremove(file);


Vektor baris dalam file tidak memerlukan koma jika setiap angka berada pada baris baru. Mari
kita buat file seperti itu dengan menulis setiap baris satu per satu dengan writeln().


\>open(file,"w"); writeln("M = ["); ...  
\>   for i=1 to 5; writeln(""+random()); end; ...  
\>   writeln("];"); close(); ...  
\>   printfile(file)


    M = [
    0.344851384551
    0.0807510017715
    0.876519562911
    0.754157709472
    0.688392638934
    ];

\>load(file); M


    [0.34485,  0.080751,  0.87652,  0.75416,  0.68839]

# Analisis Data dari File-File Terlampir

Bagian ini menerapkan materi di atas pada file-file data yang disertakan bersama notebook:
GOOG.csv (harga saham), sample.csv (nilai 200 siswa), test.csv (1000 bilangan acak),
excel-data.csv (pertumbuhan eksponensial), dan table1.dat (umur mahasiswa dan orang tuanya).
File test.dat dan test.e hanya berisi bilangan acak hasil latihan membaca dan menulis berkas
pada bagian sebelumnya, sehingga tidak dianalisis lagi. Letakkan semua file data dalam folder
yang sama dengan notebook ini. Tekan ENTER pada setiap perintah untuk melihat hasilnya.


## Analisis 1. Return Mingguan Saham GOOG (GOOG.csv)

File GOOG.csv berisi harga saham Google mingguan (Date, Open, High, Low, Close, Adj Close,
Volume) dari 4 November 2019 sampai 2 November 2020. Dua baris terakhir (2 November 2020)
tidak lengkap, yaitu satu baris kosong dan satu baris minggu yang belum selesai, sehingga
hanya 52 minggu lengkap pertama yang dipakai. Kita memakai harga penutupan (Close).
Return mingguan didefinisikan sebagai r=(P_t - P_(t-1))/P_(t-1). Karena kolom tanggal
berupa teks, harga penutupan diketik langsung sebagai vektor di bawah ini (nilai persis
sama dengan kolom Close pada file).


\>C=[1311.37,1334.87,1295.34,1304.96,1340.62,1347.83,1349.59,1351.89,1360.66, ...  
\>   1429.73,1480.39,1466.71,1434.23,1479.23,1520.74,1485.11,1339.33,1298.41, ...  
\>   1219.73,1072.32,1110.71,1097.88,1211.45,1283.25,1279.31,1320.61,1388.37, ...  
\>   1373.19,1410.42,1428.92,1438.39,1413.18,1431.72,1359.90,1464.70,1541.74, ...  
\>   1515.55,1511.87,1482.96,1494.49,1507.73,1580.42,1644.41,1591.04,1520.72, ...  
\>   1459.99,1444.96,1458.42,1515.22,1573.01,1641.00,1621.01];

\>n=cols(C); r=differences(C)/C[1:n-1];

\>cols(r), mean(r)\*100, dev(r)\*100, median(r)\*100, min(r)\*100, max(r)\*100


    51
    0.49891
    4.0746
    0.66274
    -12.085
    10.344

Hasil yang diharapkan (dalam %): 51 return; rerata 0,499; simpangan baku 4,075; median 0,663;
minimum -12,085; maksimum 10,344.


\>plot2d(r\*100,distribution=10,style="\\/"); plot2d("qnormal(x,mean(r)\*100,dev(r)\*100)",add=1):


![images/TugasAplikom8Alvina25030630110-039.png](images/TugasAplikom8Alvina25030630110-039.png)

\>boxplot(r\*100):


![images/TugasAplikom8Alvina25030630110-040.png](images/TugasAplikom8Alvina25030630110-040.png)

\>skew(r)


    -0.5393

Kemencengan sekitar -0,539 (ekor kiri lebih panjang karena penurunan tajam pada Maret 2020).
Interval kepercayaan 95% untuk rerata return mingguan dan uji H0: rerata return = 0.


\>t=invtdis(0.975,cols(r)-1); (mean(r)+[-1,1]\*t\*dev(r)/sqrt(cols(r)))\*100


    [-0.64709,  1.6449]

\>ttest(mean(r),dev(r),cols(r),0)


    0.19303

Hasil yang diharapkan: interval [-0,647%; 1,645%] dan nilai-p sekitar 0,386.
Return tahunan (pendekatan) dan volatilitas tahunan:


\>mean(r)\*52\*100, dev(r)\*sqrt(52)\*100


    25.943
    29.382

Hasil yang diharapkan: sekitar 25,94% dan 29,38%.
Regresi linear harga terhadap nomor minggu dan plot harga:


\>p=polyfit(1:n,C,1), correl(1:n,C)


    [1278.2,  4.9878]
    0.58033

\>statplot(1:n,C,"b"); plot2d("evalpoly(x,p)",\>add,color=red,style="--"):


![images/TugasAplikom8Alvina25030630110-041.png](images/TugasAplikom8Alvina25030630110-041.png)

Hasil yang diharapkan: harga naik rata-rata 4,99 per minggu (intersep 1278,20) dengan r=0,580.


## Analisis 2. Nilai Membaca, Menulis, dan Matematika 200 Siswa (sample.csv)

File sample.csv memuat 200 siswa dengan peubah female (1 = perempuan, 0 = laki-laki), read
(nilai membaca), write (nilai menulis), math (nilai matematika), hon (1 = masuk kelompok
honors), dan femalexmath (hasil kali female dan math). Baris pertama berisi judul kolom.


\>{S,hd}=readtable("sample.csv",\>clabs); hd


    Could not open the file
    sample.csv
    for reading!
    Try "trace errors" to inspect local variables after errors.
    readtable:
        if filename!=none then open(filename,"r"); endif;

\>fm=S[,1]'; rd=S[,2]'; wr=S[,3]'; mt=S[,4]'; hon=S[,5]';


    S is not a variable!
    Error in:
    fm=S[,1]'; rd=S[,2]'; wr=S[,3]'; mt=S[,4]'; hon=S[,5]'; ...
            ^

\>mean(rd), mean(wr), mean(mt), dev(rd), dev(wr), dev(mt)


    Variable or function rd not found.
    Error in:
    mean(rd), mean(wr), mean(mt), dev(rd), dev(wr), dev(mt) ...
           ^

Hasil yang diharapkan: rerata 52,23; 52,775; 52,645 dan simpangan baku 10,253; 9,479; 9,368.
Bandingkan rerata nilai menulis siswa perempuan dan laki-laki dengan uji-t dua sampel
(variansi dianggap sama): t=(rerata1-rerata2)/(sp*sqrt(1/n1+1/n2)) dengan derajat bebas n1+n2-2.


\>wf=wr[nonzeros(fm==1)]; wm=wr[nonzeros(fm==0)];


    Variable fm not found!
    Error in:
    wf=wr[nonzeros(fm==1)]; wm=wr[nonzeros(fm==0)]; ...
                        ^

\>cols(wf), cols(wm), mean(wf), mean(wm), dev(wf), dev(wm)


    Variable or function wf not found.
    Error in:
    cols(wf), cols(wm), mean(wf), mean(wm), dev(wf), dev(wm) ...
           ^

\>n1=cols(wf); n2=cols(wm); sp=sqrt(((n1-1)\*dev(wf)^2+(n2-1)\*dev(wm)^2)/(n1+n2-2));


    Variable or function wf not found.
    Error in:
    n1=cols(wf); n2=cols(wm); sp=sqrt(((n1-1)*dev(wf)^2+(n2-1)*dev ...
              ^

\>tt=(mean(wf)-mean(wm))/(sp\*sqrt(1/n1+1/n2)), 2\*(1-tdis(abs(tt),n1+n2-2))


    Variable or function wf not found.
    Error in:
    tt=(mean(wf)-mean(wm))/(sp*sqrt(1/n1+1/n2)), 2*(1-tdis(abs(tt) ...
               ^

Hasil yang diharapkan: 109 perempuan dan 91 laki-laki; rerata 54,99 dan 50,12; t=3,734 dan
nilai-p sekitar 0,00025.
Korelasi antarnilai dan regresi nilai menulis terhadap nilai membaca:


\>correl(rd,wr), correl(rd,mt), correl(wr,mt)


    Variable or function rd not found.
    Error in:
    correl(rd,wr), correl(rd,mt), correl(wr,mt) ...
             ^

\>pr=polyfit(rd,wr,1), correl(rd,wr)^2


    Variable or function rd not found.
    Error in:
    pr=polyfit(rd,wr,1), correl(rd,wr)^2 ...
                 ^

\>plot2d(rd,wr,\>points,style="."); plot2d("evalpoly(x,pr)",\>add,color=red):


    Variable or function rd not found.
    Error in:
    plot2d(rd,wr,&gt;points,style="."); plot2d("evalpoly(x,pr)",&gt;add, ...
             ^

Hasil yang diharapkan: korelasi 0,597; 0,662; 0,617. Regresi: menulis = 23,96 + 0,552 x membaca
dengan R^2=0,356.
Tabel kontingensi jenis kelamin terhadap kelompok honors dan uji independensinya:


\>{xu1,xu2,ct}=getstatistics(fm,hon); ...  
\>   writetable(ct,labr=["laki-laki","perempuan"],labc=["bukan honors","honors"],wc=14)


    Variable or function fm not found.
    Error in:
    {xu1,xu2,ct}=getstatistics(fm,hon); writetable(ct,labr=["laki- ...
                                 ^

\>tabletest(ct)


    Variable or function ct not found.
    Error in:
    tabletest(ct) ...
                ^

Hasil yang diharapkan: laki-laki 74 dan 17, perempuan 77 dan 32; nilai-p sekitar 0,0804.


## Analisis 3. Uji Keseragaman 1000 Bilangan Acak (test.csv)

File test.csv berisi 1000 bilangan acak berdistribusi seragam pada [0,1], satu bilangan tiap
baris. Untuk distribusi seragam, rerata teoritis 0,5 dan simpangan baku 1/sqrt(12)=0,2887.
Kita juga menguji keseragaman dengan uji khi-kuadrat pada 10 selang yang sama lebar.


\>v=readmatrix("test.csv")'; cols(v), mean(v), dev(v), 1/sqrt(12)


    1000
    0.50303
    0.29288
    0.28868

\>t=count(v\*10,10)


    [110,  99,  88,  95,  101,  97,  99,  109,  94,  108]

\>chitest(t,dup(100,10)')


    0.8661

\>columnsplot(t,lab=1:10); ygrid(100,color=red):


![images/TugasAplikom8Alvina25030630110-042.png](images/TugasAplikom8Alvina25030630110-042.png)

Hasil yang diharapkan: rerata 0,5127; simpangan baku 0,2913; frekuensi tiap selang 97, 102,
83, 101, 100, 111, 93, 89, 107, 117; nilai-p khi-kuadrat sekitar 0,408. Karena nilai-p &gt; 0,05,
keseragaman tidak ditolak.


## Analisis 4. Pertumbuhan Eksponensial (excel-data.csv)

File excel-data.csv (format Eropa: pemisah titik koma dan koma desimal) berisi tiga kolom: waktu
t=0..10 dan dua deret nilai yang tumbuh dari 1000. Jika y=y0*exp(k*t), maka ln(y)=ln(y0)+k*t
linear terhadap t, sehingga laju k dapat diperoleh dengan regresi linear pada ln(y). Waktu
penggandaan adalah ln(2)/k.


\>M=readmatrix("excel-data.csv",\>comma); t=M[,1]'; y1=M[,2]'; y2=M[,3]';


    Could not open the file
    excel-data.csv
    for reading!
    Try "trace errors" to inspect local variables after errors.
    readmatrix:
        if filename&lt;&gt;"" then open(filename,"r"); endif;

\>p1=polyfit(t,log(y1),1), p2=polyfit(t,log(y2),1)


    Variable or function y1 not found.
    Error in:
    p1=polyfit(t,log(y1),1), p2=polyfit(t,log(y2),1) ...
                       ^

\>exp(p1[1]), exp(p2[1]), log(2)/p1[2], log(2)/p2[2]


    p1 is not a variable!
    Error in:
    exp(p1[1]), exp(p2[1]), log(2)/p1[2], log(2)/p2[2] ...
             ^

\>plot2d(t,y1,\>points,color=red); plot2d(t,y2,\>points,\>add,color=green); ...  
\>    plot2d("exp(p1[1]+p1[2]\*x)",\>add,color=red); plot2d("exp(p2[1]+p2[2]\*x)",\>add,color=green):


    Variable or function y1 not found.
    Error in:
    plot2d(t,y1,&gt;points,color=red); plot2d(t,y2,&gt;points,&gt;add,color ...
               ^

Hasil yang diharapkan: ln(y0)=6,9078 untuk kedua deret (y0=1000); laju k=0,05 dan 0,07
(pertumbuhan 5% dan 7% per periode secara kontinu); waktu penggandaan 13,86 dan 9,90.


## Analisis 5. Uji-t Berpasangan Umur Ayah dan Ibu (table1.dat)

Pada table1.dat, umur ayah dan ibu tiap mahasiswa adalah data berpasangan. Uji-t berpasangan
menguji H0: rerata selisih=0 memakai selisih d=umur ayah-umur ibu, dengan statistik
t=rerata(d)/(s_d/sqrt(n)) dan derajat bebas n-1.


\>{MS,hd}:=readtable("table1.dat",tok2:=["m","f"]); cs=MS[,4:5]'; d=cs[2]-cs[1];


    Could not open the file
    table1.dat
    for reading!
    Try "trace errors" to inspect local variables after errors.
    readtable:
        if filename!=none then open(filename,"r"); endif;

\>mean(d), dev(d), ttest(mean(d),dev(d),cols(d),0)


    20.022
    19.551
    0

Hasil yang diharapkan: rerata selisih 3,65 tahun; simpangan baku 2,870; nilai-p sekitar
0,000018. Karena nilai-p &lt; 0,05, H0 ditolak: ayah rata-rata lebih tua dari ibu secara signifikan.
* Soal-Soal dari Handbook of Mathematics (Bab 16: Statistika Matematika)


Bagian ini memuat soal dan contoh yang diambil dari buku Handbook of Mathematics, Bab 16
"Probability Theory and Mathematical Statistics", Subbab 16.3 (halaman 832-843), yang
diselesaikan ulang dengan EMT. Hasil di buku dipakai sebagai pembanding. Tekan ENTER pada
setiap perintah untuk melihat hasilnya.


## Soal 1. Tabel Frekuensi dan Parameter Statistik (Handbook 16.3.2, Tabel 16.3)

Dalam suatu penelitian dilakukan n=125 pengukuran dengan hasil antara 50 sampai 270.
Data dibagi menjadi k=11 kelas dengan lebar h=20. Frekuensi kelas hj, frekuensi relatif
hj/n (%), dan frekuensi kumulatif Fj (%) dihitung dengan rumus (16.125). Rerata dari data
berkelompok memakai (16.126b) dan variansi memakai (16.127b), dengan titik tengah kelas
sebagai wakil kelas. Batas atas kelas adalah 70, 90, ..., 270 dan titik tengahnya 60, 80, ...,
260.


\>bts=70:20:270; h=[1,1,2,9,15,22,30,27,9,6,3]; n=sum(h); u=bts-10;

\>rel=h/n\*100; kum=cumsum(rel);

\>writetable(bts'|h'|rel'|kum',labc=["Batas atas","hi","hi/n (%)","Fi (%)"],dc=1,wc=11)


     Batas atas         hi   hi/n (%)     Fi (%)
             70          1        0.8        0.8
             90          1        0.8        1.6
            110          2        1.6        3.2
            130          9        7.2       10.4
            150         15         12       22.4
            170         22       17.6         40
            190         30         24         64
            210         27       21.6       85.6
            230          9        7.2       92.8
            250          6        4.8       97.6
            270          3        2.4        100

Hasil di buku: frekuensi relatif 0,8; 0,8; 1,6; 7,2; 12,0; 17,6; 24,0; 21,6; 7,2; 4,8; 2,4 dan
frekuensi kumulatif 0,8; 1,6; 3,2; 10,4; 22,4; 40,0; 64,0; 85,6; 92,8; 97,6; 100,0.


\>m=sum(h\*u)/n, s2=sum(h\*(u-m)^2)/(n-1), sqrt(s2)


    176.32
    1344.4
    36.666

Hasil yang diharapkan: rerata 176,32 (sama dengan buku), variansi 1344,41, dan simpangan
baku 36,67. Catatan: pada contoh uji khi-kuadrat, buku menuliskan "s^2 = 36,70" padahal nilai
36,70 itu adalah simpangan baku s (sesuai dengan perhitungan di atas, 36,67, dibulatkan di buku).


\>columnsplot(rel,lab=u); plot2d(1:11,kum,\>points,\>add,color=red):


![images/TugasAplikom8Alvina25030630110-043.png](images/TugasAplikom8Alvina25030630110-043.png)

## Soal 2. Uji Khi-Kuadrat Kecocokan terhadap Distribusi Normal (Handbook 16.3.3.1, Tabel 16.4)

Hipotesis H0: data pada Soal 1 berasal dari populasi berdistribusi normal. Peluang kelas ke-j
adalah pj=F(xi_j)-F(xi_(j-1)) dengan F fungsi distribusi normal (16.132a,b). Statistik uji
chi^2_S = jumlah (hj-n pj)^2/(n pj) (16.132c). Syarat n pj &gt;= 5 mengharuskan kelas-kelas
digabung menjadi k*=7 kelas. Karena dua parameter (rerata dan variansi) ditaksir dari sampel,
derajat bebasnya adalah k*-1-2=4. H0 diterima jika chi^2_S &lt; chi^2 kritis (16.132d).


\>mu=176.32; sg=36.70; F=normaldis(bts,mu,sg); p=differences(0|F); E=n\*p;

\>hg=[sum(h[1:4]),h[5],h[6],h[7],h[8],h[9],sum(h[10:11])];

\>Eg=[sum(E[1:4]),E[5],E[6],E[7],E[8],E[9],sum(E[10:11])];

\>writetable(hg\_Eg,labr=["hj","n pj"],dc=3,wc=9)


           hj       13       15       22       30       27        9        9
         n pj   12.931   16.648   24.375   26.712    21.91   13.451    8.304

\>chi2=sum((hg-Eg)^2/Eg), invchidis(0.95,4), 1-chidis(chi2,4)


    3.5131
    9.4877
    0.47589

Hasil yang diharapkan: chi^2_S=3,513 (buku: 3,4486 karena pembulatan tabel), nilai kritis
chi^2_(0,05;4)=9,488 (buku: 9,5), dan nilai-p=0,476. Karena 3,513 &lt; 9,488 (nilai-p &gt; 0,05),
tidak ada pertentangan terhadap anggapan bahwa sampel berasal dari populasi normal.


## Soal 3. Interval Kepercayaan untuk Rerata dengan Variansi Tak Diketahui (Handbook 16.3.3.3)

Sampel berisi 6 nilai pengukuran: 0,842; 0,846; 0,835; 0,839; 0,843; 0,838. Tentukan simpangan
maksimum rerata sampel dari nilai harapan untuk tingkat signifikansi 5% dan 1%. Batas
kepercayaan adalah rerata +/- t(alpha/2; n-1) * s/sqrt(n) (16.140).


\>x=[0.842,0.846,0.835,0.839,0.843,0.838]; n=cols(x); mean(x), dev(x)


    0.8405
    0.003937

\>t1=invtdis(0.975,n-1), t1\*dev(x)/sqrt(n)


    2.5706
    0.0041316

\>t2=invtdis(0.995,n-1), t2\*dev(x)/sqrt(n)


    4.0321
    0.0064808

Hasil yang diharapkan: rerata 0,8405 dan s=0,003937. Untuk alpha=5%: t=2,571 (buku: 2,57)
dan simpangan maksimum 0,0041 (buku: 0,0042 karena pembulatan). Untuk alpha=1%: t=4,032
(buku: 4,03) dan simpangan maksimum 0,0065.


## Soal 4. Interval Kepercayaan untuk Variansi (Handbook 16.3.3.4)

Untuk data Soal 3 dan alpha=5%, gunakan (16.144): (n-1)s^2/chi^2(alpha/2) &lt;= sigma^2 &lt;=
(n-1)s^2/chi^2(1-alpha/2), dengan chi^2 kuantil berderajat bebas n-1=5.


\>ka=invchidis(0.025,n-1), kb=invchidis(0.975,n-1)


    0.83121
    12.833

\>batas=[sqrt((n-1)/kb), sqrt((n-1)/ka)]


    [0.62421,  2.4526]

Hasil yang diharapkan: chi^2 bawah 0,831 dan atas 12,83, sehingga 0,624 s &lt;= sigma &lt;= 2,453 s
(buku: 0,625 s dan 2,453 s). Dengan s=0,003937 maka sigma berada kira-kira di antara 0,00246
dan 0,00966. Interval ini cukup lebar karena sampelnya kecil.


\>batas\*dev(x)


    [0.0024575,  0.009656]

## Soal 5. Peluang Rerata Sampel Mendekati Rerata Populasi (Handbook 16.3.3.2, Tabel 16.5)

Jika populasi normal, rerata sampel berdistribusi normal dengan variansi sigma^2/n, sehingga
P(|rerata sampel - mu| &lt;= sigma/2) = 2 Phi(sqrt(n)/2) - 1 (16.133). Hitung untuk n=1, 4, 16,
25, 49.


\>nn=[1,4,16,25,49]; writetable((2\*normaldis(sqrt(nn)/2)-1)\*100,labc=nn,dc=2,wc=8)


           1       4      16      25      49
       38.29   68.27   95.45   98.76   99.95

Hasil yang diharapkan (dalam %): 38,29; 68,27; 95,45; 98,76; 99,95. Semakin besar n, semakin
besar peluang bahwa rerata sampel dekat dengan mu. (Pada tabel buku, nilai n=49 tertulis 99,96,
sedangkan teks di sebelahnya menyebut 99,95; hasil perhitungan adalah 99,95.)


## Soal 6. Regresi Linear Dua Peubah Bebas (Handbook 16.3.4.3)

Dari sampel dengan x1=5,3,5,3; x2=0,5; 0,5; 0,3; 0,3; dan f=1,5; 3,5; 6,2; 3,2, tentukan
koefisien fungsi regresi f(x1,x2)=a0+a1 x1+a2 x2. Dengan metode kuadrat terkecil diperoleh
sistem persamaan normal G^T G a = G^T f (16.163e), dengan G matriks yang kolomnya 1, x1, x2.


\>G=[1,5,0.5;1,3,0.5;1,5,0.3;1,3,0.3]; f=[1.5;3.5;6.2;3.2];

\>G'.G, G'.f


            4        16       1.6 
           16        68       6.4 
          1.6       6.4      0.68 
         14.4 
         58.6 
         5.32 

\>a=(G'.G)\\(G'.f)


            7 
         0.25 
          -11 

Hasil yang diharapkan: G^T G=[4,16,1.6; 16,68,6.4; 1.6,6.4,0.68], G^T f=[14.4; 58.6; 5.32]
dan a0=7,0; a1=0,25; a2=-11 (sama dengan hasil pada buku). Jadi f=7+0,25 x1-11 x2.


\>G.a


         2.75 
         2.25 
         4.95 
         4.45 

Nilai f hasil model (G.a) dapat dibandingkan dengan data f untuk melihat galatnya.


