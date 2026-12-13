# Generator Aljabar Lorentz untuk Spinor Dirac

Untuk menurunkan generator aljabar Lorentz bagi spinor Dirac, kita mensyaratkan agar persamaan Dirac bersifat invarian bentuk (*form-invariant*) di bawah **transformasi Lorentz *proper orthochronous***. Dengan menggunakan metrik Minkowski $\eta^{ab} = \operatorname{diag}(+1, -1, -1, -1)$, aljabar Clifford didefinisikan melalui antikomutator dari keempat matriks gamma Dirac berukuran $4 \times 4$:

$$\{\gamma^a, \gamma^b\} = \gamma^a\gamma^b+\gamma^b\gamma^a=2\eta^{ab}\mathbb{I}.$$

------------------------------------------------------------------------

## 1. Generator $\Sigma^{ab}$ dari Kovariansi Lorentz


Untuk transformasi Lorentz berhingga, kita memiliki representasi uniter dari grup Lorentz $SO(1, 3)$, yaitu $\hat{S}(\Lambda(x))=\exp \left(\mathrm i \delta\varepsilon^{a b} \Sigma_{a b}\right)$ sehingga untuk parameter $\delta\varepsilon^{a b}$ yang mengkarakterisasi transformasi Lorentz infinitesimal kita dapat melakukan ekspansi Taylor yang berbentuk

$$
\begin{aligned}
\hat{S}(\Lambda)=\exp \left(\mathrm i \delta\varepsilon^{a b} \Sigma_{a b}\right)&\cong\mathbb I+\mathrm i \delta \varepsilon_{a b} \Sigma^{a b}\\
\hat{S}^{-1}(\Lambda)=\exp \left(-\mathrm i \delta\varepsilon^{a b} \Sigma_{a b}\right)&\cong\mathbb I-\mathrm i \delta \varepsilon_{a b} \Sigma^{a b}
\end{aligned}
$$

di mana $\Sigma^{a b}=-\Sigma^{b a}$ merupakan matrik $4\times 4$ generator dari grup Lorentz $SO(1, 3)$ pada di aljabar Lie yang bersifat antisimetris (sehingga terdapat $4(4-1)/2=6$ generator). Dengan bentuk seperti ini kita dapat memastikan bahwa operator $\hat S$ adalah uniter, $\hat S^{-1}\hat S =(\mathbb I-\mathrm i \delta \varepsilon_{a b} \Sigma^{a b} ) (\mathbb I+\mathrm i \delta \varepsilon_{a b} \Sigma^{a b} )=\mathbb I^2-(\mathrm i \delta \varepsilon_{a b} \Sigma^{a b})^2\approx \mathbb I$, dengan mengabaikan parameter infinitesimal orde ke dua.

Karena $\hat{S}(\Lambda)$ membentuk representasi dari grup Lorentz, relasi fundamental grup (homomorfis) harus tetap dipenuhi sehingga kita mempunyai

$$
\hat{S}(\Lambda) \hat{S}\left(\Lambda^{\prime}\right) \hat{S}\left(\Lambda^{-1}\right)=\hat{S}\left(\Lambda \Lambda^{\prime} \Lambda^{-1}\right)
$$

Untuk mendeduksi bentuk spesifik dari relasi representasi ini, kita mengambil $\Lambda^{\prime}$ dalam bentuk transformasi infinitesimalnya, yakni $\Lambda^{\prime c}{}_{d} = \delta^{c}{}_{d} + \delta \varepsilon^{c}{}_{d}$, di mana $\delta \varepsilon_{a b}=\eta_{a c} \delta \varepsilon^{c}{ }_{b}=-\delta \varepsilon_{b a}$ bersifat antisimetrik. Berdasarkan Persamaan (1), representasi operatornya adalah $\hat{S}(\Lambda^{\prime}) = \mathbb{I} + \mathrm{i} \delta \varepsilon_{a b} \Sigma^{a b}$. Substitusi bentuk ini ke ruas kiri Persamaan (2) memberikan

$$
\hat{S}(\Lambda) \left( \mathbb{I} + \mathrm{i} \delta \varepsilon_{a b} \Sigma^{a b} \right) \hat{S}(\Lambda^{-1}) = \mathbb{I} + \mathrm{i} \delta \varepsilon_{a b} \hat{S}(\Lambda) \Sigma^{a b} \hat{S}(\Lambda^{-1}).
$$

Pada ruas kanan Persamaan (2), argumen transformasi gabungan $\Lambda \Lambda^{\prime} \Lambda^{-1}$ dapat dievaluasi komponen per komponennya sebagai berikut.

$$
\left( \Lambda \Lambda^{\prime} \Lambda^{-1} \right)^{c}{}_{d} = \Lambda^{c}{}_{a} \left( \delta^{a}{}_{b} + \delta \varepsilon^{a}{}_{b} \right) \left( \Lambda^{-1} \right)^{b}{}_{d} = \delta^{c}{}_{d} + \Lambda^{c}{}_{a} \delta \varepsilon^{a}{}_{b} \Lambda_{d}{}^{b},
$$

