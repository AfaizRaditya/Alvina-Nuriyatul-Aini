# Visualisasi dan Perhitungan Geometri dengan EMT
NAMA: ALVINA NURIYATUL AINI


NIM: 25030630110


## Uraian Materi: Geometri Analitik pada Bidang

Geometri analitik mewakili objek geometri dengan bilangan dan
persamaan. Sebuah titik dinyatakan oleh pasangan koordinat [x,y];
sebuah garis dinyatakan oleh persamaan ax+by=c, yang di EMT disimpan
sebagai vektor [a,b,c]; sebuah lingkaran dengan pusat (p,q) dan
jari-jari r dinyatakan oleh persamaan berikut (di EMT disimpan sebagai
[p,q,r]).


Jarak dua titik A(x_1,y_1) dan B(x_2,y_2) adalah
d(A,B)=sqrt((x_2-x_1)^2+(y_2-y_1)^2). Jarak titik (x_0,y_0) ke garis
ax+by=c adalah |a x_0+b y_0-c| / sqrt(a^2+b^2). Dua garis tegak lurus
jika hasil kali gradiennya -1. Semua perhitungan ini dibungkus dalam
fungsi-fungsi pada file geometry.e, baik untuk perhitungan numerik
(Euler) maupun simbolik (Maxima).


Cara membaca notebook ini: baris yang diawali tanda "&gt;" adalah
perintah Euler. Tekan ENTER pada baris perintah untuk menjalankannya
dan melihat hasilnya. Perintah yang berakhiran tanda titik dua ":"
akan menampilkan gambar. Perintah yang diawali "&amp;" atau "$"
menggunakan Maxima (simbolik); "$" menampilkan hasil dalam bentuk
rumus.


Euler menyediakan beberapa fungsi untuk melakukan visualisasi dan
perhitungan geometri, baik secara numerik maupun analitik (seperti
biasanya tentunya, menggunakan Maxima). Fungsi-fungsi untuk
visualisasi dan perhitungan geometri tersebut disimpan di dalam file
program "geometry.e", sehingga file tersebut harus dipanggil sebelum
menggunakan fungsi-fungsi atau perintah-perintah untuk geometri.


\>load geometry


    Numerical and symbolic geometry.

## Fungsi-fungsi Geometri

Fungsi-fungsi untuk Menggambar Objek Geometri:


defaultd:=textheight()*1.5: nilai asli untuk parameter d


setPlotrange(x1,x2,y1,y2): menentukan rentang x dan y pada bidang
koordinat


setPlotRange(r): pusat bidang koordinat (0,0) dan batas-batas sumbu-x
dan y adalah -r sd r


plotPoint (P, "P"): menggambar titik P dan diberi label "P"


plotSegment (A,B, "AB", d): menggambar ruas garis AB, diberi label
"AB" sejauh d


plotLine (g, "g", d): menggambar garis g diberi label "g" sejauh d


plotCircle (c,"c",v,d): Menggambar lingkaran c dan diberi label "c"


plotLabel (label, P, V, d): menuliskan label pada posisi P


Fungsi-fungsi Geometri Analitik (numerik maupun simbolik):


turn(v, phi): memutar vektor v sejauh phi


turnLeft(v):   memutar vektor v ke kiri


turnRight(v):  memutar vektor v ke kanan


normalize(v): normal vektor v


crossProduct(v, w): hasil kali silang vektor v dan w.


lineThrough(A, B): garis melalui A dan B, hasilnya [a,b,c] sdh.
ax+by=c.


lineWithDirection(A,v): garis melalui A searah vektor v


getLineDirection(g): vektor arah (gradien) garis g


getNormal(g): vektor normal (tegak lurus) garis g


getPointOnLine(g):  titik pada garis g


perpendicular(A, g):  garis melalui A tegak lurus garis g


parallel (A, g):  garis melalui A sejajar garis g


lineIntersection(g, h):  titik potong garis g dan h


projectToLine(A, g):   proyeksi titik A pada garis g


distance(A, B):  jarak titik A dan B


distanceSquared(A, B):  kuadrat jarak A dan B


quadrance(A, B): kuadrat jarak A dan B


areaTriangle(A, B, C):  luas segitiga ABC


computeAngle(A, B, C):   besar sudut &lt;ABC


angleBisector(A, B, C): garis bagi sudut &lt;ABC


circleWithCenter (A, r): lingkaran dengan pusat A dan jari-jari r


getCircleCenter(c):  pusat lingkaran c


getCircleRadius(c):  jari-jari lingkaran c


circleThrough(A,B,C):  lingkaran melalui A, B, C


middlePerpendicular(A, B): garis sumbu ruas garis AB (tegak lurus AB
di titik tengahnya)


lineCircleIntersections(g, c): titik potong garis g dan lingkaran c


circleCircleIntersections (c1, c2):  titik potong lingkaran c1 dan c2


planeThrough(A, B, C):  bidang melalui titik A, B, C


Fungsi-fungsi Khusus Untuk Geometri Simbolik:


getLineEquation (g,x,y): persamaan garis g dinyatakan dalam x dan y


getHesseForm (g,x,y,A): bentuk Hesse garis g dinyatakan dalam x dan y
dengan titik A pada sisi positif (kanan/atas) garis


quad(A,B): kuadrat jarak AB


spread(a,b,c): Spread segitiga dengan panjang sisi-sisi a,b,c, yakni
sin(alpha)^2 dengan alpha sudut yang menghadap sisi a.


crosslaw(a,b,c,sa): persamaan 3 quads dan 1 spread pada segitiga
dengan panjang sisi a, b, c.


triplespread(sa,sb,sc): persamaan 3 spread sa,sb,sc yang membentuk
suatu segitiga


doublespread(sa): Spread sudut rangkap 2*phi, dengan sa=sin(phi)^2
adalah spread sudut phi.


## Contoh 1: Luas, Lingkaran Luar, Lingkaran Dalam Segitiga

Untuk menggambar objek-objek geometri, langkah pertama adalah
menentukan rentang sumbu-sumbu koordinat. Semua objek geometri akan
digambar pada satu bidang koordinat, sampai didefinisikan bidang
koordinat yang baru.


\>setPlotRange(-0.5,2.5,-0.5,2.5); // mendefinisikan bidang koordinat baru 


Sekarang tentukan tiga titik, lalu gambar titik-titik tersebut.


\>A=[1,0]; plotPoint(A,"A"); // definisi dan gambar tiga titik

\>B=[0,1]; plotPoint(B,"B");

\>C=[2,2]; plotPoint(C,"C");


Kemudian gambar tiga ruas garis (sisi-sisi segitiga).


\>plotSegment(A,B,"c"); // c=AB

\>plotSegment(B,C,"a"); // a=BC

\>plotSegment(A,C,"b"); // b=AC


Fungsi-fungsi geometri mencakup fungsi untuk membuat garis dan lingkaran. Format untuk garis
adalah [a,b,c], yang menyatakan garis dengan persamaan ax+by=c.


\>lineThrough(B,C) // garis yang melalui B dan C


    [-1,  2,  2]

Hitung garis yang melalui A dan tegak lurus BC.


\>h=perpendicular(A,lineThrough(B,C)); // garis h tegak lurus BC melalui A


Kemudian hitung titik potongnya dengan BC.


\>D=lineIntersection(h,lineThrough(B,C)); // D adalah titik potong h dan BC


Gambar hasilnya.


\>plotPoint(D,value=1); // koordinat D ditampilkan

\>aspect(1); plotSegment(A,D): // tampilkan semua gambar hasil plot...()


![images/TugasAplikom7Alvina25030630110-001.png](images/TugasAplikom7Alvina25030630110-001.png)

Hitung luas ABC:


\>norm(A-D)\*norm(B-C)/2 // AD=norm(A-D), BC=norm(B-C)


    1.5

Bandingkan dengan rumus determinan.


\>areaTriangle(A,B,C) // hitung luas segitiga langsung dengan fungsi


    1.5

Cara lain menghitung luas segitiga ABC:


\>distance(A,D)\*distance(B,C)/2


    1.5

Besar sudut di C.


\>degprint(computeAngle(B,C,A))


    36°52'11.63''

Sekarang gambar lingkaran luar segitiga.


\>c=circleThrough(A,B,C); // lingkaran luar segitiga ABC

\>R=getCircleRadius(c); // jari2 lingkaran luar 

\>O=getCircleCenter(c); // titik pusat lingkaran c 

\>plotPoint(O,"O"); // gambar titik "O"

\>plotCircle(c,"Lingkaran luar segitiga ABC"):


![images/TugasAplikom7Alvina25030630110-002.png](images/TugasAplikom7Alvina25030630110-002.png)

Tampilkan koordinat titik pusat dan jari-jari lingkaran luar.


\>O, R


    [1.16667,  1.16667]
    1.17851130198

Sekarang akan digambar lingkaran dalam segitiga ABC. Titik pusat lingkaran dalam adalah
titik potong garis-garis bagi sudut.


\>l=angleBisector(A,C,B); // garis bagi <ACB

\>g=angleBisector(C,A,B); // garis bagi <CAB

\>P=lineIntersection(l,g) // titik potong kedua garis bagi sudut


    [0.86038,  0.86038]

Tambahkan semuanya ke dalam gambar.


\>color(5); plotLine(l); plotLine(g); color(1); // gambar kedua garis bagi sudut

\>plotPoint(P,"P"); // gambar titik potongnya

\>r=norm(P-projectToLine(P,lineThrough(A,B))) // jari-jari lingkaran dalam


    0.509653732104

\>plotCircle(circleWithCenter(P,r),"Lingkaran dalam segitiga ABC"): // gambar lingkaran dalam


![images/TugasAplikom7Alvina25030630110-003.png](images/TugasAplikom7Alvina25030630110-003.png)

## Latihan

1. Tentukan ketiga titik singgung lingkaran dalam dengan sisi-sisi
segitiga ABC.


2. Gambar segitiga dengan titik-titik sudut ketiga titik singgung
tersebut. Merupakan segitiga apakah itu?


3. Hitung luas segitiga tersebut.


4. Tunjukkan bahwa garis bagi sudut yang ke tiga juga melalui titik
pusat lingkaran dalam.


5. Gambar jari-jari lingkaran dalam.


6. Hitung luas lingkaran luar dan luas lingkaran dalam segitiga ABC.
Adakah hubungan antara luas kedua lingkaran tersebut dengan luas
segitiga ABC?


## Penyelesaian Latihan Contoh 1

Soal-soal berikut dikerjakan melanjutkan perintah-perintah di atas
(titik A, B, C, titik P pusat lingkaran dalam, r jari-jari lingkaran
dalam, O pusat dan R jari-jari lingkaran luar masih tersimpan di
Euler).


Latihan 1. Titik singgung lingkaran dalam dengan sisi-sisi adalah
proyeksi (kaki garis tegak lurus) pusat lingkaran dalam P pada
masing-masing sisi.


\>Tab=projectToLine(P,lineThrough(A,B)); // titik singgung pada sisi AB

\>Tbc=projectToLine(P,lineThrough(B,C)); // titik singgung pada sisi BC

\>Tca=projectToLine(P,lineThrough(C,A)); // titik singgung pada sisi CA

\>Tab, Tbc, Tca


    [0.5,  0.5]
    [0.632456,  1.31623]
    [1.31623,  0.632456]

\>plotPoint(Tab,"Tab"); plotPoint(Tbc,"Tbc"); plotPoint(Tca,"Tca");


Latihan 2. Segitiga dengan titik-titik sudut ketiga titik singgung (disebut segitiga
singgung atau contact triangle) digambar dengan tiga ruas garis. Panjang sisi-sisinya
dihitung untuk menentukan jenis segitiganya.


\>color(3); plotSegment(Tab,Tbc,""); plotSegment(Tbc,Tca,""); plotSegment(Tca,Tab,""); color(1);

\>distance(Tab,Tbc), distance(Tbc,Tca), distance(Tca,Tab)


    0.826905214631
    0.966999966873
    0.826905214631

Dua sisi sama panjang (0,8269) dan sisi ketiga berbeda (0,9670), sehingga segitiga singgung
adalah segitiga sama kaki dengan titik puncak Tab. Hal ini wajar: segitiga ABC sendiri sama
kaki (a=b=akar 5), sehingga gambarnya simetris terhadap garis y=x.


Latihan 3. Luas segitiga singgung. Fungsi areaTriangle dapat bernilai negatif bergantung
pada urutan titik, sehingga dipakai nilai mutlak. Hasilnya dibandingkan dengan rumus luas
segitiga singgung = r*L/(2R).


\>Lsinggung=abs(areaTriangle(Tab,Tbc,Tca))


    0.324341649025

\>r\*areaTriangle(A,B,C)/(2\*R) // rumus: r\*L/(2R)


    0.324341649025

Latihan 4. Garis bagi sudut yang ketiga (di titik B) juga melalui P. Ditunjukkan dengan
menghitung jarak P ke garis bagi tersebut; hasilnya 0 (selain galat pembulatan sekitar
1e-16).


\>m=angleBisector(A,B,C); // garis bagi <ABC

\>color(5); plotLine(m); color(1);

\>distance(P,projectToLine(P,m)) // jarak P ke garis bagi ketiga


    0

Latihan 5. Jari-jari lingkaran dalam digambar sebagai ruas garis dari P ke ketiga titik
singgung.


\>color(4); plotSegment(P,Tab,"r"); plotSegment(P,Tbc,""); plotSegment(P,Tca,""); color(1);

\>distance(P,Tab), distance(P,Tbc), distance(P,Tca), r // keempatnya sama


    0.509653732104
    0.509653732104
    0.509653732104
    0.509653732104

Latihan 6. Luas lingkaran luar dan lingkaran dalam, serta hubungannya dengan luas segitiga.


\>Lluar=pi\*R^2, Ldalam=pi\*r^2


    4.36332312999
    0.81601903655

\>Lluar/Ldalam, (R/r)^2 // perbandingan luas = kuadrat perbandingan jari-jari


    5.34708497541
    5.34708497541

\>s=(distance(A,B)+distance(B,C)+distance(C,A))/2; // setengah keliling

\>r\*s, areaTriangle(A,B,C) // luas segitiga = r\*s


    1.5
    1.5

\>distance(A,B)\*distance(B,C)\*distance(C,A)/(4\*R) // luas segitiga = abc/(4R)


    1.5

\>distance(O,P)^2, R^2-2\*R\*r // rumus Euler: OP^2 = R^2-2Rr


    0.187623522129
    0.187623522129

Jadi tidak ada konstanta yang menghubungkan luas kedua lingkaran
dengan luas segitiga secara langsung, tetapi ada hubungan yang pasti:
L = r*s = abc/(4R), perbandingan luas lingkaran luar : dalam adalah
(R/r)^2 = 5,347, dan berlaku rumus Euler OP^2 = R^2 - 2Rr. Karena OP^2
&gt;= 0 maka R &gt;= 2r, sehingga luas lingkaran luar selalu paling sedikit
4 kali luas lingkaran dalam (sama persis hanya untuk segitiga sama
sisi). Di sini 5,347 &gt; 4, sesuai teori.


## Penjelasan Hasil Contoh 1

Luas segitiga ABC adalah 1,5 satuan luas, baik dihitung dengan
setengah alas kali tinggi (AD*BC/2), dengan fungsi areaTriangle
(determinan), maupun dengan distance. Sudut di C sebesar 36°52'11,63",
pusat lingkaran luar O=(7/6, 7/6) dengan jari-jari R=1,1785, serta
pusat lingkaran dalam P=(0,8604; 0,8604) dengan jari-jari r=0,5097.
Titik O dan P terletak pada garis y=x karena segitiga ABC sama kaki
(CA=CB).


