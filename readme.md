# ALGORITMA

## CARA MEMINDAHKAN TEH DAN KOPI YANG BERADA DI GELAS YANG BERBEDA

1. MULAI
2. SIAPKAN GELAS KOSONG DENGAN VOLUME GELAS SAMA ATAU LEBIH DARI KOPI ATAU TEH
3. TUANGKAN ISI GELAS KOPI KEDALAM KELAS YANG KOSONG
4. TUANGKAN ISI GELAS TEH KEDALAM GELAS KOPI
5. TUNGKAN ISI DARI GELAS KOSONG KE GELAS TEH
6. SELESAI

## MENENTUKAN BILANGAN APAKAH GANJIL ATAU GENAP

1. MULAI
1. TENTUKAN BILANGAN YANG AKAN DIGUNAKAN
1. JIKA HASIL BILANGAN MODULUS 2 ADALAH NOL MAKA TAMPILKAN GENAP
1. JIKA TIDAK MAKA TAMPILKAN GANJIL
1. SELESAI

### FLOWCHART

```mermaid
flowchart LR
start@{ shape: "circ", label: "Start"}
input@{ shape: "lean-r", label: "x"}
if@{ shape: "diamond", label: "x % 2 == 0"}
hasil@{ shape: "lean-r", label: "Genap"}
hasil2@{ shape: "lean-r", label: "Ganjil"}
stop@{ shape: "dbl-circ", label: "Stop"}

start --> input --> if
if -- true --> hasil --> stop
if -- false --> hasil2 --> stop
```
### Psuedo-code


```
DECLARE angka : INTEGER

INPUT angka

IF angka MOD 2 = 0 THEN
    OUTPUT "GENAP"
ELSE 
    OUTPUT "GANJIL"
ENDIF
```


## MENGHITUNG LUAS DAN KELILING LINGKARAN

1. MULAI
1. INPUTKAN JARI JARI LINGKARAN
1. JIKA NILAI JARI JARI DARI LINGKARAN HABIS DI BAGI 7 MAKA NILAI PI MENGGUNAKAN 22per7
1. JIKA TIDAK MAKA NILAI PI MENGGUNAKAN 3,14
1. MENGHITUNG LUAS, JARI JARI DI KUADRATKAN LALU KALI DENGAN PI
1. MENGHITUNG KELILING, DUA DIKALI PI KALI JARI JARI LINGKARAN 
1. TAMPILKAN HASIL DARI LUAS DAN KELILNG LINGKARAN
1. SELESAI


### FLOWCHART
```mermaid
flowchart TD

start@{ shape: "circ", label: "Start"}
input@{ shape: "lean-r", label: "r"}
if@{ shape: "diamond", label: "r % 7 == 0"}
pi@{shape: "rect", label: "Pi = 22/7"}
pi2@{shape: "rect", label: "Pi = 3.14"}
luas@{shape: "rect", label: "Luas = r² x Pi"}
keliling@{ shape: "rect", label: "Keliling = 2 x Pi x r"}
output@{ shape: "lean-r", label: "Luas, Keliling"}
stop@{ shape: "dbl-circ", label: "Stop"}

start --> input --> if
if -- true --> pi --> luas --> keliling --> output
if -- false --> pi2 --> luas 
output --> stop
```

### Psuedo-code


```
DECLARE r : INTEGER
DECLARE pi : REAL
DECLARE pu2 : REAL
DECLARE luas : REAL
DECLARE keliling : REAL

INPUT r
pi <- 22/7
pi2 <- 3.14

IF r MOD 7 = 0 THEN
    luas <- (r * r) * pi
    keliling <- 2 * r * pi
ELSE 
    luas <- (r * r) * pi2
    keliling <- 2 * r * pi2
ENDIF

OUTPUT luas, keliling
```