di mana kita memanfaatkan relasi invers $\Lambda^{c}{}_{a} \left( \Lambda^{-1} \right)^{a}{}_{d} = \delta^{c}{}_{d}$ dan menaik-turunkan indeks sehingga $\left( \Lambda^{-1} \right)^{b}{}_{d} = \Lambda_{d}{}^{b}$. Persamaan di atas menunjukkan bahwa parameter infinitesimal efektif untuk transformasi gabungan tersebut adalah $\delta \tilde{\varepsilon}^{c}{}_{d} = \Lambda^{c}{}_{a} \Lambda_{d}{}^{b} \delta \varepsilon^{a}{}_{b}$, atau secara kontravarian ekuivalen dengan $\delta \tilde{\varepsilon}^{c d} = \Lambda^{c}{}_{a} \Lambda_{b}{}^{d} \delta \varepsilon^{a b}$.

Dengan demikian, operator representasi untuk ruas kanan menjadi

$$
\hat{S}\left(\Lambda \Lambda^{\prime} \Lambda^{-1}\right) = \mathbb{I} + \mathrm{i} \delta \tilde{\varepsilon}_{c d} \Sigma^{c d} = \mathbb{I} + \mathrm{i} \left( \Lambda^{c}{}_{a} \Lambda_{b}{}^{d} \delta \varepsilon^{a b} \right) \Sigma_{c d}.
$$

Dengan menyamakan suku berorde pertama terhadap $\delta \varepsilon^{a b}$ pada ruas kiri dan ruas kanan Persamaan (2), kita memperoleh kesamaan

$$
\delta \varepsilon^{a b} \hat{S}(\Lambda) \Sigma_{a b} \hat{S}(\Lambda^{-1}) = \delta \varepsilon^{a b} \Lambda^{c}{}_{a} \Lambda_{b}{}^{d} \Sigma_{c d}.
$$

Mengingat bahwa parameter infinitesimal $\delta \varepsilon^{a b}$ selalu bersifat antisimetris ($\delta \varepsilon^{a b} = -\delta \varepsilon^{b a}$), kita perlu mengekstrak bagian antisimetris murni dari tensor di ruas kanan dengan melakukan prosedur antisimetrisasi terhadap indeks $a$ dan $b$. Hasil dari prosedur ini memberikan aturan transformasi spesifik untuk generator $\Sigma_{a b}$

$$
\hat{S}(\Lambda) \Sigma_{a b} \hat{S}\left(\Lambda^{-1}\right)=\frac{1}{2}\left[\Lambda^{c}{}_{a}\Lambda_{b}{}^{d}-\Lambda^{c}{}_{b}\Lambda_{a}{}^{d}\right] \Sigma_{cd}.
$$

Selanjutnya, untuk membangun aljabar Lie yang mendasari grup ini, kita menerapkan kembali Persamaan (3) dengan mendefinisikan transformasi $\Lambda$ itu sendiri sebagai transformasi infinitesimal berorde pertama, yakni $\Lambda^{c}{}_{a} = \delta^{c}{}_{a} + \delta \varepsilon^{c}{}_{a}$ dan inversnya $\Lambda_{b}{}^{d} = \delta_{b}{}^{d} + \delta \varepsilon_{b}{}^{d}$. Operator representasinya mengambil bentuk $\hat{S}(\Lambda) = \mathbb{I} + \mathrm{i} \delta \varepsilon_{e f} \Sigma^{e f}$ dan $\hat{S}(\Lambda^{-1}) = \mathbb{I} - \mathrm{i} \delta \varepsilon_{e f} \Sigma^{e f}$. Substitusi bentuk aproksimasi ini ke ruas kiri persamaan (3) akan menghasilkan komutator, dengan mengabaikan seluruh suku berorde lebih tinggi $\mathcal{O}(\delta \varepsilon^2)$,

$$
\left( \mathbb{I} + \mathrm{i} \delta \varepsilon_{e f} \Sigma^{e f} \right) \Sigma_{a b} \left( \mathbb{I} - \mathrm{i} \delta \varepsilon_{g h} \Sigma^{g h} \right) \approx \Sigma_{a b} + \mathrm{i} \delta \varepsilon_{e f} \left[ \Sigma^{e f}, \Sigma_{a b} \right].
$$

Sementara itu, substitusi bentuk aproksimasi yang sama ke ruas kanan Persamaan (3) dan mengekspansinya hingga orde pertama dalam $\delta \varepsilon$ memberikan