# Contoh 2: Geometri Simbolik

Kita dapat menghitung geometri secara eksak dan simbolik menggunakan
Maxima.


File geometry.e menyediakan fungsi-fungsi yang sama (dan lebih banyak
lagi) di dalam Maxima. Namun, sekarang kita dapat melakukan
perhitungan simbolik.


\>A &= [1,0]; B &= [0,1]; C &= [2,2]; // menentukan tiga titik A, B, C


Fungsi-fungsi untuk garis dan lingkaran bekerja seperti fungsi-fungsi Euler, tetapi
menghasilkan perhitungan simbolik.


\>c &= lineThrough(B,C) // c=BC


    
                                 [- 1, 2, 2]
    

Persamaan suatu garis dapat diperoleh dengan mudah.


\>$getLineEquation(c,x,y), $solve(%,y) | expand // persamaan garis c


$$2\,y-x=2$$$$\left[ y=\frac{x}{2}+1 \right] $$\>$getLineEquation(lineThrough([x1,y1],[x2,y2]),x,y), $solve(%,y) // persamaan garis melalui(x1, y1) dan (x2, y2)


$$x\,\left({\it y_1}-{\it y_2}\right)+\left({\it x_2}-{\it x_1}
 \right)\,y={\it x_1}\,\left({\it y_1}-{\it y_2}\right)+\left(
 {\it x_2}-{\it x_1}\right)\,{\it y_1}$$$$\left[ y=\frac{-\left({\it x_1}-x\right)\,{\it y_2}-\left(x-
 {\it x_2}\right)\,{\it y_1}}{{\it x_2}-{\it x_1}} \right] $$\>$getLineEquation(lineThrough(A,[x1,y1]),x,y) // persamaan garis melalui A dan (x1, y1)


$$\left({\it x_1}-1\right)\,y-x\,{\it y_1}=-{\it y_1}$$\>h &= perpendicular(A,lineThrough(B,C)) // h melalui A tegak lurus BC


    
                                  [2, 1, 2]
    

\>Q &= lineIntersection(c,h) // Q titik potong garis c=BC dan h


    
                                     2  6
                                    [-, -]
                                     5  5
    

\>$projectToLine(A,lineThrough(B,C)) // proyeksi A pada BC


$$\left[ \frac{2}{5} , \frac{6}{5} \right] $$\>$distance(A,Q) // jarak AQ


$$\frac{3}{\sqrt{5}}$$\>cc &= circleThrough(A,B,C); $cc // (titik pusat dan jari-jari) lingkaran melalui A, B, C


$$\left[ \frac{7}{6} , \frac{7}{6} , \frac{5}{3\,\sqrt{2}} \right] $$\>r&=getCircleRadius(cc); $r , $float(r) // tampilkan nilai jari-jari


$$\frac{5}{3\,\sqrt{2}}$$$$1.178511301977579$$\>$computeAngle(A,C,B) // nilai <ACB


$$\arccos \left(\frac{4}{5}\right)$$\>$solve(getLineEquation(angleBisector(A,C,B),x,y),y)[1] // persamaan garis bagi <ACB


$$y=x$$\>P &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A)); $P // titik potong 2 garis bagi sudut


$$\left[ \frac{\sqrt{2}\,\sqrt{5}+2}{6} , \frac{\sqrt{2}\,\sqrt{5}+2
 }{6} \right] $$\>P() // hasilnya sama dengan perhitungan sebelumnya


    [0.86038,  0.86038]

## Perpotongan Garis dan Lingkaran

Tentu saja, kita juga dapat memotongkan garis dengan lingkaran, dan
lingkaran dengan lingkaran.


\>A &:= [1,0]; c=circleWithCenter(A,4);

\>B &:= [1,2]; C &:= [2,1]; l=lineThrough(B,C);

\>setPlotRange(5); plotCircle(c); plotLine(l);


Perpotongan garis dengan lingkaran menghasilkan dua titik dan banyaknya titik potong.


\>{P1,P2,f}=lineCircleIntersections(l,c);

\>P1, P2, f


    [4.64575,  -1.64575]
    [-0.645751,  3.64575]
    2

\>plotPoint(P1); plotPoint(P2):


![images/TugasAplikom7Alvina25030630110-017.png](images/TugasAplikom7Alvina25030630110-017.png)

Hal yang sama dalam Maxima.


\>c &= circleWithCenter(A,4) // lingkaran dengan pusat A jari-jari 4


    
                                  [1, 0, 4]
    

\>l &= lineThrough(B,C) // garis l melalui B dan C


    
                                  [1, 1, 3]
    

\>$lineCircleIntersections(l,c) | radcan, // titik potong lingkaran c dan garis l


$$\left[ \left[ \sqrt{7}+2 , 1-\sqrt{7} \right]  , \left[ 2-\sqrt{7}
  , \sqrt{7}+1 \right]  \right] $$Akan ditunjukkan bahwa sudut-sudut keliling yang menghadap busur yang sama adalah sama
besar.


\>C=A+normalize([-2,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2))


    69°17'42.68''

\>C=A+normalize([-4,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2))


    69°17'42.68''

\>insimg;


![images/TugasAplikom7Alvina25030630110-019.png](images/TugasAplikom7Alvina25030630110-019.png)

## Garis Sumbu

Berikut adalah langkah-langkah menggambar garis sumbu ruas garis AB:


1. Gambar lingkaran dengan pusat A melalui B.


2. Gambar lingkaran dengan pusat B melalui A.


3. Tarik garis melalui kedua titik potong kedua lingkaran tersebut. Garis ini merupakan
garis sumbu (melalui titik tengah dan tegak lurus) AB.


\>A=[2,2]; B=[-1,-2];

\>c1=circleWithCenter(A,distance(A,B));

\>c2=circleWithCenter(B,distance(A,B));

\>{P1,P2,f}=circleCircleIntersections(c1,c2);

\>l=lineThrough(P1,P2);

\>setPlotRange(5); plotCircle(c1); plotCircle(c2);

\>plotPoint(A); plotPoint(B); plotSegment(A,B); plotLine(l):


![images/TugasAplikom7Alvina25030630110-020.png](images/TugasAplikom7Alvina25030630110-020.png)

Selanjutnya, kita lakukan hal yang sama dalam Maxima dengan koordinat umum.


\>A &= [a1,a2]; B &= [b1,b2];

\>c1 &= circleWithCenter(A,distance(A,B));

\>c2 &= circleWithCenter(B,distance(A,B));

\>P &= circleCircleIntersections(c1,c2); P1 &= P[1]; P2 &= P[2];


Persamaan titik-titik potongnya cukup rumit. Tetapi kita dapat menyederhanakannya jika
diselesaikan untuk y.


\>g &= getLineEquation(lineThrough(P1,P2),x,y);

\>$solve(g,y)


$$\left[ y=\frac{-\left(2\,{\it b_1}-2\,{\it a_1}\right)\,x+{\it b_2}
 ^2+{\it b_1}^2-{\it a_2}^2-{\it a_1}^2}{2\,{\it b_2}-2\,{\it a_2}}
  \right] $$Ini memang sama dengan garis sumbu yang dihitung dengan fungsi middlePerpendicular, yang
cara perhitungannya sama sekali berbeda.


\>$solve(getLineEquation(middlePerpendicular(A,B),x,y),y)


$$\left[ y=\frac{-\left(2\,{\it b_1}-2\,{\it a_1}\right)\,x+{\it b_2}
 ^2+{\it b_1}^2-{\it a_2}^2-{\it a_1}^2}{2\,{\it b_2}-2\,{\it a_2}}
  \right] $$\>h &=getLineEquation(lineThrough(A,B),x,y);

\>$solve(h,y)


$$\left[ y=\frac{\left({\it b_2}-{\it a_2}\right)\,x-{\it a_1}\,
 {\it b_2}+{\it a_2}\,{\it b_1}}{{\it b_1}-{\it a_1}} \right] $$Perhatikan hasil kali gradien garis g dan h adalah:


Artinya kedua garis tegak lurus.


## Penjelasan Hasil Contoh 2

Dengan awalan "&amp;" dan "$", fungsi-fungsi geometri bekerja secara
simbolik sehingga hasilnya eksak (pecahan dan akar), misalnya garis
BC: -x+2y=2 atau y=x/2+1, kaki garis tegak lurus Q=(2/5, 6/5), jarak
AQ=3/akar(5), dan jari-jari lingkaran luar 5/(3 akar 2)=1,1785. Selain
itu, dengan koordinat umum A=(a1,a2), B=(b1,b2) terbukti secara
aljabar bahwa garis yang melalui kedua titik potong dua lingkaran
(garis sumbu) sama dengan garis sumbu AB, dan hasil kali gradien garis
AB dan garis sumbunya -1 sehingga keduanya tegak lurus. Pada percobaan
sudut keliling, sudut P1-C-P2 selalu 69°17'42,68" untuk titik C mana
pun pada busur yang sama, sesuai teorema sudut keliling.


# Contoh 3: Rumus Heron

## Uraian Materi

Rumus Heron menghitung luas segitiga hanya dari panjang ketiga
sisinya. Dengan C(0,0), B(a,0), A(x,y), tinggi segitiga dari A adalah
y, sehingga L = a*y/2. Nilai y diperoleh dari sistem x^2+y^2=b^2 dan
(x-a)^2+y^2=c^2. Maxima menyelesaikan sistem ini dan menghasilkan
rumus Heron. Himpunan titik A dengan b+c=d (konstan) berupa ellips
dengan fokus B dan C, dan luas segitiga maksimum terjadi ketika
segitiga sama kaki (b=c) pada puncak ellips; bila keliling a+b+c=d
dijaga tetap, luas maksimum dicapai oleh segitiga sama sisi.


Rumus Heron menyatakan bahwa luas segitiga dengan panjang sisi-sisi a,
b dan c adalah:


atau bisa ditulis dalam bentuk lain:


Untuk membuktikan hal ini kita misalkan C(0,0), B(a,0) dan A(x,y),
b=AC, c=AB. Luas segitiga ABC adalah


Nilai y didapat dengan menyelesaikan sistem persamaan:


\>setPlotRange(-1,10,-1,8); plotPoint([0,0], "C(0,0)"); plotPoint([5.5,0], "B(a,0)");  ...  
\>    plotPoint([7.5,6], "A(x,y)");

\>plotSegment([0,0],[5.5,0], "a",25); plotSegment([5.5,0],[7.5,6],"c",15);  ...  
\>   plotSegment([0,0],[7.5,6],"b",25); 

\>plotSegment([7.5,6],[7.5,0],"t=y",25):


![images/TugasAplikom7Alvina25030630110-024.png](images/TugasAplikom7Alvina25030630110-024.png)

\>forget all;

\>reset();

\>&kill(all);

\>&assume(a\>0); sol &= solve([x^2 + y^2 = b^2, (x-a)^2+y^2=c^2 ], [x,y]); $sol


$$\left[ \left[ x=\frac{-c^2+b^2+a^2}{2\,a} , y=-\frac{\sqrt{-c^4+2\,
 b^2\,c^2+2\,a^2\,c^2-b^4+2\,a^2\,b^2-a^4}}{2\,a} \right]  , \left[ x=
 \frac{-c^2+b^2+a^2}{2\,a} , y=\frac{\sqrt{-c^4+2\,b^2\,c^2+2\,a^2\,c
 ^2-b^4+2\,a^2\,b^2-a^4}}{2\,a} \right]  \right] $$Ambil solusi untuk y.


\>ysol &= subst(sol[2][2],y); $y=sqrt(factor(ysol^2))


$$y=\frac{\sqrt{\left(-c+b+a\right)\,\left(c-b+a\right)\,\left(c+b-a
 \right)\,\left(c+b+a\right)}}{2\,a}$$Kita memperoleh rumus Heron.


\>function H(a,b,c) &= sqrt(factor((ysol\*a/2)^2)); $'H(a,b,c)=H(a,b,c)


$$H\left(a , b , c\right)=\frac{\sqrt{\left(-c+b+a\right)\,\left(c-b+
 a\right)\,\left(c+b-a\right)\,\left(c+b+a\right)}}{4}$$\>$'Luas=H(2,5,6) // luas segitiga dengan panjang sisi-sisi 2, 5, 6


$${\it Luas}=\frac{3\,\sqrt{39}}{4}$$Tentu saja, setiap segitiga siku-siku merupakan kasus yang sudah dikenal.


\>H(3,4,5) //luas segitiga siku-siku dengan panjang sisi 3, 4, 5


    6

Juga jelas bahwa segitiga siku-siku ini adalah segitiga dengan luas maksimum untuk dua sisi
3 dan 4.


\>aspect (1.5); plot2d(&H(3,4,x),1,7): // Kurva luas segitiga dengan panjang sisi 3, 4, x (1<= x <=7)


![images/TugasAplikom7Alvina25030630110-029.png](images/TugasAplikom7Alvina25030630110-029.png)

Kasus umumnya juga dapat diselesaikan.


\>$solve(diff(H(a,b,c)^2,c)=0,c)


$$\left[ c=-\sqrt{b^2+a^2} , c=\sqrt{b^2+a^2} , c=0 \right] $$Sekarang kita cari himpunan semua titik A dengan b+c=d untuk suatu konstanta d. Sudah
diketahui bahwa himpunan ini berupa ellips.


\>s1 &= subst(d-c,b,sol[2]); $s1


$$\left[ x=\frac{\left(d-c\right)^2-c^2+a^2}{2\,a} , y=\frac{\sqrt{-
 \left(d-c\right)^4+2\,c^2\,\left(d-c\right)^2+2\,a^2\,\left(d-c
 \right)^2-c^4+2\,a^2\,c^2-a^4}}{2\,a} \right] $$Dan buat fungsi-fungsi dari hasil tersebut.


\>function fx(a,c,d) &= rhs(s1[1]); $fx(a,c,d), function fy(a,c,d) &= rhs(s1[2]); $fy(a,c,d)


$$\frac{\left(d-c\right)^2-c^2+a^2}{2\,a}$$$$\frac{\sqrt{-\left(d-c\right)^4+2\,c^2\,\left(d-c\right)^2+2\,a^2\,
 \left(d-c\right)^2-c^4+2\,a^2\,c^2-a^4}}{2\,a}$$Sekarang kita dapat menggambar himpunan itu. Sisi b bervariasi dari 1 sampai 4. Sudah
diketahui bahwa kita memperoleh sebuah ellips.


\>aspect(1); plot2d(&fx(3,x,5),&fy(3,x,5),xmin=1,xmax=4,square=1):


![images/TugasAplikom7Alvina25030630110-034.png](images/TugasAplikom7Alvina25030630110-034.png)

Kita dapat memeriksa persamaan umum ellips ini, yaitu


dengan (xm,ym) adalah pusat, dan u serta v adalah panjang setengah sumbu.


\>$ratsimp((fx(a,c,d)-a/2)^2/u^2+fy(a,c,d)^2/v^2 with [u=d/2,v=sqrt(d^2-a^2)/2])


$${\it with}\left(\frac{\left(d^4-4\,c\,d^3+4\,c^2\,d^2\right)\,v^2+
 \left(-d^4+4\,c\,d^3+\left(2\,a^2-4\,c^2\right)\,d^2-4\,a^2\,c\,d+4
 \,a^2\,c^2-a^4\right)\,u^2}{4\,a^2\,u^2\,v^2} , \left[ u=\frac{d}{2}
  , v=\frac{\sqrt{d^2-a^2}}{2} \right] \right)$$Kita lihat bahwa tinggi, dan dengan demikian luas segitiga, maksimum untuk x=0 (titik puncak
ellips). Jadi luas segitiga dengan a+b+c=d maksimum jika segitiga itu sama sisi. Kita ingin
menurunkan hal ini secara analitik.