$$
\begin{aligned}
\frac{1}{2}\left[\Lambda^{c}{}_{a}\Lambda_{b}{}^{d}-\Lambda^{c}{}_{b}\Lambda_{a}{}^{d}\right] \Sigma_{c d} &= \frac{1}{2} \left[ \left( \delta^{c}{}_{a} + \delta \varepsilon^{c}{}_{a} \right) \left( \delta_{b}{}^{d} + \delta \varepsilon_{b}{}^{d} \right) - \left( \delta^{c}{}_{b} + \delta \varepsilon^{c}{}_{b} \right) \left( \delta_{a}{}^{d} + \delta \varepsilon_{a}{}^{d} \right) \right] \Sigma_{c d} \\
&\approx \frac{1}{2} \left( \delta^{c}{}_{a} \delta_{b}{}^{d} - \delta^{c}{}_{b} \delta_{a}{}^{d} \right) \Sigma_{c d} +\\
&\quad \frac{1}{2} \left( \delta \varepsilon^{c}{}_{a} \delta_{b}{}^{d} + \delta^{c}{}_{a} \delta \varepsilon_{b}{}^{d} - \delta \varepsilon^{c}{}_{b} \delta_{a}{}^{d} - \delta^{c}{}_{b} \delta \varepsilon_{a}{}^{d} \right) \Sigma_{c d}.
\end{aligned}
$$

Suku berorde nol dalam ekspresi (5), yakni $\frac{1}{2}(\Sigma_{a b} - \Sigma_{b a}) = \Sigma_{a b}$, akan tereliminasi oleh $\Sigma_{a b}$ di ruas kiri (4). Sisa suku berorde pertama (5) dapat disederhanakan dengan mengaplikasikan sifat kontraksi dari delta Kronecker menjadi:

$$
\frac{1}{2} \left( \delta \varepsilon^{c}{}_{a} \Sigma_{c b} + \delta \varepsilon_{b}{}^{d} \Sigma_{a d} - \delta \varepsilon^{c}{}_{b} \Sigma_{c a} - \delta \varepsilon_{a}{}^{d} \Sigma_{b d} \right).
$$

Dengan memanfaatkan metrik Minkowski $\eta$ untuk memanipulasi posisi indeks (misalnya $\delta \varepsilon^{c}{}_{a} = \eta_{a e} \delta \varepsilon^{c e}$), kita dapat memfaktorkan $\delta \varepsilon^{c d}$ keluar, sehingga menyisakan (4) dan (5) kesamaan orde pertama:

$$
\mathrm{i} \delta \varepsilon_{c d} \left[ \Sigma^{c d}, \Sigma_{a b} \right] = \frac{1}{2} \left( \eta_{a c} \Sigma_{b d} - \eta_{a d} \Sigma_{b c} - \eta_{b c} \Sigma_{a d} + \eta_{b d} \Sigma_{a c} \right) \delta \varepsilon^{c d}.
$$

Karena kesamaan ini menuntut keabsahan matematis bagi sembarang matriks parameter infinitesimal antisimetris $\delta \varepsilon_{c d}$, kita dapat mengeliminasi parameter independen tersebut dari kedua sisi persamaan. Setelah menurunkan indeks pada suku komutator, kita tiba pada bentuk akhir:

$$
\left[\Sigma_{a b}, \Sigma_{c d}\right]=\frac{\mathrm i}{2}\left(\eta_{a c} \Sigma_{b d}-\eta_{a d} \Sigma_{b c}-\eta_{b c} \Sigma_{a d}+\eta_{b d} \Sigma_{a c}\right)
$$

yang secara formal mendefinisikan struktur aljabar Lie untuk representasi grup Lorentz $SO(1, 3)$. Struktur $\Sigma ^{ab}$ ini identik dengan ketentuan yang dibeerikan oleh [@ryder2009introduction] pada bagian 11.3 dan juga [@Jones1998] pada bagian 10.4, yakni sebagai koreksi atas spin intinsik yang muncul pada medan Dirac, sehingga keberadaanya di tambahkan pada bagian anguler momentum $J_{ab}=-\mathrm i(x_a\partial_b-x_b\partial_a)+\Sigma_{ab}$[^1].

[^1]: Lihat di [@ryder1996quantum] pada bagian 11.3, dan bandingkan dengan [@Jones1998] pada bagian 10.4, [@greiner2000relativistic] pada bagian 3.2, serta [@parker2009] pada bagian 5.6.1.

Selanjutnya, karena transformasi (6) bersifat lokal, turunan parsial biasa dari $\Psi(x)$ tidak akan bertransformasi secara kovarian, sehingga didefinisikan, **turunan kovarian spinor** dari bispinor $\Psi(x)$ dengan

$$
\nabla_{\mu} \Psi(x)=\partial_{\mu} \Psi(x)+D_{\mu}(x) \Psi(x)
$$

dengan syarat

$$
\nabla_{\mu}^{\prime} \Psi^{\prime}(x)=\hat{S}(\Lambda) \nabla_{\mu} \Psi(x)
$$

di bawah transformasi Lorentz lokal. $D_{\mu}=D_{\mu}(x)$ disebut *spin connection* dan harus bertransformasi sebagai

$$
D_{\mu}(x) \rightarrow D_{\mu}^{\prime}(x)=\hat{S}(\Lambda) D_{\mu}(x) S^{-1}(\Lambda)-[\partial_{\mu} \hat{S}(\Lambda) ]S^{-1}(\Lambda)
$$

di bawah transformasi Lorentz lokal untuk koneksi *affine* spinor [@parker2009].

Dengan menggunakan bentuk infinitesimal (1) untuk $\hat{S}(\Lambda(x))$, dan bekerja sampai orde pertama dalam $\delta \varepsilon^{a b}$ diperoleh lah

$$
\begin{aligned}
D_{\mu}^{\prime}(x)&=(\mathbb I+\mathrm i \delta \varepsilon_{a b} \Sigma^{a b})D_\mu(\mathbb I-\mathrm i \delta \varepsilon_{a b} \Sigma^{a b})\\
&=D_{\mu}+\mathrm i \delta \varepsilon^{a b}\left[\Sigma_{a b}, D_{\mu}\right]-\mathrm i \partial_{\mu} \delta \varepsilon^{a b} \Sigma_{a b}
\end{aligned}
$$

Koneksi harus mengambil nilainya dalam aljabar Lie dari $SO(1, 3)$, sehingga kita dapat menuliskan

$$
D_{\mu}(x)=D_{\mu}{}^{a b}(x) \Sigma_{a b}
$$

Ekspansi sampai orde pertama dalam $\delta \varepsilon$, (10) kita dapat

$$
D_{\mu}{}^{\prime a b}=D_{\mu}{}^{a b}+D_{\mu}{}^{b}{}_{c} \delta \varepsilon^{c a}-D_{\mu}{}^{a}{}_{c} \delta \varepsilon^{c b}-\mathrm i \partial_{\mu} \delta \varepsilon^{a b} .
$$

Transformasi ini dapat kita bandingkan dengan bentuk infinitesimal dari transformasi koneksi *affin* spin yang sudah kita peroleh, yaitu

$$
\omega_{\mu}{}^{\prime a b}=\omega_{\mu}{}^{a b}+\omega_{\mu}{}^{b}{}_{c} \delta \varepsilon^{c a}-\omega_{\mu}{}^{a}{}_{c} \delta \varepsilon^{c b}-\partial_{\mu} \delta \varepsilon^{a b} .
$$

Perbandingan hasil dalam (12) dan (13) menunjukkan bahwa kita dapat mengambil

$$
D_{\mu}^{a b}=\mathrm i \omega_{\mu}{}^{a b}
$$

Dengan demikian turunan kovarian spinor dari $\Psi$ adalah

$$
\boxed{\nabla_{\mu} \Psi=\partial_{\mu} \Psi+\mathrm i \omega_{\mu}{}^{a b} \Sigma_{a b} \Psi}
$$

Sebagai pemeriksaan terhadap (15), pertimbangkan kasus ketika $\Psi$ adalah medan vektor. Dengan mengambil komponen vektor terhadap frame ortonormal lokal, kita dapat peroleh

$$
\nabla_{\mu} \Psi^{a}=\partial_{\mu} \Psi^{a}+\mathrm i \omega_{\mu}{}^{c d}\left(\Sigma_{c d}\right)^{a}{}_{b} \Psi^{b}
$$

di mana $\left(\Sigma_{c d}\right)^{a}{}_{b}$ menyatakan elemen matriks $\Sigma_{c d}$ yang sesuai untuk representasi vektor dari grup Lorentz. Dari (6) dan (1), kita mempunyai

$$
\Psi^{\prime a}=\left[\delta_{b}^{a}+\mathrm i \delta \varepsilon^{c d}\left(\Sigma_{c d}\right)^{a}{}_{b}\right] \Psi^{b}
$$

di bawah transformasi Lorentz infinitesimal. Karena $\Psi^{a}$ adalah vektor, kita juga mempunyai

$$
\Psi^{\prime a}=\left(\delta^{a}{}_{b}+\delta \varepsilon^{a}{}_{b}\right) \Psi^{b}
$$

yang merupakan bentuk infinitesimal dari (trans_lorentz_lokal). Perbandingan (17) dengan (18) menunjukkan bahwa

$$
\left(\Sigma_{c d}\right)^{a}{}_{b}=-\frac{\mathrm i}{2}\left(\delta^{a}{}_{c} \eta_{b d}-\delta^{a}{}_{d} \eta_{b c}\right)
$$

Penggunaan (19) dalam (16) menghasilkan

$$
\nabla_{\mu} \Psi^{a}=\partial_{\mu} \Psi^{a}+\omega_{\mu}{}^{a}{}_{b} \Psi^{b}
$$.

Dengan mempertimbangkan persamaan Dirac dalam ruang-waktu datar lokal basis orthonormal (anholonomik),

$$
\left[\mathrm i\hbar \gamma^{a} \boldsymbol{e}_{a}-m_0c\right] \Psi(x)=0,
$$

di mana matriks $\gamma^{a}$ memenuhi $\left\{\gamma^{a}, \gamma^{b}\right\}=2 \eta^{a b}$; $\eta_{ab}=\text{diag}(+1,-1,-1,-1)$; dan $\boldsymbol{e}_a=\mathrm e_a{}^\mu\partial_\mu$, kita dapat mengeneralisasi persamaan Dirac ke ruangwaktu lengkung yang diperoleh dengan mengganti $\partial_{\mu} \rightarrow e_{a}{}^{\mu} \nabla_{\mu}$, di mana $\nabla_{\mu}$ adalah turunan kovarian spinor yang sesuai untuk representasi spinor dari grup Lorentz. Dengan demikian kita mempunyai