\>eqns &= [diff(H(a,b,d-(a+b))^2,a)=0,diff(H(a,b,d-(a+b))^2,b)=0]; $eqns


$$\left[ \frac{d\,\left(d-2\,a\right)\,\left(d-2\,b\right)}{8}-\frac{
 \left(-d+2\,b+2\,a\right)\,d\,\left(d-2\,b\right)}{8}=0 , \frac{d\,
 \left(d-2\,a\right)\,\left(d-2\,b\right)}{8}-\frac{\left(-d+2\,b+2\,
 a\right)\,d\,\left(d-2\,a\right)}{8}=0 \right] $$Kita memperoleh beberapa minimum, yang berkaitan dengan segitiga yang salah satu sisinya 0,
dan solusi a=b=c=d/3.


\>$solve(eqns,[a,b])


$$\left[ \left[ a=\frac{d}{3} , b=\frac{d}{3} \right]  , \left[ a=0
  , b=\frac{d}{2} \right]  , \left[ a=\frac{d}{2} , b=0 \right]  , 
 \left[ a=\frac{d}{2} , b=\frac{d}{2} \right]  \right] $$Ada pula metode Lagrange, yaitu memaksimumkan H(a,b,c)^2 dengan syarat a+b+c=d.


\>&solve([diff(H(a,b,c)^2,a)=la,diff(H(a,b,c)^2,b)=la, ...  
\>      diff(H(a,b,c)^2,c)=la,a+b+c=d],[a,b,c,la])


    
                        d      d                d             d
           [[a = 0, b = -, c = -, la = 0], [a = -, b = 0, c = -, la = 0], 
                        2      2                2             2
                                                                      3
                d      d                       d      d      d       d
           [a = -, b = -, c = 0, la = 0], [a = -, b = -, c = -, la = ---]]
                2      2                       3      3      3       108
    

Kita dapat membuat gambar situasinya.


Pertama, tentukan titik-titik dalam Maxima.


\>A &= at([x,y],sol[2]); $A


$$\left[ \frac{-c^2+b^2+a^2}{2\,a} , \frac{\sqrt{-c^4+2\,b^2\,c^2+2\,
 a^2\,c^2-b^4+2\,a^2\,b^2-a^4}}{2\,a} \right] $$\>B &= [0,0]; $B, C &= [a,0]; $C


$$\left[ 0 , 0 \right] $$$$\left[ a , 0 \right] $$Kemudian tentukan rentang plot, lalu gambar titik-titiknya.


\>setPlotRange(0,5,-2,3); ...  
\>   a=4; b=3; c=2; ...  
\>   plotPoint(mxmeval("B"),"B"); plotPoint(mxmeval("C"),"C"); ...  
\>   plotPoint(mxmeval("A"),"A"):


![images/TugasAplikom7Alvina25030630110-041.png](images/TugasAplikom7Alvina25030630110-041.png)

Gambar ruas-ruas garisnya.


\>plotSegment(mxmeval("A"),mxmeval("C")); ...  
\>   plotSegment(mxmeval("B"),mxmeval("C")); ...  
\>   plotSegment(mxmeval("B"),mxmeval("A")):


![images/TugasAplikom7Alvina25030630110-042.png](images/TugasAplikom7Alvina25030630110-042.png)

Hitung garis-garis sumbu dalam Maxima.


\>h &= middlePerpendicular(A,B); g &= middlePerpendicular(B,C);


Dan pusat lingkaran luar (titik potong kedua garis sumbu).


\>U &= lineIntersection(h,g);


Kita memperoleh rumus jari-jari lingkaran luar.


\>&assume(a\>0,b\>0,c\>0); $distance(U,B) | radcan


$${\it distance}\left({\it lineIntersection}\left(
 {\it middlePerpendicular}\left(\left[ \frac{-c^2+b^2+a^2}{2\,a} , 
 \frac{\sqrt{-c+b+a}\,\sqrt{c-b+a}\,\sqrt{c+b-a}\,\sqrt{c+b+a}}{2\,a}
  \right]  , \left[ 0 , 0 \right] \right) , {\it middlePerpendicular}
 \left(\left[ 0 , 0 \right]  , \left[ a , 0 \right] \right)\right) , 
 \left[ 0 , 0 \right] \right)$$Mari kita tambahkan ini ke dalam gambar.


\>plotPoint(U()); ...  
\>   plotCircle(circleWithCenter(mxmeval("U"),mxmeval("distance(U,C)"))):


![images/TugasAplikom7Alvina25030630110-044.png](images/TugasAplikom7Alvina25030630110-044.png)

Dengan geometri, kita dapat menurunkan rumus sederhana


untuk jari-jari. Kita dapat memeriksa kebenarannya dengan Maxima. Maxima hanya akan
memfaktorkannya jika kita mengkuadratkannya.


\>$c^2/sin(computeAngle(A,B,C))^2  | factor


$$\frac{c^2}{\sin ^2{\it computeAngle}\left(\left[ \frac{-c^2+b^2+a^2
 }{2\,a} , \frac{\sqrt{-c^4-\left(-2\,b^2-2\,a^2\right)\,c^2-b^4+2\,a
 ^2\,b^2-a^4}}{2\,a} \right]  , \left[ 0 , 0 \right]  , \left[ a , 0
  \right] \right)}$$## Penjelasan Hasil Contoh 3

Untuk sisi 2, 5, 6 diperoleh luas 3*akar(39)/4 = 3,7 satuan luas;
untuk segitiga siku-siku 3, 4, 5 luasnya 6. Kurva luas segitiga dengan
sisi 3, 4, x (1&lt;=x&lt;=7) mencapai maksimum 6 di x=5, yaitu saat segitiga
siku-siku (sudut apit kedua sisi 90°). Jari-jari lingkaran luar yang
diperoleh dari titik potong garis-garis sumbu adalah R = abc/(4L)
(faktor i muncul karena Maxima tidak mengetahui ketaksamaan segitiga,
sehingga akar dari c-b-a yang negatif dianggap imajiner; nilai
sesungguhnya real), sesuai hukum sinus a/sin(alpha)=2R.


# Contoh 4: Garis Euler dan Parabola

## Uraian Materi

Pada setiap segitiga, titik berat (M), titik pusat lingkaran luar (O)
dan titik tinggi (H) segaris. Garis yang memuat ketiganya disebut
garis Euler, dan berlaku MH = 2 MO (M membagi OH dengan perbandingan
1:2). Pada segitiga sama sisi ketiga titik berimpit sehingga garis
Euler tidak terdefinisi. Parabola adalah tempat kedudukan titik-titik
yang berjarak sama ke sebuah titik tetap (fokus) dan sebuah garis
tetap (direktriks).


Garis Euler adalah garis yang ditentukan dari sebarang segitiga yang
tidak sama sisi. Garis ini merupakan garis pusat segitiga, dan melalui
beberapa titik penting segitiga, yaitu titik tinggi (ortosentrum),
titik pusat lingkaran luar (sirkumsentrum), titik berat (sentroid),
titik Exeter, dan pusat lingkaran sembilan titik segitiga tersebut.


Sebagai demonstrasi, kita hitung dan gambar garis Euler pada sebuah
segitiga.


Pertama, kita definisikan titik-titik sudut segitiga di Euler. Kita
gunakan definisi yang dapat dilihat di dalam ekspresi simbolik.


\>A::=[-1,-1]; B::=[2,0]; C::=[1,2];


Untuk menggambar objek-objek geometri, kita siapkan bidang gambar dan menambahkan
titik-titik ke dalamnya. Semua gambar objek geometri ditambahkan ke gambar yang sedang
aktif.


\>setPlotRange(3); plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C");


Kita juga dapat menambahkan sisi-sisi segitiga.


\>plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,A,""):


![images/TugasAplikom7Alvina25030630110-046.png](images/TugasAplikom7Alvina25030630110-046.png)

Berikut adalah luas segitiga dengan rumus determinan. Tentu saja, kita harus mengambil nilai
mutlak dari hasil ini.


\>$areaTriangle(A,B,C)


$${\it areaTriangle}\left(\left[ -1 , -1 \right]  , \left[ 2 , 0
  \right]  , \left[ 1 , 2 \right] \right)$$Kita dapat menghitung koefisien-koefisien sisi c.


\>c &= lineThrough(A,B)


    
                       lineThrough([- 1, - 1], [2, 0])
    

Dan juga memperoleh rumus (persamaan) untuk garis ini.


\>$getLineEquation(c,x,y)


$${\it getLineEquation}\left({\it lineThrough}\left(\left[ -1 , -1
  \right]  , \left[ 2 , 0 \right] \right) , x , y\right)$$Untuk bentuk Hesse, kita perlu menentukan sebuah titik yang berada pada sisi positif bentuk
Hesse. Dengan memasukkan titik tersebut kita memperoleh jarak positif titik itu ke garis.


\>$getHesseForm(c,x,y,C), $at(%,[x=C[1],y=C[2]])


$${\it getHesseForm}\left({\it lineThrough}\left(\left[ -1 , -1
  \right]  , \left[ 2 , 0 \right] \right) , x , y , \left[ 1 , 2
  \right] \right)$$$${\it getHesseForm}\left({\it lineThrough}\left(\left[ -1 , -1
  \right]  , \left[ 2 , 0 \right] \right) , 1 , 2 , \left[ 1 , 2
  \right] \right)$$Sekarang kita hitung lingkaran luar segitiga ABC.


\>LL &= circleThrough(A,B,C); $getCircleEquation(LL,x,y)


$${\it getCircleEquation}\left({\it circleThrough}\left(\left[ -1 , -
 1 \right]  , \left[ 2 , 0 \right]  , \left[ 1 , 2 \right] \right) , 
 x , y\right)$$\>O &= getCircleCenter(LL); $O


$${\it getCircleCenter}\left({\it circleThrough}\left(\left[ -1 , -1
  \right]  , \left[ 2 , 0 \right]  , \left[ 1 , 2 \right] \right)
 \right)$$Gambar lingkaran dan pusatnya. LL dan O bersifat simbolik, sehingga ekspresi tersebut kita
evaluasi menjadi nilai numerik untuk Euler.


\>plotCircle(LL()); plotPoint(O(),"O"):


![images/TugasAplikom7Alvina25030630110-053.png](images/TugasAplikom7Alvina25030630110-053.png)

Kita dapat menghitung perpotongan garis-garis tinggi pada segitiga ABC (titik tinggi atau
ortosentrum) dengan perintah berikut.


\>H &= lineIntersection(perpendicular(A,lineThrough(C,B)),...  
\>     perpendicular(B,lineThrough(A,C))); $H


$${\it lineIntersection}\left({\it perpendicular}\left(\left[ -1 , -1
  \right]  , {\it lineThrough}\left(\left[ 1 , 2 \right]  , \left[ 2
  , 0 \right] \right)\right) , {\it perpendicular}\left(\left[ 2 , 0
  \right]  , {\it lineThrough}\left(\left[ -1 , -1 \right]  , \left[ 
 1 , 2 \right] \right)\right)\right)$$Sekarang kita dapat menghitung garis Euler segitiga tersebut.


\>el &= lineThrough(H,O); $getLineEquation(el,x,y)


$${\it getLineEquation}\left({\it lineThrough}\left(
 {\it lineIntersection}\left({\it perpendicular}\left(\left[ -1 , -1
  \right]  , {\it lineThrough}\left(\left[ 1 , 2 \right]  , \left[ 2
  , 0 \right] \right)\right) , {\it perpendicular}\left(\left[ 2 , 0
  \right]  , {\it lineThrough}\left(\left[ -1 , -1 \right]  , \left[ 
 1 , 2 \right] \right)\right)\right) , {\it getCircleCenter}\left(
 {\it circleThrough}\left(\left[ -1 , -1 \right]  , \left[ 2 , 0
  \right]  , \left[ 1 , 2 \right] \right)\right)\right) , x , y
 \right)$$Tambahkan ke dalam gambar.


\>plotPoint(H(),"H"); plotLine(el(),"Garis Euler"):


![images/TugasAplikom7Alvina25030630110-056.png](images/TugasAplikom7Alvina25030630110-056.png)

Titik berat seharusnya terletak pada garis ini.


\>M &= (A+B+C)/3; $getLineEquation(el,x,y) with [x=M[1],y=M[2]]


$${\it with}\left({\it getLineEquation}\left({\it lineThrough}\left(
 {\it lineIntersection}\left({\it perpendicular}\left(\left[ -1 , -1
  \right]  , {\it lineThrough}\left(\left[ 1 , 2 \right]  , \left[ 2
  , 0 \right] \right)\right) , {\it perpendicular}\left(\left[ 2 , 0
  \right]  , {\it lineThrough}\left(\left[ -1 , -1 \right]  , \left[ 
 1 , 2 \right] \right)\right)\right) , {\it getCircleCenter}\left(
 {\it circleThrough}\left(\left[ -1 , -1 \right]  , \left[ 2 , 0
  \right]  , \left[ 1 , 2 \right] \right)\right)\right) , x , y
 \right) , \left[ x=\frac{2}{3} , y=\frac{1}{3} \right] \right)$$\>plotPoint(M(),"M"): // titik berat


![images/TugasAplikom7Alvina25030630110-058.png](images/TugasAplikom7Alvina25030630110-058.png)

Teori mengatakan bahwa MH=2*MO. Kita perlu menyederhanakan dengan radcan untuk
memperolehnya.


\>$distance(M,H)/distance(M,O)|radcan


$$\frac{{\it distance}\left(\left[ \frac{2}{3} , \frac{1}{3} \right] 
  , {\it lineIntersection}\left({\it perpendicular}\left(\left[ -1 , 
 -1 \right]  , {\it lineThrough}\left(\left[ 1 , 2 \right]  , \left[ 
 2 , 0 \right] \right)\right) , {\it perpendicular}\left(\left[ 2 , 0
  \right]  , {\it lineThrough}\left(\left[ -1 , -1 \right]  , \left[ 
 1 , 2 \right] \right)\right)\right)\right)}{{\it distance}\left(
 \left[ \frac{2}{3} , \frac{1}{3} \right]  , {\it getCircleCenter}
 \left({\it circleThrough}\left(\left[ -1 , -1 \right]  , \left[ 2 , 
 0 \right]  , \left[ 1 , 2 \right] \right)\right)\right)}$$Fungsi-fungsi geometri juga mencakup fungsi untuk sudut.


\>$computeAngle(A,C,B), degprint(%())


$${\it computeAngle}\left(\left[ -1 , -1 \right]  , \left[ 1 , 2
  \right]  , \left[ 2 , 0 \right] \right)$$    60°15'18.43''

Persamaan untuk pusat lingkaran dalam tidak terlalu sederhana.


\>Q &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A))|radcan; $Q


$${\it lineIntersection}\left({\it angleBisector}\left(\left[ -1 , -1
  \right]  , \left[ 1 , 2 \right]  , \left[ 2 , 0 \right] \right) , 
 {\it angleBisector}\left(\left[ 1 , 2 \right]  , \left[ 2 , 0
  \right]  , \left[ -1 , -1 \right] \right)\right)$$Kita hitung juga ekspresi untuk jari-jari lingkaran dalam.


\>r &= distance(Q,projectToLine(Q,lineThrough(A,B)))|ratsimp; $r


$${\it distance}\left({\it lineIntersection}\left({\it angleBisector}
 \left(\left[ -1 , -1 \right]  , \left[ 1 , 2 \right]  , \left[ 2 , 0
  \right] \right) , {\it angleBisector}\left(\left[ 1 , 2 \right]  , 
 \left[ 2 , 0 \right]  , \left[ -1 , -1 \right] \right)\right) , 
 {\it projectToLine}\left({\it lineIntersection}\left(
 {\it angleBisector}\left(\left[ -1 , -1 \right]  , \left[ 1 , 2
  \right]  , \left[ 2 , 0 \right] \right) , {\it angleBisector}\left(
 \left[ 1 , 2 \right]  , \left[ 2 , 0 \right]  , \left[ -1 , -1
  \right] \right)\right) , {\it lineThrough}\left(\left[ -1 , -1
  \right]  , \left[ 2 , 0 \right] \right)\right)\right)$$\>LD &=  circleWithCenter(Q,r); // Lingkaran dalam


Mari kita tambahkan ini ke dalam gambar.


\>color(5); plotCircle(LD()):


![images/TugasAplikom7Alvina25030630110-063.png](images/TugasAplikom7Alvina25030630110-063.png)

\> 


## Parabola

Selanjutnya akan dicari persamaan tempat kedudukan titik-titik yang berjarak sama ke titik C
dan ke garis AB.


\>forget all;

\>&kill(all);

\>reset();

\>load geometry


    Numerical and symbolic geometry.

\>A::=[-1,-1]; B::=[2,0]; C::=[1,2];

\>p &= getHesseForm(lineThrough(A,B),x,y,C)-distance([x,y],C); $p='0


$$\frac{3\,y-x+2}{\sqrt{10}}-\sqrt{\left(2-y\right)^2+\left(1-x
 \right)^2}=0$$Persamaan tersebut dapat digambar menjadi satu dengan gambar sebelumnya.


\>plot2d(p,level=0,add=1,contourcolor=6):


![images/TugasAplikom7Alvina25030630110-065.png](images/TugasAplikom7Alvina25030630110-065.png)

Persamaan ini seharusnya berupa suatu fungsi, tetapi penyelesai (solver) bawaan Maxima hanya
dapat menemukan solusinya jika persamaan dikuadratkan. Akibatnya, kita memperoleh solusi
palsu.


\>akar &= solve(getHesseForm(lineThrough(A,B),x,y,C)^2-distance([x,y],C)^2,y); $akar


$$\left[ y=-3\,x-\sqrt{70}\,\sqrt{9-2\,x}+26 , y=-3\,x+\sqrt{70}\,
 \sqrt{9-2\,x}+26 \right] $$Solusi pertama adalah


maxima: akar[1]


Menambahkan solusi pertama ke dalam gambar menunjukkan bahwa kurva tersebut memang tempat
kedudukan yang kita cari. Teori mengatakan bahwa kurva ini adalah parabola yang diputar
(miring).


\>plot2d(&rhs(akar[1]),add=1):


![images/TugasAplikom7Alvina25030630110-067.png](images/TugasAplikom7Alvina25030630110-067.png)

\>function g(x) &= rhs(akar[1]); $'g(x)= g(x)// fungsi yang mendefinisikan kurva di atas


$$g\left(x\right)=-3\,x-\sqrt{70}\,\sqrt{9-2\,x}+26$$\>T &=[-1, g(-1)]; // ambil sebarang titik pada kurva tersebut

\>dTC &= distance(T,C); $fullratsimp(dTC), $float(%) // jarak T ke C


$$\sqrt{1503-54\,\sqrt{11}\,\sqrt{70}}$$$$2.135605779339061$$\>U &= projectToLine(T,lineThrough(A,B)); $U // proyeksi T pada garis AB 


$$\left[ \frac{80-3\,\sqrt{11}\,\sqrt{70}}{10} , \frac{20-\sqrt{11}\,
 \sqrt{70}}{10} \right] $$\>dU2AB &= distance(T,U); $fullratsimp(dU2AB), $float(%) // jarak T ke AB


$$\sqrt{1503-54\,\sqrt{11}\,\sqrt{70}}$$$$2.135605779339061$$Ternyata jarak T ke C sama dengan jarak T ke AB. Coba Anda pilih titik T yang lain dan
ulangi perhitungan-perhitungan di atas untuk menunjukkan bahwa hasilnya juga sama.


## Penyelesaian Latihan Contoh 4 (titik T yang lain)

Jarak T ke C dan jarak T ke garis AB dihitung ulang untuk beberapa titik T lain pada kurva
parabola. Cara simbolik (mengikuti contoh di atas) untuk T=(0, g(0)):


\>T &= [0, g(0)];

\>dTC &= distance(T,C); $fullratsimp(dTC), $float(%)


$$\sqrt{1207-144\,\sqrt{70}}$$$$1.486459481765741$$\>U &= projectToLine(T,lineThrough(A,B)); dU2AB &= distance(T,U); $fullratsimp(dU2AB), $float(%)


$$\sqrt{1207-144\,\sqrt{70}}$$$$1.486459481765741$$Cara numerik untuk beberapa titik sekaligus (kolom: x, jarak T ke C, jarak T ke AB):