$$
\boxed{\left[\mathrm{i}\hbar \gamma^{a} \mathrm{e}_{a}{}^{\mu} \nabla_{\mu}-m_0c\right] \Psi(x)=0}
$$

sebagai persamaan Dirac dalam ruang-waktu lengkung. Dengan menotasikan matrik Dirac dalam

$$
\gamma^{\mu}=\mathrm e_{a}{}^{\mu} \gamma^{a}
$$

sebagai matriks $\gamma$ ruangwaktu lengkung yang bergantung pada metrik, yang memenuhi

$$
\left\{\gamma^{\mu}, \gamma^{\nu}\right\}=2 g^{\mu \nu}(x),
$$

sehingga kita dapat menuliskan

$$
\left[\mathrm i\hbar \gamma^{\mu} \nabla_{\mu}-m_0c\right] \Psi(x)=0 .
$$

Sedangkan bentuk eksplisit untuk *spin connection* yang memenuhi gruo Lorentz $SO(1,3)$, dapat diperoleh melalui transformasi gabungan Lorentz lokal dan koordinat umum

$$
\begin{aligned}
\Psi^{\prime}\left(x^{\prime}\right)&=\hat{S}\big(\Lambda(x)\big) \Psi(x), \\
\mathrm e_{b}{}^{\prime \nu}\left(x^{\prime}\right)&=\frac{\partial x^{\prime \nu}}{\partial x^{\mu}}\Lambda_{b}{}^{a}\mathrm e_{a}{}^{\mu}(x) .
\end{aligned}
$$

Dengan menggunakan properti ini serta memperhatikan (8) dan (opS), dari (21) diperoleh

$$
\left[\mathrm i \hbar\left(\hat{S}(\Lambda) \gamma^{a} S^{-1}(\Lambda) \right)\Lambda^{b}{}_{a}\mathrm e_{b}^{\prime \nu}\nabla_{\nu}^{\prime}-m_0c\right] \Psi^{\prime}\left(x^{\prime}\right)=0 .
$$

Demi kovariansi persamaan Dirac, yakni persamaan Dirac harus invarian Lorentz di bawah transformasi Lorentz lokal, kita harus mensyaratkan

$$
\hat{S}(\Lambda) \gamma^{a} S^{-1}(\Lambda) \Lambda^{b}{}_{a}(x)=\gamma'^{b},
$$

atau