\>X=[-1,0,1,2,4]; ...  
\>   loop 1 to 5; xv=X[#]; T=[xv,g(xv)]; U=projectToLine(T,lineThrough(A,B)); [xv,distance(T,C),distance(T,U)], end;


    [-1,  2.13561,  2.13561]
    [0,  1.48646,  1.48646]
    [1,  1.13594,  1.13594]
    [2,  1.22543,  1.22543]
    [4,  4.71186,  4.71186]

x | Jarak T ke C | Jarak T ke AB


-1 | 2,135606 | 2,135606


0 | 1,486459 | 1,486459


1 | 1,135944 | 1,135944


2 | 1,225427 | 1,225427


4 | 4,711857 | 4,711857


Untuk semua titik T yang dicoba, jarak T ke fokus C sama dengan jarak
T ke direktriks AB. Jadi kurva tersebut memang parabola dengan fokus
C(1,2) dan direktriks garis AB. Catatan: karena sqrt(9-2x) maka kurva
hanya terdefinisi untuk x &lt;= 4,5.


## Penjelasan Hasil Contoh 4

Untuk segitiga A(-1,-1), B(2,0), C(1,2): luas = 7/2, lingkaran luar
berpusat di O=(3/14, 5/14) dengan R^2=325/98, titik tinggi H=(11/7,
2/7), dan titik berat M=(2/3, 1/3). Ketiganya terletak pada garis
Euler -x/14 - 19y/14 = -1/2, dan rasio MH/MO=2 sesuai teori. Sudut di
C adalah 60°15'18,43". Titik-titik pada parabola berjarak sama ke C
dan garis AB, terbukti dengan contoh titik T.


# Contoh 5: Trigonometri Rasional

## Uraian Materi

Trigonometri rasional (N.J. Wildberger) mengganti jarak dengan
quadrance (kuadrat jarak) dan sudut dengan spread (kuadrat sinus
sudut), sehingga seluruh perhitungan tetap berupa bilangan rasional.
Untuk segitiga dengan quadrance sisi a, b, c dan spread sa, sb, sc di
titik sudut A, B, C berlaku: hukum silang (cross law), hukum spread
(spread law), dan aturan triple spread.


Bagian ini terinspirasi oleh ceramah N.J. Wildberger. Dalam bukunya
"Divine Proportions", Wildberger mengusulkan penggantian konsep klasik
jarak dan sudut dengan quadrance dan spread. Dengan keduanya, memang
dapat dihindari penggunaan fungsi trigonometri pada banyak contoh,
sehingga perhitungan tetap "rasional".


Berikut ini saya perkenalkan konsep-konsepnya dan menyelesaikan
beberapa masalah. Di sini saya menggunakan perhitungan simbolik
Maxima, yang menyembunyikan keunggulan utama trigonometri rasional,
yaitu bahwa perhitungannya dapat dilakukan hanya dengan kertas dan
pensil. Anda dipersilakan memeriksa hasilnya tanpa komputer.


Intinya, perhitungan rasional simbolik sering menghasilkan hasil yang
sederhana. Sebaliknya, trigonometri klasik menghasilkan hasil
trigonometri yang rumit, yang hanya dapat dievaluasi menjadi hampiran
numerik.


\>load geometry;


Sebagai pengantar, kita gunakan segitiga siku-siku dengan perbandingan Mesir yang terkenal,
yaitu 3, 4, dan 5. Perintah-perintah berikut adalah perintah Euler untuk menggambar geometri
bidang yang terdapat dalam file Euler "geometry.e".


\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg(30);


![images/TugasAplikom7Alvina25030630110-078.png](images/TugasAplikom7Alvina25030630110-078.png)

Tentu saja,


dengan wa adalah sudut di A. Cara biasa untuk menghitung sudut ini adalah dengan mengambil
invers fungsi sinus. Hasilnya adalah sudut yang "sulit dicerna", yang hanya dapat dicetak
secara hampiran.


\>wa := arcsin(3/5); degprint(wa)


    36°52'11.63''

Trigonometri rasional berusaha menghindari hal ini.


Konsep pertama trigonometri rasional adalah quadrance, yang menggantikan jarak. Sebenarnya
quadrance hanyalah kuadrat jarak. Berikut ini, a, b, dan c menyatakan quadrance sisi-sisi
segitiga.


Teorema Pythagoras kemudian menjadi sederhana: a+b=c.


\>a &= 3^2; b &= 4^2; c &= 5^2; &a+b=c


    
                                   25 = 25
    

Konsep kedua trigonometri rasional adalah spread. Spread mengukur "bukaan" antara dua garis.
Nilainya 0 jika kedua garis sejajar, dan 1 jika kedua garis saling tegak lurus. Spread
adalah kuadrat sinus sudut antara kedua garis.


Spread garis AB dan AC pada gambar di atas didefinisikan sebagai


dengan a dan c adalah quadrance dari sebarang segitiga siku-siku yang salah satu titik
sudutnya di A.


\>sa &= a/c; $sa


$$\frac{9}{25}$$Tentu saja ini lebih mudah dihitung daripada sudut. Tetapi sifat bahwa sudut-sudut dapat
dijumlahkan dengan mudah menjadi hilang.


Tentu saja, kita dapat mengubah nilai hampiran sudut wa menjadi spread, dan mencetaknya
sebagai pecahan.


\>fracprint(sin(wa)^2)


    9/25

Hukum kosinus pada trigonometri klasik diterjemahkan menjadi "hukum silang" (cross law)
berikut.


Di sini a, b, dan c adalah quadrance sisi-sisi segitiga, dan sa adalah spread di titik sudut
A. Sisi a, seperti biasa, berhadapan dengan titik sudut A.


Hukum-hukum ini sudah diimplementasikan dalam file geometry.e yang kita panggil ke dalam
Euler.


\>$crosslaw(aa,bb,cc,saa)


$$\left({\it cc}+{\it bb}-{\it aa}\right)^2=4\,{\it bb}\,{\it cc}\,
 \left(1-{\it saa}\right)$$Pada kasus kita diperoleh


\>$crosslaw(a,b,c,sa)


$$1024=1024$$Mari kita gunakan hukum silang ini untuk mencari spread di A. Untuk itu, kita buat hukum
silang untuk quadrance a, b, dan c, kemudian menyelesaikannya untuk spread sa yang belum
diketahui.


Hal ini mudah dilakukan dengan tangan, tetapi saya menggunakan Maxima. Tentu saja kita
memperoleh hasil yang sudah kita ketahui.


\>$crosslaw(a,b,c,x), $solve(%,x)


$$1024=1600\,\left(1-x\right)$$$$\left[ x=\frac{9}{25} \right] $$Hal ini sudah kita ketahui. Definisi spread merupakan kasus khusus dari hukum silang.


Kita juga dapat menyelesaikannya untuk a, b, c umum. Hasilnya adalah rumus yang menghitung
spread suatu sudut segitiga jika diketahui quadrance ketiga sisinya.


\>$solve(crosslaw(aa,bb,cc,x),x)


$$\left[ x=\frac{-{\it cc}^2-\left(-2\,{\it bb}-2\,{\it aa}\right)\,
 {\it cc}-{\it bb}^2+2\,{\it aa}\,{\it bb}-{\it aa}^2}{4\,{\it bb}\,
 {\it cc}} \right] $$Kita dapat membuat sebuah fungsi dari hasil tersebut. Fungsi seperti itu sudah didefinisikan
dalam file geometry.e milik Euler.


\>$spread(a,b,c)


$$\frac{9}{25}$$Sebagai contoh, kita dapat menggunakannya untuk menghitung sudut segitiga dengan sisi-sisi


Hasilnya rasional, yang tidak mudah diperoleh jika kita menggunakan trigonometri klasik.


\>$spread(a,a,4\*a/7)


$$\frac{6}{7}$$Ini adalah besar sudutnya dalam derajat.


\>degprint(arcsin(sqrt(6/7)))


    67°47'32.44''

## Contoh Lain

Sekarang, mari kita coba contoh yang lebih lanjut.


Kita tentukan tiga titik sudut segitiga sebagai berikut.


\>A&:=[1,2]; B&:=[4,3]; C&:=[0,4]; ...  
\>   setPlotRange(-1,5,1,7); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg;


![images/TugasAplikom7Alvina25030630110-087.png](images/TugasAplikom7Alvina25030630110-087.png)

Dengan teorema Pythagoras, mudah menghitung jarak antara dua titik. Pertama saya gunakan
fungsi distance dari file Euler untuk geometri. Fungsi distance menggunakan geometri klasik.


\>$distance(A,B)


$$\sqrt{10}$$Euler juga memuat fungsi untuk menghitung quadrance antara dua titik.


Pada contoh berikut, karena c+b tidak sama dengan a, segitiga tersebut bukan segitiga
siku-siku.


\>c &= quad(A,B); $c, b &= quad(A,C); $b, a &= quad(B,C); $a,


$$10$$$$5$$$$17$$Pertama, mari kita hitung sudut dengan cara tradisional. Fungsi computeAngle menggunakan
cara biasa berdasarkan hasil kali titik (dot product) dua vektor. Hasilnya berupa hampiran
bilangan desimal.


\>wb &= computeAngle(A,B,C); $wb, $(wb/pi\*180)()


$$\arccos \left(\frac{11}{\sqrt{10}\,\sqrt{17}}\right)$$    32.4711922908

Dengan kertas dan pensil, kita dapat melakukan hal yang sama dengan hukum silang. Kita
masukkan quadrance a, b, dan c ke dalam hukum silang dan menyelesaikannya untuk x.


\>$crosslaw(a,b,c,x), $solve(%,x), //(b+c-a)^=4b.c(1-x)


$$4=200\,\left(1-x\right)$$$$\left[ x=\frac{49}{50} \right] $$Itulah yang dilakukan oleh fungsi spread yang didefinisikan dalam "geometry.e".


\>sb &= spread(b,a,c); $sb


$$\frac{49}{170}$$Maxima memperoleh hasil yang sama dengan trigonometri biasa, jika kita memaksanya. Maxima
dapat menyederhanakan suku sin(arccos(...)) menjadi pecahan. Kebanyakan mahasiswa tidak
dapat melakukan hal ini.


\>$sin(computeAngle(A,B,C))^2


$$\frac{49}{170}$$Setelah kita memiliki spread di B, kita dapat menghitung tinggi ha pada sisi a. Ingat bahwa


menurut definisi.


\>ha &= c\*sb; $ha


$$\frac{49}{17}$$Gambar berikut dibuat dengan program geometri C.a.R., yang dapat menggambar quadrance dan
spread.


Gambar dari program geometri C.a.R. (tidak disertakan di sini).


Menurut definisi, panjang ha adalah akar kuadrat dari quadrance-nya.


\>$sqrt(ha)


$$\frac{7}{\sqrt{17}}$$Sekarang kita dapat menghitung luas segitiga. Jangan lupa bahwa kita sedang bekerja dengan
quadrance!


\>$sqrt(ha)\*sqrt(a)/2


$$\frac{7}{2}$$Rumus determinan biasa menghasilkan hasil yang sama.


\>$areaTriangle(B,A,C)


$$\frac{7}{2}$$## Rumus Heron

Sekarang, mari kita selesaikan masalah ini secara umum!


\>&remvalue(a,b,c,sb,ha);


Pertama kita hitung spread di B untuk segitiga dengan sisi a, b, dan c. Kemudian kita hitung
luas kuadrat (disebut "quadrea"?), memfaktorkannya dengan Maxima, dan kita memperoleh rumus
Heron yang terkenal.


Harus diakui, hal ini sulit dilakukan dengan kertas dan pensil.


\>$spread(b^2,c^2,a^2), $factor(%\*c^2\*a^2/4)


$$\frac{-c^4-\left(-2\,b^2-2\,a^2\right)\,c^2-b^4+2\,a^2\,b^2-a^4}{4
 \,a^2\,c^2}$$$$\frac{\left(-c+b+a\right)\,\left(c-b+a\right)\,\left(c+b-a\right)\,
 \left(c+b+a\right)}{16}$$## Aturan Triple Spread

Kelemahan spread adalah bahwa spread tidak lagi dijumlahkan dengan sederhana seperti sudut.


Namun, ketiga spread sebuah segitiga memenuhi aturan "triple spread" berikut.


\>&remvalue(sa,sb,sc); $triplespread(sa,sb,sc)


$$\left({\it sc}+{\it sb}+{\it sa}\right)^2=2\,\left({\it sc}^2+
 {\it sb}^2+{\it sa}^2\right)+4\,{\it sa}\,{\it sb}\,{\it sc}$$Aturan ini berlaku untuk sebarang tiga sudut yang jumlahnya 180°.


Karena spread dari


adalah sama, aturan triple spread juga berlaku jika


Karena spread sudut negatif sama dengan spread sudut positifnya, aturan triple spread juga
berlaku jika


Sebagai contoh, kita dapat menghitung spread sudut 60°. Nilainya 3/4. Persamaan ini memiliki
solusi kedua, yaitu ketika semua spread bernilai 0.


\>$solve(triplespread(x,x,x),x)


$$\left[ x=\frac{3}{4} , x=0 \right] $$Spread sudut 90° jelas bernilai 1. Jika dua sudut berjumlah 90°, spread keduanya memenuhi
persamaan triple spread dengan a,b,1. Dengan perhitungan berikut kita memperoleh a+b=1.


\>$triplespread(x,y,1), $solve(%,x)


$$\left(y+x+1\right)^2=2\,\left(y^2+x^2+1\right)+4\,x\,y$$$$\left[ x=1-y \right] $$Karena spread 180°-t sama dengan spread t, rumus triple spread juga berlaku jika salah satu
sudut adalah jumlah atau selisih dua sudut lainnya.


Dengan demikian kita dapat mencari spread sudut rangkap (dua kali sudut). Perhatikan bahwa
lagi-lagi ada dua solusi. Kita jadikan ini sebuah fungsi.


\>$solve(triplespread(a,a,x),x), function doublespread(a) &= factor(rhs(%[1]))


$$\left[ x=4\,a-4\,a^2 , x=0 \right] $$    
                                - 4 (a - 1) a
    

## Garis Bagi Sudut

Ini adalah situasi yang sudah kita kenal.


\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg;


![images/TugasAplikom7Alvina25030630110-108.png](images/TugasAplikom7Alvina25030630110-108.png)

Mari kita hitung panjang garis bagi sudut di A. Tetapi kita ingin menyelesaikannya untuk a,
b, c umum.


\>&remvalue(a,b,c);


Jadi pertama-tama kita hitung spread sudut yang dibagi dua di A, menggunakan rumus triple
spread.


Masalah pada rumus ini muncul lagi: ada dua solusi. Kita harus memilih yang benar. Solusi
yang lain berkaitan dengan sudut bagi 180°-wa.


\>$triplespread(x,x,a/(a+b)), $solve(%,x), sa2 &= rhs(%[1]); $sa2


$$\left(2\,x+\frac{a}{b+a}\right)^2=2\,\left(2\,x^2+\frac{a^2}{\left(
 b+a\right)^2}\right)+\frac{4\,a\,x^2}{b+a}$$$$\left[ x=\frac{-\sqrt{b^2+a\,b}+b+a}{2\,b+2\,a} , x=\frac{\sqrt{b^2
 +a\,b}+b+a}{2\,b+2\,a} \right] $$$$\frac{-\sqrt{b^2+a\,b}+b+a}{2\,b+2\,a}$$Mari kita periksa untuk segitiga siku-siku Mesir (3, 4, 5).


\>$sa2 with [a=3^2,b=4^2]


$${\it with}\left(\frac{-\sqrt{b^2+a\,b}+b+a}{2\,b+2\,a} , \left[ a=9
  , b=16 \right] \right)$$Kita dapat mencetak sudutnya di Euler setelah mengubah spread menjadi radian.


\>wa2 := arcsin(sqrt(1/10)); degprint(wa2)


    18°26'5.82''

Titik P adalah titik potong garis bagi sudut dengan sumbu-y.


\>P := [0,tan(wa2)\*4]


    [0,  1.33333]

\>plotPoint(P,"P"); plotSegment(A,P):


![images/TugasAplikom7Alvina25030630110-113.png](images/TugasAplikom7Alvina25030630110-113.png)

Mari kita periksa sudut-sudutnya pada contoh khusus kita.


\>computeAngle(C,A,P), computeAngle(P,A,B)


    0.321750554397
    0.321750554397

Sekarang kita hitung panjang garis bagi AP.


Kita gunakan aturan sinus pada segitiga APC. Aturan ini menyatakan bahwa


berlaku pada setiap segitiga. Jika dikuadratkan, aturan ini menjadi apa yang disebut "hukum
spread" (spread law)


dengan a, b, c menyatakan quadrance.


Karena spread CPA adalah 1-sa2, dari hukum ini kita peroleh bisa/1=b/(1-sa2) sehingga dapat
dihitung bisa (quadrance garis bagi sudut).


\>&factor(ratsimp(b/(1-sa2))); bisa &= %; $bisa


$$\frac{2\,b\,\left(b+a\right)}{\sqrt{b\,\left(b+a\right)}+b+a}$$Mari kita periksa rumus ini untuk nilai-nilai segitiga Mesir.


\>sqrt(mxmeval("at(bisa,[a=3^2,b=4^2])")), distance(A,P)


    4.21637021356
    4.21637021356

Kita juga dapat menghitung P dengan rumus spread.


\>py&=factor(ratsimp(sa2\*bisa)); $py


$$-\frac{b\,\left(\sqrt{b\,\left(b+a\right)}-b-a\right)}{\sqrt{b\,
 \left(b+a\right)}+b+a}$$Nilainya sama dengan yang kita peroleh dengan rumus trigonometri.


\>sqrt(mxmeval("at(py,[a=3^2,b=4^2])"))


    1.33333333333

## Sudut Tali Busur (Sudut Keliling)

Perhatikan situasi berikut.


\>setPlotRange(1.2); ...  
\>   color(1); plotCircle(circleWithCenter([0,0],1)); ...  
\>   A:=[cos(1),sin(1)]; B:=[cos(2),sin(2)]; C:=[cos(6),sin(6)]; ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   color(3); plotSegment(A,B,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   color(1); O:=[0,0];  plotPoint(O,"0"); ...  
\>   plotSegment(A,O); plotSegment(B,O); plotSegment(C,O,"r"); ...  
\>   insimg;


![images/TugasAplikom7Alvina25030630110-116.png](images/TugasAplikom7Alvina25030630110-116.png)

Kita dapat menggunakan Maxima untuk menyelesaikan rumus triple spread untuk sudut-sudut di
pusat O terhadap r. Dengan demikian kita memperoleh rumus quadrance jari-jari lingkaran luar
dinyatakan dalam quadrance sisi-sisi segitiga.


Kali ini, Maxima menghasilkan beberapa nol kompleks, yang kita abaikan.


\>&remvalue(a,b,c,r); // hapus nilai-nilai sebelumnya untuk perhitungan baru

\>rabc &= rhs(solve(triplespread(spread(b,r,r),spread(a,r,r),spread(c,r,r)),r)[4]); $rabc


$$-\frac{a\,b\,c}{c^2-2\,b\,c+a\,\left(-2\,c-2\,b\right)+b^2+a^2}$$Kita dapat menjadikannya fungsi Euler.


\>function periradius(a,b,c) &= rabc;


Mari kita periksa hasilnya untuk titik-titik A, B, C kita.


\>a:=quadrance(B,C); b:=quadrance(A,C); c:=quadrance(A,B);


Jari-jarinya memang 1.


\>periradius(a,b,c)


    1

Faktanya, spread CBA hanya bergantung pada b dan c. Inilah teorema sudut tali busur (sudut
keliling).


\>$spread(b,a,c)\*rabc | ratsimp


$$\frac{b}{4}$$Sebenarnya spread tersebut adalah b/(4r), dan kita lihat bahwa sudut keliling yang menghadap
tali busur b adalah setengah sudut pusatnya.


\>$doublespread(b/(4\*r))-spread(b,r,r) | ratsimp


$$0$$## Penjelasan Hasil Contoh 5

Pada segitiga 3-4-5 spread di A adalah 9/25 (=sin^2(36°52'11,63"))
tanpa menghitung sudutnya. Pada segitiga A(1,2), B(4,3), C(0,4):
quadrance sisi c=10, b=5, a=17 (catatan: pada PDF sumber hasil c
tertulis 17, padahal c=quad(A,B)=10, konsisten dengan
distance(A,B)=akar 10 dan perhitungan selanjutnya; jalankan ulang
perintahnya untuk memastikan), spread di B = 49/170, tinggi
ha^2=49/17, dan luas = 7/2, sama dengan rumus determinan. Sudut
B=32,47°. Aturan triple spread memberikan spread 60° adalah 3/4 dan
spread sudut rangkap 4a(1-a). Pada segitiga 3-4-5, garis bagi sudut di
A berspread 1/10 (sudut 18°26'5,82"), panjang garis bagi AP=4,2164 dan
titik P=(0; 1,3333). Pada teorema sudut keliling, jari-jari lingkaran
luar diperoleh dari quadrance sisi-sisinya (nilai 1 untuk lingkaran
satuan) dan spread sudut keliling = b/(4r), tepat setengah sudut
pusat.


# Contoh 6: Jarak Minimal pada Bidang

## Uraian Materi

Masalah titik Fermat (masalah Steiner): carilah titik M yang
meminimumkan jumlah jarak MA+MB+MC. Jika semua sudut segitiga kurang
dari 120°, titik minimum berada di dalam segitiga dan melihat setiap
sisi dengan sudut 120° (titik Fermat/Torricelli). Jika ada sudut yang
120° atau lebih, titik minimum adalah titik sudut tersebut. Untuk
empat titik, EMT mencari minimum numerik dengan metode Nelder-Mead
(neldermin). ** Catatan Pendahuluan


Fungsi yang untuk setiap titik M pada bidang memberikan jarak AM
antara titik tetap A dan M memiliki garis-garis tinggi (level) yang
cukup sederhana, yaitu lingkaran-lingkaran dengan pusat A.


\>&remvalue();

\>A=[-1,-1];

\>function d1(x,y):=sqrt((x-A[1])^2+(y-A[2])^2)

\>fcontour("d1",xmin=-2,xmax=0,ymin=-2,ymax=0,hue=1, ...  
\>   title="If you see ellipses, please set your window square"):


![images/TugasAplikom7Alvina25030630110-120.png](images/TugasAplikom7Alvina25030630110-120.png)

dan grafiknya juga cukup sederhana: bagian atas sebuah kerucut:


\>plot3d("d1",xmin=-2,xmax=0,ymin=-2,ymax=0):


![images/TugasAplikom7Alvina25030630110-121.png](images/TugasAplikom7Alvina25030630110-121.png)

Tentu saja nilai minimum 0 dicapai di A.


## Dua Titik

Sekarang kita lihat fungsi MA+MB dengan A dan B dua titik tetap. Sudah
menjadi "fakta yang terkenal" bahwa kurva-kurva levelnya berupa ellips
dengan titik fokus A dan B; kecuali nilai minimum AB yang bernilai
konstan pada ruas garis [AB]:


\>B=[1,-1];

\>function d2(x,y):=d1(x,y)+sqrt((x-B[1])^2+(y-B[2])^2)

\>fcontour("d2",xmin=-2,xmax=2,ymin=-3,ymax=1,hue=1):


![images/TugasAplikom7Alvina25030630110-122.png](images/TugasAplikom7Alvina25030630110-122.png)

Grafiknya lebih menarik:


\>plot3d("d2",xmin=-2,xmax=2,ymin=-3,ymax=1):


![images/TugasAplikom7Alvina25030630110-123.png](images/TugasAplikom7Alvina25030630110-123.png)

Pembatasan pada garis (AB) lebih terkenal:


\>plot2d("abs(x+1)+abs(x-1)",xmin=-3,xmax=3):


![images/TugasAplikom7Alvina25030630110-124.png](images/TugasAplikom7Alvina25030630110-124.png)

## Tiga Titik

Sekarang keadaannya tidak sesederhana tadi: Agak kurang dikenal bahwa MA+MB+MC mencapai
minimum di satu titik pada bidang, tetapi menentukan titik itu tidak sederhana:


1) Jika salah satu sudut segitiga ABC lebih dari 120° (misalnya di A), maka minimum dicapai
tepat di titik tersebut (yaitu AB+AC).


Contoh:


\>C=[-4,1];

\>function d3(x,y):=d2(x,y)+sqrt((x-C[1])^2+(y-C[2])^2)

\>plot3d("d3",xmin=-5,xmax=3,ymin=-4,ymax=4);

\>insimg;


![images/TugasAplikom7Alvina25030630110-125.png](images/TugasAplikom7Alvina25030630110-125.png)

\>fcontour("d3",xmin=-4,xmax=1,ymin=-2,ymax=2,hue=1,title="The minimum is on A");

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>insimg;


![images/TugasAplikom7Alvina25030630110-126.png](images/TugasAplikom7Alvina25030630110-126.png)

2) Tetapi jika semua sudut segitiga ABC kurang dari 120°, minimum berada di titik F di dalam
segitiga, yaitu satu-satunya titik yang melihat sisi-sisi ABC dengan sudut yang sama
(masing-masing 120°):


\>C=[-0.5,1];

\>plot3d("d3",xmin=-2,xmax=2,ymin=-2,ymax=2):


![images/TugasAplikom7Alvina25030630110-127.png](images/TugasAplikom7Alvina25030630110-127.png)

\>fcontour("d3",xmin=-2,xmax=2,ymin=-2,ymax=2,hue=1,title="The Fermat point");

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>insimg;


![images/TugasAplikom7Alvina25030630110-128.png](images/TugasAplikom7Alvina25030630110-128.png)

Merealisasikan gambar di atas dengan perangkat lunak geometri
merupakan kegiatan yang menarik; misalnya, saya mengenal sebuah
perangkat lunak yang ditulis dalam Java yang memiliki perintah "garis
kontur"...


Semua hal di atas ditemukan oleh seorang hakim Prancis bernama Pierre
de Fermat; ia menulis surat kepada sesama peminat matematika seperti
pastor Marin Mersenne dan Blaise Pascal (yang menurut teks aslinya
bekerja di bidang pajak penghasilan). Jadi, titik tunggal F sehingga
FA+FB+FC minimum disebut titik Fermat segitiga. Namun tampaknya
beberapa tahun sebelumnya, orang Italia Torricelli telah menemukan
titik ini lebih dulu daripada Fermat! Bagaimanapun, tradisinya adalah
menandai titik ini dengan F...


## Empat Titik

Langkah berikutnya adalah menambahkan titik keempat D dan mencoba
meminimumkan MA+MB+MC+MD; misalkan Anda seorang operator TV kabel dan
ingin mencari di lahan mana antena harus dipasang agar dapat melayani
empat desa dengan kabel sependek mungkin!


\>D=[1,1];

\>function d4(x,y):=d3(x,y)+sqrt((x-D[1])^2+(y-D[2])^2)

\>plot3d("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5):


![images/TugasAplikom7Alvina25030630110-129.png](images/TugasAplikom7Alvina25030630110-129.png)

\>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);

\>P=(A\_B\_C\_D)'; plot2d(P[1],P[2],points=1,add=1,color=12);

\>insimg;


![images/TugasAplikom7Alvina25030630110-130.png](images/TugasAplikom7Alvina25030630110-130.png)

Masih ada minimum, dan minimum itu tidak dicapai di titik-titik sudut A, B, C, maupun D:


\>function f(x):=d4(x[1],x[2])

\>neldermin("f",[0.2,0.2])


    [0.142858,  0.142857]

Tampaknya pada kasus ini, koordinat titik optimum berupa bilangan rasional atau hampir
rasional...


Sekarang ABCD berupa persegi, sehingga kita harapkan titik optimumnya adalah pusat ABCD:


\>C=[-1,1];

\>plot3d("d4",xmin=-1,xmax=1,ymin=-1,ymax=1):


![images/TugasAplikom7Alvina25030630110-131.png](images/TugasAplikom7Alvina25030630110-131.png)

\>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);

\>P=(A\_B\_C\_D)'; plot2d(P[1],P[2],add=1,color=12,points=1);

\>insimg;


![images/TugasAplikom7Alvina25030630110-132.png](images/TugasAplikom7Alvina25030630110-132.png)

## Penjelasan Hasil Contoh 6

Level fungsi jarak ke satu titik adalah lingkaran (grafiknya kerucut);
jumlah jarak ke dua titik memiliki level berupa ellips dengan fokus A
dan B, minimum konstan sebesar AB pada ruas AB; pada tiga titik
minimum dicapai di titik Fermat (atau di titik sudut jika ada sudut &gt;
120°). Untuk empat titik A(-1,-1), B(1,-1), C(-0,5; 1), D(1,1) minimum
numerik ditemukan di sekitar (0,1429; 0,1429) = (1/7, 1/7), bukan di
salah satu titik sudut. Untuk persegi, minimum berada di pusat persegi
(0,0) seperti yang diharapkan.


# Contoh 7: Bola Dandelin dengan Povray

## Uraian Materi

Teorema Dandelin: jika sebuah kerucut dipotong oleh bidang dan di
dalam kerucut diletakkan dua bola yang menyinggung kerucut dan
menyinggung bidang tersebut (satu di atas dan satu di bawah bidang),
maka titik-titik singgung kedua bola dengan bidang adalah fokus-fokus
ellips irisan kerucut dan bidang. Hal ini dibuktikan karena jumlah
jarak titik pada ellips ke kedua fokus sama dengan panjang ruas garis
pelukis kerucut di antara kedua lingkaran singgung, yang konstan.


Anda dapat menjalankan demonstrasi ini jika Povray terpasang dan
pvengine.exe berada pada path program.


Pertama kita hitung jari-jari bola-bola tersebut.


Jika Anda melihat gambar di bawah, Anda akan melihat bahwa kita
memerlukan dua lingkaran yang menyinggung kedua garis pembentuk
kerucut, dan satu garis yang membentuk bidang yang memotong kerucut.


Untuk ini kita gunakan file geometry.e milik Euler.


\>load geometry;


Pertama, dua garis pembentuk kerucut.


\>g1 &= lineThrough([0,0],[1,a])


    
                                 [- a, 1, 0]
    

\>g2 &= lineThrough([0,0],[-1,a])


    
                                [- a, - 1, 0]
    

Kemudian garis ketiga.


\>g &= lineThrough([-1,0],[1,1])


    
                                 [- 1, 2, 1]
    

Kita gambar semua yang sudah ada sejauh ini.


\>setPlotRange(-1,1,0,2);

\>color(black); plotLine(g(),"")

\>a:=2; color(blue); plotLine(g1(),""), plotLine(g2(),""):


![images/TugasAplikom7Alvina25030630110-133.png](images/TugasAplikom7Alvina25030630110-133.png)

Sekarang kita ambil sebuah titik umum pada sumbu-y.


\>P &= [0,u]


    
                                    [0, u]
    

Hitung jaraknya ke g1.


\>d1 &= distance(P,projectToLine(P,g1)); $d1


$$\sqrt{\left(\frac{a^2\,u}{a^2+1}-u\right)^2+\frac{a^2\,u^2}{\left(a
 ^2+1\right)^2}}$$Hitung jaraknya ke g.


\>d &= distance(P,projectToLine(P,g)); $d


$$\sqrt{\left(\frac{u+2}{5}-u\right)^2+\frac{\left(2\,u-1\right)^2}{
 25}}$$Dan cari pusat kedua lingkaran, yaitu ketika kedua jarak sama.


\>sol &= solve(d1^2=d^2,u); $sol


$$\left[ u=\frac{-\sqrt{5}\,\sqrt{a^2+1}+2\,a^2+2}{4\,a^2-1} , u=
 \frac{\sqrt{5}\,\sqrt{a^2+1}+2\,a^2+2}{4\,a^2-1} \right] $$Ada dua solusi.


Kita evaluasi solusi-solusi simbolik tersebut, dan cari kedua pusat serta kedua jarak
(jari-jari).


\>u := sol()


    [0.333333,  1]

\>dd := d()


    [0.149071,  0.447214]

Gambar lingkaran-lingkaran tersebut pada gambar.


\>color(red);

\>plotCircle(circleWithCenter([0,u[1]],dd[1]),"");

\>plotCircle(circleWithCenter([0,u[2]],dd[2]),"");

\>insimg;


![images/TugasAplikom7Alvina25030630110-137.png](images/TugasAplikom7Alvina25030630110-137.png)

## Menggambar dengan Povray

Selanjutnya kita gambar semuanya dengan Povray. Perhatikan bahwa Anda dapat mengubah
perintah apa pun dalam rangkaian perintah Povray berikut, lalu menjalankan ulang semua
perintah dengan Shift-Return.


Pertama kita panggil fungsi-fungsi povray.


\>load povray;

\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

Kita atur adegan (scene) dengan sesuai.


\>povstart(zoom=11,center=[0,0,0.5],height=10°,angle=140°);


Selanjutnya kita tulis kedua bola ke file Povray.


\>writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));