$$
\boxed{\hat{S}(\Lambda)\gamma^b\hat{S}^{-1}(\Lambda)=\Lambda_{a}{}^{b}\gamma'^a.}
$$

yang identik dengan persyaratan dalam ruang-waktu datar, namun sekarang kita sudah mendapatkan "sebagian" dari ekspresi operator $\hat S(\Lambda)$ dan turunan yang digunakan bukan lagi turunan parsial $\partial '_b=\partial/\partial x'^b$ tapi turunan kovarian spinor $\mathrm e_{b}^{\prime \nu}\nabla_{\nu}^{\prime}$ [@greiner2000relativistic; @parker2009].

Dengan menggunakan bentuk infinitesimal transformasi yang diberikan dalam (5.257) dan (1), diperoleh

$$
\begin{aligned}
\hat{S}(\Lambda)\gamma^b\hat{S}^{-1}(\Lambda)&=\Lambda_{a}{}^{b}\gamma'^a\\
(\mathbb I+\mathrm i \delta \varepsilon_{cd} \Sigma^{cd}) \gamma^b (\mathbb I-\mathrm i \delta \varepsilon_{ef} \Sigma^{ef} )  &=(\delta_{a}{}^{b}+\delta \varepsilon_{a}{}^{b})\gamma'^a.
\end{aligned}
$$

Dengan mengabaikan suku kuadratik dari $\mathcal O( \delta\varepsilon^2)$, dapat diperoleh

$$
0=\delta \varepsilon^{a}{}_{b} \gamma^{b}+\mathrm i \delta \varepsilon_{c d}\left[\Sigma^{c d}, \gamma^{a}\right] .
$$

yang terpenuhi jika

$$
\boxed{\Sigma^{cd}=-\frac{\mathrm i}{8}\left[\gamma^{c}, \gamma^{d}\right]}
$$

Untuk membuktikan bahwa Persamaan (27) memenuhi kondisi pada Persamaan (26), kita dapat mengevaluasi komutator $\left[\Sigma^{cd}, \gamma^{a}\right]$ menggunakan aljabar Clifford untuk matriks Dirac, yang memenuhi relasi antikomutasi $\{\gamma^c, \gamma^d\} = 2\eta^{cd}$. Substitusi bentuk $\Sigma^{cd}$ menghasilkan:

$$
\left[\Sigma^{cd}, \gamma^{a}\right] = -\frac{\mathrm{i}}{8} \left[ [\gamma^c, \gamma^d], \gamma^a \right].
$$

Dengan mengekspansi komutator di dalam kurung dan memanfaatkan identitas $[\gamma^c, \gamma^d] = 2\gamma^c \gamma^d - 2\eta^{cd}$, serta mengingat bahwa tensor metrik $\eta^{cd}$ bersifat komutatif terhadap matriks Dirac, kita peroleh

$$
\begin{aligned}
\left[ [\gamma^c, \gamma^d], \gamma^a \right] &= 2 \left[ \gamma^c \gamma^d, \gamma^a \right] \\
&= 2 \left( \gamma^c \{\gamma^d, \gamma^a\} - \{\gamma^c, \gamma^a\} \gamma^d \right) \\
&= 2 \left( \gamma^c (2\eta^{da}) - (2\eta^{ca}) \gamma^d \right) \\
&= 4 \left( \eta^{da}\gamma^c - \eta^{ca}\gamma^d \right).
\end{aligned}
$$

Sehingga, komutator untuk $\Sigma^{cd}$ dapat disederhanakan menjadi

$$
\left[\Sigma^{cd}, \gamma^{a}\right] = -\frac{\mathrm{i}}{2} \left( \eta^{da}\gamma^c - \eta^{ca}\gamma^d \right).
$$

Selanjutnya, hasil ini disubstitusikan kembali ke suku kedua pada Persamaan (26)

$$
\begin{aligned}
\mathrm{i} \delta \varepsilon_{c d}\left[\Sigma^{c d}, \gamma^{a}\right] &= \mathrm{i} \delta \varepsilon_{c d} \left( -\frac{\mathrm{i}}{2} \left( \eta^{da}\gamma^c - \eta^{ca}\gamma^d \right) \right) \\
&= \frac{1}{2} \left( \delta \varepsilon_{c d} \eta^{da}\gamma^c - \delta \varepsilon_{c d} \eta^{ca}\gamma^d \right) \\
&= \frac{1}{2} \left( \delta \varepsilon_{c}{}^{a}\gamma^c - \delta \varepsilon^{a}{}_{d}\gamma^d \right).
\end{aligned}
$$

Dengan mengubah nama indeks penjumlahan (*dummy index*) $c$ dan $d$ menjadi $b$, ekspresi tersebut menjadi

$$
\mathrm{i} \delta \varepsilon_{c d}\left[\Sigma^{c d}, \gamma^{a}\right] = \frac{1}{2} \left( \delta \varepsilon_{b}{}^{a}\gamma^b - \delta \varepsilon^{a}{}_{b}\gamma^b \right).
$$

Mengingat parameter transformasi $\delta \varepsilon_{cd}$ bersifat antisimetrik ($\delta \varepsilon_{ab} = -\delta \varepsilon_{ba}$), maka berlaku $\delta \varepsilon_{b}{}^{a} = -\delta \varepsilon^{a}{}_{b}$ sehingga

$$
\mathrm{i} \delta \varepsilon_{c d}\left[\Sigma^{c d}, \gamma^{a}\right] = \frac{1}{2} \left( -\delta \varepsilon^{a}{}_{b}\gamma^b - \delta \varepsilon^{a}{}_{b}\gamma^b \right) = -\delta \varepsilon^{a}{}_{b}\gamma^b.
$$

Substitusi Persamaan (substitusi_suku2) kembali ke dalam sisi kanan Persamaan (26) memberikan hasil akhir:

$$
\delta \varepsilon^{a}{}_{b} \gamma^{b} + \left( -\delta \varepsilon^{a}{}_{b}\gamma^b \right) = 0.
$$

Hal ini membuktikan bahwa bentuk generator $\Sigma^{cd}$ pada Persamaan (27) memenuhi kondisi yang diperlukan.

Dengan demikian, turunan kovarian spinor Dirac (15) menjadi

$$
\nabla_{\mu} \Psi=\partial_{\mu} \Psi+\frac{1}{8} \omega_{\mu}{}^{a b}\left[\gamma_{a}, \gamma_{b}\right] \Psi,
$$

atau

$$
\boxed{\nabla_{\mu} \Psi=\partial_{\mu} \Psi+\frac{1}{8} \omega_{\mu ab}\left[\gamma^{a}, \gamma^{b}\right] \Psi}
$$

Namun, dibandingkan menggunakan (5.285), kita akan lebih mudah menggunakan koefisien rotasi Ricci, $\gamma_{abc}\mathrm e^c{}_\mu=\omega_{\mu ab}$ atau $\gamma_{abc}=\mathrm e_c{}^\mu\omega_{\mu ab}$, melalui formalisme tetrad $\mathrm e_c{}^\mu\nabla_{\mu} =\nabla_c$ dan basis anholonomik $\boldsymbol{e}_c = \mathrm e_c{}^\mu\partial_\mu$,

$$
\begin{aligned}
\mathrm e_c{}^\mu\nabla_{\mu} \Psi&=\mathrm e_c{}^\mu\partial_{\mu} \Psi+\frac{1}{8} \mathrm e_c{}^\mu\omega_{\mu ab}\left[\gamma^{a},\gamma^{b}\right] \Psi\\
\nabla_c \Psi&=\mathrm e_c{}^\mu\partial_{\mu} \Psi+\frac{1}{8} \mathrm e_c{}^\mu\omega_{\mu ab}\left[\gamma^{a},\gamma^{b}\right] \Psi\\
&=\mathrm e_c{}^\mu\partial_{\mu} \Psi+\frac{1}{8} \gamma_{abc}\left[\gamma^{a},\gamma^{b}\right] \Psi\\
&=\left(\boldsymbol{e}_c +\frac{1}{8} \gamma_{abc}\left[\gamma^{a},\gamma^{b}\right]\right) \Psi
\end{aligned}
$$

Dengan demikian persamaan Dirac dalam ruangwaktu lengkung pada persamaan (21) menjadi

$$
\boxed{\left[\mathrm i\hbar\gamma^a \nabla_{a}-m_0c\right] \Psi(x)=0}
$$

dengan

$$
\nabla_c =\boldsymbol{e}_c -\Gamma_c
$$

adalah **derivatif kovarian spinor** dalam basis orthonormal dan

$$
\boxed{\Gamma_c = -\frac{1}{8} \gamma_{abc}\left[\gamma^{a},\gamma^{b}\right]}
$$
adalah koefisien yang disebut sebagai **koefisien Fock Ivanenko**

## 2. Matriks $4 \times 4$ Eksplisit dalam Representasi Dirac

Dalam basis Dirac standar, matriks gamma dituliskan dalam bentuk blok $2 \times 2$ menggunakan matriks identitas $I_2$ dan matriks Pauli $\sigma^1, \sigma^2, \sigma^3$:

$$\gamma^0 = \begin{pmatrix} I_2 & 0 \\ 0 & -I_2 \end{pmatrix}, \qquad \gamma^i = \begin{pmatrix} 0 & \sigma^i \\ -\sigma^i & 0 \end{pmatrix} \quad (i = 1, 2, 3)$$

di mana:

$$\sigma^1 = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}, \qquad \sigma^2 = \begin{pmatrix} 0 & -i \\ i & 0 \end{pmatrix}, \qquad \sigma^3 = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$$