\>writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));


Dan kerucutnya, transparan.


\>writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));


Kita buat bidang yang dibatasi oleh kerucut.


\>gp=g();

\>pc=povcone([0,0,0],0,[0,0,a],1,"");

\>vp=[gp[1],0,gp[2]]; dp=gp[3];

\>writeln(povplane(vp,dp,povlook(blue,0.5),pc));


Sekarang kita buat dua titik pada lingkaran, yaitu tempat bola menyinggung kerucut.


\>function turnz(v) := return [-v[2],v[1],v[3]]

\>P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);

\>writeln(povpoint(P1,povlook(yellow)));

\>P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);

\>writeln(povpoint(P2,povlook(yellow)));


Kemudian kita buat dua titik tempat bola menyinggung bidang. Kedua titik ini adalah fokus
ellips.


\>P3=projectToLine([0,u[1]],g()); P3=[P3[1],0,P3[2]];

\>writeln(povpoint(P3,povlook(yellow)));

\>P4=projectToLine([0,u[2]],g()); P4=[P4[1],0,P4[2]];

\>writeln(povpoint(P4,povlook(yellow)));


Selanjutnya kita hitung titik potong P1P2 dengan bidang.


\>t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)\*(P2-P1);

\>writeln(povpoint(P5,povlook(yellow)));


Kita hubungkan titik-titik dengan ruas garis.


\>writeln(povsegment(P1,P2,povlook(yellow)));

\>writeln(povsegment(P5,P3,povlook(yellow)));

\>writeln(povsegment(P5,P4,povlook(yellow)));


Sekarang kita buat pita abu-abu, tempat bola menyinggung kerucut.


\>pcw=povcone([0,0,0],0,[0,0,a],1.01);

\>pc1=povcylinder([0,0,P1[3]-defaultpointsize/2],[0,0,P1[3]+defaultpointsize/2],1);

\>writeln(povintersection([pcw,pc1],povlook(gray)));

\>pc2=povcylinder([0,0,P2[3]-defaultpointsize/2],[0,0,P2[3]+defaultpointsize/2],1);

\>writeln(povintersection([pcw,pc2],povlook(gray)));


Jalankan program Povray.


\>povend();


![images/TugasAplikom7Alvina25030630110-138.png](images/TugasAplikom7Alvina25030630110-138.png)

Untuk memperoleh anaglif dari gambar ini, kita perlu memasukkan semuanya ke dalam sebuah
fungsi scene. Fungsi ini akan digunakan dua kali nanti.


\>function scene () ...


    global a,u,dd,g,g1,defaultpointsize;
    writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));
    writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));
    writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));
    gp=g();
    pc=povcone([0,0,0],0,[0,0,a],1,"");
    vp=[gp[1],0,gp[2]]; dp=gp[3];
    writeln(povplane(vp,dp,povlook(blue,0.5),pc));
    P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);
    writeln(povpoint(P1,povlook(yellow)));
    P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);
    writeln(povpoint(P2,povlook(yellow)));
    P3=projectToLine([0,u[1]],g()); P3=[P3[1],0,P3[2]];
    writeln(povpoint(P3,povlook(yellow)));
    P4=projectToLine([0,u[2]],g()); P4=[P4[1],0,P4[2]];
    writeln(povpoint(P4,povlook(yellow)));
    t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)*(P2-P1);
    writeln(povpoint(P5,povlook(yellow)));
    writeln(povsegment(P1,P2,povlook(yellow)));
    writeln(povsegment(P5,P3,povlook(yellow)));
    writeln(povsegment(P5,P4,povlook(yellow)));
    pcw=povcone([0,0,0],0,[0,0,a],1.01);
    pc1=povcylinder([0,0,P1[3]-defaultpointsize/2],[0,0,P1[3]+defaultpointsize/2],1);
    writeln(povintersection([pcw,pc1],povlook(gray)));
    pc2=povcylinder([0,0,P2[3]-defaultpointsize/2],[0,0,P2[3]+defaultpointsize/2],1);
    writeln(povintersection([pcw,pc2],povlook(gray)));
    endfunction
</pre>
Anda memerlukan kacamata merah/cyan untuk menikmati efek berikut.


\>povanaglyph("scene",zoom=11,center=[0,0,0.5],height=10°,angle=140°);


![images/TugasAplikom7Alvina25030630110-139.png](images/TugasAplikom7Alvina25030630110-139.png)

## Penjelasan Hasil Contoh 7

Dua lingkaran pada penampang kerucut yang menyinggung kedua garis
pembentuk kerucut dan garis bidang ditemukan dengan menyamakan jarak
pusat (0,u) ke garis g1 dan ke garis g. Terdapat dua solusi: u=1/3
dengan jari-jari 0,1491 (bola kecil) dan u=1 dengan jari-jari 0,4472
(bola besar). Kedua bola ini yang digambar dengan Povray (merah),
bersama kerucut (abu-abu), bidang (biru), titik-titik singgung
(kuning) yang merupakan fokus ellips.


# Contoh 8: Geometri Bumi

## Uraian Materi

Pada permukaan bola, jarak terpendek dua titik adalah panjang busur
lingkaran besar. Posisi geografis dinyatakan dengan lintang
(utara/selatan) dan bujur (timur/barat). Jumlah sudut segitiga bola
melebihi 180°, dan kelebihan sudut (eksses) E berkaitan dengan luas
segitiga bola.


Pada notebook ini, kita akan melakukan beberapa perhitungan pada bola.
Fungsi-fungsinya terdapat dalam file "spherical.e" di folder examples.
Kita perlu memanggil file tersebut terlebih dahulu.


\>load "spherical.e";


Untuk memasukkan posisi geografis, kita gunakan vektor dengan dua koordinat dalam radian
(utara dan timur; nilai negatif untuk selatan dan barat). Berikut ini adalah koordinat
Kampus FMIPA UNY.


\>FMIPA=[rad(-7,-46.467),rad(110,23.05)]


    [-0.13569,  1.92657]

Posisi ini dapat dicetak dengan sposprint (spherical position print).


\>sposprint(FMIPA) // posisi garis lintang dan garis bujur FMIPA UNY


    S 7°46.467' E 110°23.050'

Mari kita tambahkan dua kota lagi, yaitu Solo dan Semarang.


\>Solo=[rad(-7,-34.333),rad(110,49.683)]; Semarang=[rad(-6,-59.05),rad(110,24.533)];

\>sposprint(Solo), sposprint(Semarang),


    S 7°34.333' E 110°49.683'
    S 6°59.050' E 110°24.533'

Pertama kita hitung vektor dari satu titik ke titik lain pada bola ideal. Vektor ini
berbentuk [arah,jarak] dalam radian. Untuk menghitung jarak di bumi, kita kalikan dengan
jari-jari bumi pada lintang 7°.


\>br=svector(FMIPA,Solo); degprint(br[1]), br[2]\*rearth(7°)-\>km // perkiraan jarak FMIPA-Solo


    65°20'26.60''
    53.8945384608

Ini adalah hampiran yang baik. Rutin-rutin berikut menggunakan hampiran yang lebih baik
lagi. Pada jarak sependek ini hasilnya hampir sama.


\>esdist(FMIPA,Semarang)-\>" km" // perkiraan jarak FMIPA-Semarang


    Commands must be separated by semicolon or comma!
    Found:  // perkiraan jarak FMIPA-Semarang (character 32)
    You can disable this in the Options menu.
    Error in:
    esdist(FMIPA,Semarang)-&gt;" km" // perkiraan jarak FMIPA-Semaran ...
                                 ^

Ada fungsi untuk arah (heading) yang memperhitungkan bentuk bumi yang elips. Sekali lagi,
kita cetak dengan cara yang lebih lanjut.


\>sdegprint(esdir(FMIPA,Solo))


         65.34°

Jumlah sudut sebuah segitiga pada bola melebihi 180°.


\>asum=sangle(Solo,FMIPA,Semarang)+sangle(FMIPA,Solo,Semarang)+sangle(FMIPA,Semarang,Solo); degprint(asum)


    180°0'10.77''

Hal ini dapat digunakan untuk menghitung luas segitiga. Catatan: Untuk segitiga kecil,
hasilnya tidak akurat karena galat pengurangan pada asum-pi.