### Generator Rotasi ($J^i$)

Generator rotasi spasial bersesuaian dengan indeks spasial $J^i = \frac{1}{2}\epsilon^{ijk} \Sigma^{jk}$ (dengan operator momentum sudut spin fisis $\mathbf{S}_{\text{phys}} = \hbar \mathbf{J}$):

$$\Sigma^{jk} = \frac{i}{4}[\gamma^j, \gamma^k] = \frac{i}{4}\begin{pmatrix} -[\sigma^j, \sigma^k] & 0 \\ 0 & -[\sigma^j, \sigma^k] \end{pmatrix} = \frac{i}{4}\left(-2i\epsilon^{jkl}\right)\begin{pmatrix} \sigma^l & 0 \\ 0 & \sigma^l \end{pmatrix} = \frac{1}{2}\epsilon^{jkl}\begin{pmatrix} \sigma^l & 0 \\ 0 & \sigma^l \end{pmatrix}$$

Mengontraksikan dengan $\frac{1}{2}\epsilon^{ijk}$ ($\epsilon^{ijk}\epsilon^{jkl} = 2\delta^i_l$) menghasilkan $J^i = \frac{1}{2}\begin{pmatrix} \sigma^i & 0 \\ 0 & \sigma^i \end{pmatrix}$. Secara eksplisit:

$$J^1 = \frac{1}{2}\begin{pmatrix} 0 & 1 & 0 & 0 \\ 1 & 0 & 0 & 0 \\ 0 & 0 & 0 & 1 \\ 0 & 0 & 1 & 0 \end{pmatrix}, \qquad J^2 = \frac{1}{2}\begin{pmatrix} 0 & -i & 0 & 0 \\ i & 0 & 0 & 0 \\ 0 & 0 & 0 & -i \\ 0 & 0 & i & 0 \end{pmatrix}, \qquad J^3 = \frac{1}{2}\begin{pmatrix} 1 & 0 & 0 & 0 \\ 0 & -1 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & -1 \end{pmatrix}$$

### Generator *Boost* ($K^i$)

Generator *boost* Lorentz bersesuaian dengan indeks ruangwaktu campuran $K^i = \Sigma^{0i}$ (diparameterisasi oleh *rapidity* $\zeta = \operatorname{arctanh}(v/c)$ melalui $\exp(-i\boldsymbol{\zeta}\cdot\mathbf{K})$):

$$K^i = \frac{i}{4}[\gamma^0, \gamma^i] = \frac{i}{4}\left[ \begin{pmatrix} I_2 & 0 \\ 0 & -I_2 \end{pmatrix}, \begin{pmatrix} 0 & \sigma^i \\ -\sigma^i & 0 \end{pmatrix} \right] = \frac{i}{4}\begin{pmatrix} 0 & 2\sigma^i \\ 2\sigma^i & 0 \end{pmatrix} = \frac{i}{2}\begin{pmatrix} 0 & \sigma^i \\ \sigma^i & 0 \end{pmatrix}$$

Secara eksplisit, ketiga matriks *boost* tersebut adalah:

$$K^1 = \frac{i}{2}\begin{pmatrix} 0 & 0 & 0 & 1 \\ 0 & 0 & 1 & 0 \\ 0 & 1 & 0 & 0 \\ 1 & 0 & 0 & 0 \end{pmatrix}, \qquad K^2 = \frac{i}{2}\begin{pmatrix} 0 & 0 & 0 & -i \\ 0 & 0 & i & 0 \\ 0 & -i & 0 & 0 \\ i & 0 & 0 & 0 \end{pmatrix}, \qquad K^3 = \frac{i}{2}\begin{pmatrix} 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & -1 \\ 1 & 0 & 0 & 0 \\ 0 & -1 & 0 & 0 \end{pmatrix}$$

Perhatikan bahwa $J^{i\dagger} = J^i$ (Hermitian, membangkitkan rotasi uniter), sedangkan $K^{i\dagger} = -K^i$ (anti-Hermitian, yang mencerminkan sifat non-kompak dari *boost* Lorentz dan ketiadaan representasi uniter berdimensi hingga bagi grup Lorentz).

------------------------------------------------------------------------

## 3. Verifikasi Relasi Komutasi Aljabar Lorentz

Generator-generator tersebut harus memenuhi aljabar Lie $\mathfrak{so}(1,3)$ kovarian:

$$[\Sigma^{ab}, \Sigma^{cd}] = i\left(\eta^{bc}\Sigma^{ad} - \eta^{ac}\Sigma^{bd} - \eta^{bd}\Sigma^{ac} + \eta^{ad}\Sigma^{bc}\right)$$

Mengekspansi $[\Sigma^{ab}, \Sigma^{cd}] = \frac{i}{4}[\Sigma^{ab}, \gamma^c\gamma^d - \gamma^d\gamma^c]$ melalui $[\Sigma^{ab}, \gamma^c\gamma^d] = [\Sigma^{ab}, \gamma^c]\gamma^d + \gamma^c[\Sigma^{ab}, \gamma^d]$ dan mensubstitusikan $[\Sigma^{ab}, \gamma^c] = i(\eta^{bc}\gamma^a - \eta^{ac}\gamma^b)$ menghasilkan:

$$\begin{aligned} [\Sigma^{ab}, \Sigma^{cd}] &= -\frac{1}{4}\Big[ \eta^{bc}[\gamma^a, \gamma^d] - \eta^{ac}[\gamma^b, \gamma^d] - \eta^{bd}[\gamma^a, \gamma^c] + \eta^{ad}[\gamma^b, \gamma^c] \Big] \\ &= i\left(\eta^{bc}\Sigma^{ad} - \eta^{ac}\Sigma^{bd} - \eta^{bd}\Sigma^{ac} + \eta^{ad}\Sigma^{bc}\right) \end{aligned}$$

Kita juga memverifikasi ketiga kurung (*bracket*) $3$-vektor terpisah secara langsung dari matriks blok $2 \times 2$ menggunakan $[\sigma^i, \sigma^j] = 2i\epsilon^{ijk}\sigma^k$:

1.  **Kurung Rotasi–Rotasi** ($[J^i, J^j] = i\epsilon^{ijk} J^k$):

$$[J^i, J^j] = \frac{1}{4}\begin{pmatrix} [\sigma^i, \sigma^j] & 0 \\ 0 & [\sigma^i, \sigma^j] \end{pmatrix} = \frac{1}{4}\left(2i\epsilon^{ijk}\right)\begin{pmatrix} \sigma^k & 0 \\ 0 & \sigma^k \end{pmatrix} = i\epsilon^{ijk} J^k$$

2.  **Kurung Rotasi–*Boost*** ($[J^i, K^j] = i\epsilon^{ijk} K^k$):

$$[J^i, K^j] = \left(\frac{1}{2}\right)\left(\frac{i}{2}\right) \left[ \begin{pmatrix} \sigma^i & 0 \\ 0 & \sigma^i \end{pmatrix}, \begin{pmatrix} 0 & \sigma^j \\ \sigma^j & 0 \end{pmatrix} \right] = \frac{i}{4}\begin{pmatrix} 0 & [\sigma^i, \sigma^j] \\ [\sigma^i, \sigma^j] & 0 \end{pmatrix} = \frac{i}{4}\left(2i\epsilon^{ijk}\right)\begin{pmatrix} 0 & \sigma^k \\ \sigma^k & 0 \end{pmatrix} = i\epsilon^{ijk} K^k$$

3.  **Kurung *Boost*–*Boost*** ($[K^i, K^j] = -i\epsilon^{ijk} J^k$):

$$[K^i, K^j] = \left(\frac{i}{2}\right)^2 \left[ \begin{pmatrix} 0 & \sigma^i \\ \sigma^i & 0 \end{pmatrix}, \begin{pmatrix} 0 & \sigma^j \\ \sigma^j & 0 \end{pmatrix} \right] = -\frac{1}{4}\begin{pmatrix} [\sigma^i, \sigma^j] & 0 \\ 0 & [\sigma^i, \sigma^j] \end{pmatrix} = -\frac{1}{4}\left(2i\epsilon^{ijk}\right)\begin{pmatrix} \sigma^k & 0 \\ 0 & \sigma^k \end{pmatrix} = -i\epsilon^{ijk} J^k$$