\>(asum-pi)\*rearth(48°)^2-\>" km^2" // perkiraan luas segitiga FMIPA-Solo-Semarang


    Commands must be separated by semicolon or comma!
    Found:  // perkiraan luas segitiga FMIPA-Solo-Semarang (character 32)
    You can disable this in the Options menu.
    Error in:
    (asum-pi)*rearth(48°)^2-&gt;" km^2" // perkiraan luas segitiga FM ...
                                    ^

Ada fungsi untuk ini, yang menggunakan lintang rata-rata segitiga untuk menghitung jari-jari
bumi, dan menangani galat pembulatan untuk segitiga yang sangat kecil.


\>esarea(Solo,FMIPA,Semarang)-\>" km^2", //perkiraan yang sama dengan fungsi esarea()


    2123.64310526 km^2

Kita juga dapat menambahkan vektor pada posisi. Sebuah vektor memuat arah dan jarak,
keduanya dalam radian. Untuk memperoleh vektor kita gunakan svector. Untuk menambahkan
vektor pada posisi kita gunakan saddvector.


\>v=svector(FMIPA,Solo); sposprint(saddvector(FMIPA,v)), sposprint(Solo),


    S 7°34.333' E 110°49.683'
    S 7°34.333' E 110°49.683'

Fungsi-fungsi ini mengasumsikan bola ideal. Hal yang sama pada bumi (elipsoid).


\>sposprint(esadd(FMIPA,esdir(FMIPA,Solo),esdist(FMIPA,Solo))), sposprint(Solo),


    S 7°34.333' E 110°49.683'
    S 7°34.333' E 110°49.683'

Mari kita beralih ke contoh yang lebih besar, yaitu Tugu Jogja dan Monas Jakarta
(menggunakan Google Earth untuk mencari koordinatnya).


\>Tugu=[-7.7833°,110.3661°]; Monas=[-6.175°,106.811944°];

\>sposprint(Tugu), sposprint(Monas)


    S 7°46.998' E 110°21.966'
    S 6°10.500' E 106°48.717'

Menurut Google Earth, jaraknya 429,66 km. Kita memperoleh hampiran yang baik.


\>esdist(Tugu,Monas)-\>" km" // perkiraan jarak Tugu Jogja - Monas Jakarta


    Commands must be separated by semicolon or comma!
    Found:  // perkiraan jarak Tugu Jogja - Monas Jakarta (character 32)
    You can disable this in the Options menu.
    Error in:
    esdist(Tugu,Monas)-&gt;" km" // perkiraan jarak Tugu Jogja - Mona ...
                             ^

Arahnya sama dengan yang dihitung di Google Earth.


\>degprint(esdir(Tugu,Monas))


    294°17'2.85''

Namun, kita tidak lagi memperoleh posisi tujuan yang tepat jika kita menambahkan arah dan
jarak pada posisi semula. Hal ini karena kita tidak menghitung fungsi inversnya secara
eksak, tetapi menggunakan hampiran jari-jari bumi sepanjang lintasan.


\>sposprint(esadd(Tugu,esdir(Tugu,Monas),esdist(Tugu,Monas)))


    S 6°10.500' E 106°48.717'

Namun galatnya tidak besar.


\>sposprint(Monas),


    S 6°10.500' E 106°48.717'

Tentu saja kita tidak dapat berlayar dengan arah yang sama dari satu tempat ke tempat lain
jika ingin menempuh lintasan terpendek. Bayangkan Anda terbang ke arah timur laut dari
sebarang titik di bumi. Anda akan berputar spiral menuju kutub utara. Lingkaran besar tidak
mengikuti arah yang konstan!


Perhitungan berikut menunjukkan bahwa kita akan jauh dari tujuan yang benar jika menggunakan
arah yang sama selama perjalanan.


\>dist=esdist(Tugu,Monas); hd=esdir(Tugu,Monas);


Sekarang kita tambahkan 10 kali sepersepuluh jarak, menggunakan arah ke Monas yang kita
peroleh di Tugu.


\>p=Tugu; loop 1 to 10; p=esadd(p,hd,dist/10); end;


Hasilnya jauh meleset.


\>sposprint(p), skmprint(esdist(p,Monas))


    S 6°11.250' E 106°48.372'
         1.529km

Sebagai contoh lain, ambil dua titik di bumi pada lintang yang sama.


\>P1=[30°,10°]; P2=[30°,50°];


Lintasan terpendek dari P1 ke P2 bukanlah lingkaran lintang 30°, melainkan lintasan yang
lebih pendek yang berawal 10° lebih ke utara di P1.


\>sdegprint(esdir(P1,P2))


         79.69°

Tetapi, jika kita mengikuti arah kompas ini, kita akan berputar spiral menuju kutub utara!
Jadi kita harus menyesuaikan arah di sepanjang perjalanan. Untuk keperluan kasar, kita
sesuaikan arahnya setiap 1/10 jarak total.


\>p=P1;  dist=esdist(P1,P2); ...  
\>     loop 1 to 10; dir=esdir(p,P2); sdegprint(dir), p=esadd(p,dir,dist/10); end;


         79.69°
         81.67°
         83.71°
         85.78°
         87.89°
         90.00°
         92.12°
         94.22°
         96.29°
         98.33°

Jaraknya belum tepat, karena kita menambahkan sedikit galat jika mengikuti arah yang sama
terlalu lama.


\>skmprint(esdist(p,P2))


         0.203km

Kita memperoleh hampiran yang baik jika kita menyesuaikan arah setiap 1/100 jarak total dari
Tugu ke Monas.


\>p=Tugu; dist=esdist(Tugu,Monas); ...  
\>     loop 1 to 100; p=esadd(p,esdir(p,Monas),dist/100); end;

\>skmprint(esdist(p,Monas))


         0.000km

Untuk keperluan navigasi, kita dapat memperoleh barisan posisi GPS sepanjang lingkaran besar
menuju Monas dengan fungsi navigate.


\>load spherical; v=navigate(Tugu,Monas,10); ...  
\>     loop 1 to rows(v); sposprint(v[#]), end;


    S 7°46.998' E 110°21.966'
    S 7°37.422' E 110°0.573'
    S 7°27.829' E 109°39.196'
    S 7°18.219' E 109°17.834'
    S 7°8.592' E 108°56.488'
    S 6°58.948' E 108°35.157'
    S 6°49.289' E 108°13.841'
    S 6°39.614' E 107°52.539'
    S 6°29.924' E 107°31.251'
    S 6°20.219' E 107°9.977'
    S 6°10.500' E 106°48.717'

Kita tulis sebuah fungsi yang menggambar bumi, kedua posisi, dan posisi-posisi di antaranya.


\>function testplot ...


    useglobal;
    plotearth;
    plotpos(Tugu,"Tugu Jogja"); plotpos(Monas,"Tugu Monas");
    plotposline(v);
    endfunction
</pre>
Sekarang gambar semuanya.


\>plot3d("testplot",angle=25, height=6,\>own,\>user,zoom=4):


![images/TugasAplikom7Alvina25030630110-140.png](images/TugasAplikom7Alvina25030630110-140.png)

Atau gunakan plot3d untuk memperoleh tampilan anaglif. Hasilnya tampak sangat bagus dengan
kacamata merah/cyan.


\>plot3d("testplot",angle=25,height=6,distance=5,own=1,anaglyph=1,zoom=4):


![images/TugasAplikom7Alvina25030630110-141.png](images/TugasAplikom7Alvina25030630110-141.png)

## Penjelasan Hasil Contoh 8

Jarak FMIPA UNY ke Solo sekitar 53,9 km (arah 65°20') dan ke Semarang
sekitar 88,0 km. Jarak Tugu Jogja ke Monas menurut perhitungan
elipsoid adalah 431,57 km (Google Earth: 429,66 km), dengan arah awal
294°17'. Jika arah awal dipertahankan sepanjang perjalanan, kita
meleset sekitar 1,5 km dari tujuan; jika arah disesuaikan tiap 1/100
jarak, galat menjadi 0,000 km. Hal ini membuktikan bahwa lintasan
terpendek (lingkaran besar) tidak berarah konstan. Luas segitiga
FMIPA-Solo-Semarang sekitar 2123,6 km^2.


## Latihan

1. Gambarlah segi-n beraturan jika diketahui titik pusat O, n, dan
jarak titik pusat ke titik-titik sudut segi-n tersebut (jari-jari
lingkaran luar segi-n), r.


Petunjuk:


* 
Besar sudut pusat yang menghadap masing-masing sisi segi-n adalah
* (360/n).

* 
Titik-titik sudut segi-n merupakan perpotongan lingkaran luar segi-n
* dan garis-garis yang melalui pusat dan saling membentuk sudut sebesar
* kelipatan (360/n).

* 
Untuk n ganjil, pilih salah satu titik sudut adalah di atas.

* 
Untuk n genap, pilih 2 titik di kanan dan kiri lurus dengan titik
* pusat.

* 
Anda dapat menggambar segi-3, 4, 5, 6, 7, dst beraturan.


2. Gambarlah suatu parabola yang melalui 3 titik yang diketahui.


Petunjuk:


- Misalkan persamaan parabolanya y= ax^2+bx+c.


- Substitusikan koordinat titik-titik yang diketahui ke persamaan
tersebut.


- Selesaikan SPL yang terbentuk untuk mendapatkan nilai-nilai a, b, c.


3. Gambarlah suatu segi-4 yang diketahui keempat titik sudutnya,
misalnya A, B, C, D.


- Tentukan apakah segi-4 tersebut merupakan segi-4 garis singgung
(sisi-sisinya merupakan garis singgung lingkaran yang sama yakni
lingkaran dalam segi-4 tersebut).


- Suatu segi-4 merupakan segi-4 garis singgung apabila keempat garis
bagi sudutnya bertemu di satu titik.


- Jika segi-4 tersebut merupakan segi-4 garis singgung, gambar
lingkaran dalamnya.


- Tunjukkan bahwa syarat suatu segi-4 merupakan segi-4 garis singgung
apabila hasil kali panjang sisi-sisi yang berhadapan sama.


4. Gambarlah suatu ellips jika diketahui kedua titik fokusnya,
misalnya P dan Q. Ingat ellips dengan fokus P dan Q adalah tempat
kedudukan titik-titik yang jumlah jarak ke P dan ke Q selalu sama
(konstan).


5. Gambarlah suatu hiperbola jika diketahui kedua titik fokusnya,
misalnya P dan Q. Ingat hiperbola dengan fokus P dan Q adalah tempat
kedudukan titik-titik yang selisih jarak ke P dan ke Q selalu sama
(konstan).


# Penyelesaian Latihan

Catatan: perintah-perintah di bawah ini ditulis untuk dijalankan di
EMT dengan menekan ENTER pada tiap baris. Nilai-nilai hasil yang
tercantum telah diverifikasi secara terpisah dengan perhitungan
numerik. Gunakan nama variabel yang berbeda dari variabel simbolik
sebelumnya agar tidak bentrok.


## Latihan 1: Segi-n beraturan

Titik-titik sudut segi-n beraturan dengan pusat O dan jari-jari
lingkaran luar r adalah titik-titik pada lingkaran dengan sudut pusat
kelipatan 360/n. Untuk n ganjil titik pertama di atas (sudut 90°),
untuk n genap titik pertama di kanan (sudut 0°).


\>function gambarSegiN (O,n,r) ...


      if mod(n,2)==1; t0=pi/2; else; t0=0; endif;
      setPlotRange(O[1]-1.4*r,O[1]+1.4*r,O[2]-1.4*r,O[2]+1.4*r);
      plotCircle(circleWithCenter(O,r),"");
      plotPoint(O,"O");
      for k=0 to n-1;
        V=O+r*[cos(t0+2*pi*k/n),sin(t0+2*pi*k/n)];
        W=O+r*[cos(t0+2*pi*(k+1)/n),sin(t0+2*pi*(k+1)/n)];
        plotSegment(V,W,""); plotSegment(O,V,"");
      end;
    endfunction
</pre>
\>gambarSegiN([0,0],3,3):


![images/TugasAplikom7Alvina25030630110-142.png](images/TugasAplikom7Alvina25030630110-142.png)

\>gambarSegiN([0,0],4,3):


![images/TugasAplikom7Alvina25030630110-143.png](images/TugasAplikom7Alvina25030630110-143.png)

\>gambarSegiN([0,0],5,3):


![images/TugasAplikom7Alvina25030630110-144.png](images/TugasAplikom7Alvina25030630110-144.png)

\>gambarSegiN([0,0],6,3):


![images/TugasAplikom7Alvina25030630110-145.png](images/TugasAplikom7Alvina25030630110-145.png)

\>gambarSegiN([0,0],7,3):


![images/TugasAplikom7Alvina25030630110-146.png](images/TugasAplikom7Alvina25030630110-146.png)

\>gambarSegiN([0,0],8,3):


![images/TugasAplikom7Alvina25030630110-147.png](images/TugasAplikom7Alvina25030630110-147.png)

Fungsi gambarSegiN menggambar lingkaran luar, jari-jari ke setiap titik sudut, dan sisi-sisi
segi-n. Panjang sisi segi-n beraturan adalah 2 r sin(180°/n); misalnya untuk n=6 dan r=3
panjang sisinya 3 (sama dengan jari-jari, karena segi-6 tersusun dari 6 segitiga sama sisi),
yang dapat diperiksa dengan perintah di bawah.


\>2\*3\*sin(180°/6)


    3

\>V1=[3,0]; V2=3\*[cos(60°),sin(60°)]; distance(V1,V2) // sisi segi-6 = 3


    3

## Latihan 2: Parabola melalui tiga titik

Misalkan parabola y=ax^2+bx+c melalui A(0,3), B(1,2), C(3,6). Substitusi ketiga titik
menghasilkan sistem persamaan linear (SPL) tiga persamaan dengan tiga bilangan tak diketahui
a, b, c.


\>x1=0; y1=3; x2=1; y2=2; x3=3; y3=6; // tiga titik yang diketahui

\>M=[x1^2,x1,1; x2^2,x2,1; x3^2,x3,1]; // matriks koefisien

\>v=[y1;y2;y3]; // ruas kanan

\>koef=(M\\v)'  // penyelesaian SPL: [a,b,c]


    [1,  -2,  3]

\>ka=koef[1]; kb=koef[2]; kc=koef[3];

\>&solve([pa\*0^2+pb\*0+pc=3,pa\*1^2+pb\*1+pc=2,pa\*3^2+pb\*3+pc=6],[pa,pb,pc]) // cara simbolik


    
                         [[pa = 1, pb = - 2, pc = 3]]
    

\>function f(x) := ka\*x^2+kb\*x+kc

\>setPlotRange(-2,5,-1,8); plotPoint([x1,y1],"A"); plotPoint([x2,y2],"B"); plotPoint([x3,y3],"C");

\>plot2d("f(x)",-1.2,4.2,add=1):


![images/TugasAplikom7Alvina25030630110-148.png](images/TugasAplikom7Alvina25030630110-148.png)

Hasilnya a=1, b=-2, c=3, sehingga parabola tersebut adalah y=x^2-2x+3 = (x-1)^2+2 dengan
titik puncak (1,2). Pemeriksaan: f(0)=3, f(1)=2, f(3)=6. Karena a=1 maka parameter fokus
p=1/(4a)=1/4; fokusnya F(1; 2,25) dan direktriksnya y=1,75. Untuk titik C(3,6): jarak ke F =
akar(4+14,0625)=4,25 dan jarak ke direktriks = 6-1,75=4,25 (sama, sesuai definisi parabola).


\>plotPoint([1,2.25],"F"); plotLine(lineThrough([0,1.75],[1,1.75]),"direktriks"):


![images/TugasAplikom7Alvina25030630110-149.png](images/TugasAplikom7Alvina25030630110-149.png)

\>distance([3,6],[1,2.25]), 6-1.75


    4.25
    4.25

## Latihan 3: Segi-4 garis singgung

Segi-4 garis singgung adalah segi-4 yang keempat sisinya menyinggung satu lingkaran
(lingkaran dalam). Syarat perlu dan cukup: keempat garis bagi sudutnya bertemu di satu
titik, yaitu pusat lingkaran dalam. Teorema Pitot: pada segi-4 garis singgung, jumlah
panjang sisi-sisi yang berhadapan sama, AB+CD=BC+DA.


Pembuktian (Pitot): misalkan lingkaran dalam menyinggung AB, BC, CD, DA di titik-titik K, L,
M, N. Panjang garis singgung dari satu titik ke lingkaran sama: AK=AN=w, BK=BL=x, CL=CM=y,
DM=DN=z. Maka AB+CD=(w+x)+(y+z) dan BC+DA=(x+y)+(z+w), sehingga keduanya sama dengan
w+x+y+z. Sebaliknya, jika AB+CD=BC+DA pada segi-4 cembung, maka ada lingkaran yang
menyinggung keempat sisinya.


Algoritma di EMT: (1) buat garis bagi sudut di A dan di B, (2) titik potongnya P, (3) hitung
jarak P ke keempat sisi. Jika keempat jarak sama, P juga terletak pada dua garis bagi
lainnya sehingga segi-4 tersebut garis singgung dan lingkaran dalamnya berpusat di P dengan
jari-jari jarak tersebut.


\>function cekSegi4 (A,B,C,D) ...


      ga=angleBisector(D,A,B); gb=angleBisector(A,B,C);
      P=lineIntersection(ga,gb);
      d1=distance(P,projectToLine(P,lineThrough(A,B)));
      d2=distance(P,projectToLine(P,lineThrough(B,C)));
      d3=distance(P,projectToLine(P,lineThrough(C,D)));
      d4=distance(P,projectToLine(P,lineThrough(D,A)));
      return [d1,d2,d3,d4]
    endfunction
</pre>
Contoh (a): segi-4 yang dibangun dari empat garis singgung lingkaran berpusat O(0,0)
berjari-jari 2 di titik-titik berarah 20°, 110°, 200°, 300° (garis singgung ber-format
[a,b,c] adalah [cos t, sin t, 2]).


\>t=[20°,110°,200°,300°];

\>g1=[cos(t[1]),sin(t[1]),2]; g2=[cos(t[2]),sin(t[2]),2]; g3=[cos(t[3]),sin(t[3]),2]; g4=[cos(t[4]),sin(t[4]),2];

\>A=lineIntersection(g1,g2); B=lineIntersection(g2,g3); C=lineIntersection(g3,g4); D=lineIntersection(g4,g1);

\>A, B, C, D


    [1.19534,  2.56343]
    [-2.56343,  1.19534]
    [-1.06418,  -2.9238]
    [2.45336,  -0.892951]

\>cekSegi4(A,B,C,D)


    [2,  2,  2,  2]

\>distance(A,B)+distance(C,D), distance(B,C)+distance(D,A) // uji Pitot


    8.06170644754
    8.06170644754

\>setPlotRange(-5,5,-5,5); plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); plotPoint(D,"D");

\>plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,D,""); plotSegment(D,A,"");

\>plotCircle(circleWithCenter([0,0],2),"Lingkaran dalam"):


![images/TugasAplikom7Alvina25030630110-150.png](images/TugasAplikom7Alvina25030630110-150.png)

Keempat jarak sama dengan 2 (jari-jari lingkaran yang dirancang) dan AB+CD = BC+DA = 8,0617,
jadi segi-4 ini adalah segi-4 garis singgung dan lingkaran dalamnya digambar dengan pusat
O(0,0) dan r=2.


Contoh (b): A(0,0), B(6,0), C(5,4), D(1,3).


\>A=[0,0]; B=[6,0]; C=[5,4]; D=[1,3];

\>cekSegi4(A,B,C,D)


    [2.24871,  2.24871,  1.24302,  2.24871]

\>distance(A,B)+distance(C,D), distance(B,C)+distance(D,A)


    10.1231056256
    7.28538328579

Keempat jarak tidak sama (d3=1,243 berbeda dengan 2,2487) dan
AB+CD=10,123 tidak sama dengan BC+DA=7,285, sehingga segi-4 ini bukan
segi-4 garis singgung: ketiga garis bagi tidak bertemu di satu titik,
dan tidak ada lingkaran dalamnya.


## Latihan 4: Ellips dengan fokus P dan Q

Ellips adalah tempat kedudukan titik T dengan TP+TQ=2a (konstan). Jika
jarak kedua fokus 2c, maka b=sqrt(a^2-c^2). Ellips berpusat di titik
tengah PQ dengan sumbu mayor searah vektor PQ.


\>P=[-3,0]; Q=[3,0]; jml=10; // fokus dan jumlah jarak 2a

\>ae=jml/2; ce=distance(P,Q)/2; be=sqrt(ae^2-ce^2); // a=5, c=3, b=4

\>M=(P+Q)/2; u=normalize(Q-P); v=turnLeft(u); // pusat dan vektor-vektor sumbu

\>t=linspace(0,2\*pi,200);

\>X=M[1]+ae\*cos(t)\*u[1]+be\*sin(t)\*v[1]; Y=M[2]+ae\*cos(t)\*u[2]+be\*sin(t)\*v[2];

\>setPlotRange(-7,7,-5,5); plotPoint(P,"P"); plotPoint(Q,"Q"); plot2d(X,Y,add=1):


![images/TugasAplikom7Alvina25030630110-151.png](images/TugasAplikom7Alvina25030630110-151.png)

\>T=[X[30],Y[30]]; plotPoint(T,"T"); distance(T,P)+distance(T,Q) // harus 10


    10

Untuk P(-3,0), Q(3,0) dan jumlah jarak 10: a=5, c=3, b=4, sehingga
persamaan ellipsnya x^2/25 + y^2/16 = 1. Setiap titik T pada kurva
memenuhi TP+TQ=10, seperti diperlihatkan pada pemeriksaan di baris
terakhir. Anda dapat mengubah P, Q, dan jml (syaratnya jml &gt; jarak
PQ), lalu menekan ENTER kembali.


## Latihan 5: Hiperbola dengan fokus P dan Q

Hiperbola adalah tempat kedudukan titik T dengan |TP-TQ|=2a (konstan,
2a &lt; PQ). Jika jarak kedua fokus 2c, maka b=sqrt(c^2-a^2). Cabang
kanan: M + a cosh t u + b sinh t v, cabang kiri: M - a cosh t u + b
sinh t v. Asimtotnya melalui M dengan arah a u ± b v.


\>P=[-3,0]; Q=[3,0]; sel=4; // fokus dan selisih jarak 2a

\>ah=sel/2; ch=distance(P,Q)/2; bh=sqrt(ch^2-ah^2); // a=2, c=3, b=akar 5

\>M=(P+Q)/2; u=normalize(Q-P); v=turnLeft(u);

\>t=linspace(-1.8,1.8,200);

\>X1=M[1]+ah\*cosh(t)\*u[1]+bh\*sinh(t)\*v[1]; Y1=M[2]+ah\*cosh(t)\*u[2]+bh\*sinh(t)\*v[2]; // cabang kanan

\>X2=M[1]-ah\*cosh(t)\*u[1]+bh\*sinh(t)\*v[1]; Y2=M[2]-ah\*cosh(t)\*u[2]+bh\*sinh(t)\*v[2]; // cabang kiri

\>setPlotRange(-8,8,-6,6); plotPoint(P,"P"); plotPoint(Q,"Q");

\>plot2d(X1,Y1,add=1); plot2d(X2,Y2,add=1);

\>plotLine(lineWithDirection(M,ah\*u+bh\*v),""); plotLine(lineWithDirection(M,ah\*u-bh\*v),""):


![images/TugasAplikom7Alvina25030630110-152.png](images/TugasAplikom7Alvina25030630110-152.png)

\>T=[X1[150],Y1[150]]; plotPoint(T,"T"); abs(distance(T,P)-distance(T,Q)) // harus 4


    4

Untuk P(-3,0), Q(3,0) dan selisih jarak 4: a=2, c=3, b=akar(5),
persamaan x^2/4 - y^2/5 = 1, asimtot y = ± (akar 5 / 2) x. Titik T
pada cabang kanan memenuhi TP-TQ=4. * Soal Tambahan Terkait Materi
Geometri


## Soal A: Lingkaran Sembilan Titik

Teorema: pada sebarang segitiga, sembilan titik berikut terletak pada
satu lingkaran: tiga titik tengah sisi, tiga kaki garis tinggi, dan
tiga titik tengah ruas garis dari titik tinggi H ke titik-titik sudut.
Pusat lingkaran ini adalah titik tengah OH (O pusat lingkaran luar)
dan jari-jarinya R/2. Buktikan secara numerik untuk segitiga A(-1,-1),
B(2,0), C(1,2) pada Contoh 4.


\>A=[-1,-1]; B=[2,0]; C=[1,2];

\>Lc=circleThrough(A,B,C); O=getCircleCenter(Lc); R=getCircleRadius(Lc);

\>H=lineIntersection(perpendicular(A,lineThrough(B,C)),perpendicular(B,lineThrough(A,C)));

\>N=(O+H)/2; rN=R/2; // pusat dan jari-jari lingkaran sembilan titik

\>m1=(A+B)/2; m2=(B+C)/2; m3=(C+A)/2; // titik tengah sisi

\>f1=projectToLine(A,lineThrough(B,C)); f2=projectToLine(B,lineThrough(C,A)); f3=projectToLine(C,lineThrough(A,B)); // kaki tinggi

\>e1=(A+H)/2; e2=(B+H)/2; e3=(C+H)/2; // titik tengah AH, BH, CH

\>[distance(N,m1),distance(N,m2),distance(N,m3),distance(N,f1),distance(N,f2),distance(N,f3),distance(N,e1),distance(N,e2),distance(N,e3)]


    [0.910539,  0.910539,  0.910539,  0.910539,  0.910539,  0.910539,
    0.910539,  0.910539,  0.910539]

\>rN


    0.910539198856

\>setPlotRange(-3,3,-3,3); plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); plotPoint(H,"H"); plotPoint(N,"N");

\>plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,A,""); plotCircle(circleWithCenter(N,rN),"Lingkaran 9 titik"):


![images/TugasAplikom7Alvina25030630110-153.png](images/TugasAplikom7Alvina25030630110-153.png)

Kesembilan titik berjarak sama (0,910539) dari N=(25/28, 9/28), yaitu
tepat R/2 dengan R=1,82108. Jadi kesembilan titik terletak pada satu
lingkaran dengan pusat di tengah-tengah O dan H (pada garis Euler).


## Soal B: Teorema Ptolemeus

Teorema: pada segi-4 tali busur ABCD (keempat titik sudutnya pada satu
lingkaran), hasil kali diagonal sama dengan jumlah hasil kali
sisi-sisi yang berhadapan: AC*BD = AB*CD + BC*DA. Periksa untuk empat
titik pada lingkaran berjari-jari 5 berpusat di (0,0) dengan sudut
10°, 80°, 170°, 260°.


\>r=5; t=[10°,80°,170°,260°];

\>A=r\*[cos(t[1]),sin(t[1])]; B=r\*[cos(t[2]),sin(t[2])]; C=r\*[cos(t[3]),sin(t[3])]; D=r\*[cos(t[4]),sin(t[4])];

\>distance(A,B)\*distance(C,D)+distance(B,C)\*distance(D,A) // AB.CD+BC.DA


    98.4807753012

\>distance(A,C)\*distance(B,D) // AC.BD


    98.4807753012

\>setPlotRange(-6.5,6.5,-6.5,6.5); plotCircle(circleWithCenter([0,0],r),"");

\>plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); plotPoint(D,"D");

\>plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,D,""); plotSegment(D,A,"");

\>color(3); plotSegment(A,C,""); plotSegment(B,D,""); color(1):


![images/TugasAplikom7Alvina25030630110-154.png](images/TugasAplikom7Alvina25030630110-154.png)

Kedua ruas sama (98,4808), sesuai teorema Ptolemeus. Bila titik D
digeser ke luar lingkaran, kesamaan ini tidak lagi berlaku (hanya
berlaku ketidaksamaan AC*BD &lt; AB*CD+BC*DA), sehingga teorema ini dapat
dipakai sebagai uji apakah empat titik terletak pada satu lingkaran.


## Soal C: Titik Gergonne (Teorema Ceva)

Pada segitiga ABC, jika D, E, F adalah titik-titik singgung lingkaran
dalam dengan sisi BC, CA, AB, maka ketiga garis AD, BE, CF berpotongan
di satu titik, yang disebut titik Gergonne. Bukti dengan teorema Ceva:
karena panjang garis singgung dari satu titik sama, AF=AE, BF=BD,
CD=CE, sehingga (AF/FB)(BD/DC)(CE/EA)=1. Periksa untuk segitiga
A(1,0), B(0,1), C(2,2) pada Contoh 1.


\>A=[1,0]; B=[0,1]; C=[2,2];

\>P=lineIntersection(angleBisector(A,C,B),angleBisector(C,A,B)); // pusat lingkaran dalam

\>D=projectToLine(P,lineThrough(B,C)); E=projectToLine(P,lineThrough(C,A)); F=projectToLine(P,lineThrough(A,B));

\>G1=lineIntersection(lineThrough(A,D),lineThrough(B,E)); G2=lineIntersection(lineThrough(B,E),lineThrough(C,F));

\>G1, G2 // sama: titik Gergonne


    [0.781714,  0.781714]
    [0.781714,  0.781714]

\>distance(A,F)/distance(F,B)\*distance(B,D)/distance(D,C)\*distance(C,E)/distance(E,A) // =1 (Ceva)


    1

\>setPlotRange(-0.6,2.6,-0.6,2.6); plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C");

\>plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,A,"");

\>plotCircle(circleWithCenter(P,distance(P,D)),"");

\>color(3); plotSegment(A,D,""); plotSegment(B,E,""); plotSegment(C,F,""); color(1); plotPoint(G1,"G"):


![images/TugasAplikom7Alvina25030630110-155.png](images/TugasAplikom7Alvina25030630110-155.png)

Titik Gergonne G=(0,7817; 0,7817) diperoleh dari dua pasang garis yang
berbeda dengan hasil yang sama, dan hasil kali rasio Ceva bernilai 1.
Titik G terletak pada garis y=x karena segitiga ABC sama kaki.


# Kesimpulan

Dengan EMT, objek-objek geometri (titik, garis, lingkaran, segitiga,
kerucut, bola) dapat dihitung secara numerik maupun simbolik,
divisualisasikan, dan dieksplorasi dengan mengubah perintahnya.
Perhitungan simbolik (Maxima) memberi hasil eksak yang dapat dipakai
untuk pembuktian, sedangkan perhitungan numerik memudahkan pengecekan
dan penggambaran. Teorema-teorema klasik (garis Euler, lingkaran
sembilan titik, Ptolemeus, Pitot, Ceva, Heron, Dandelin, titik Fermat)
dapat diverifikasi dengan cara ini.


