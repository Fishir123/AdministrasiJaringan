1.
Tujuan dari penyediaan mini-infrastruktur lab ini adalah untuk menciptakan lingkungan simulasi gateway Internet of Things (IoT) dan
Wireless Sensor Network (WSN) yang andal, aman, dan terstruktur. Hal ini dicapai melalui implementasi DNS internal untuk mempermudah
resolusi identitas jaringan, penerapan protokol SSH yang ketat beserta manajemen hak akses pengguna standar untuk menjamin keamanan
administratif, serta penyusunan dokumentasi operasional yang komprehensif guna memastikan keberlanjutan pemeliharaan dan kemudahan
penggunaan sistem secara jangka panjang.

2.
Aset Utama yang Dilindungi
Data Simulasi WSN/IoT: Kumpulan log dan data sensor (seperti telemetri, suhu, atau kelembapan) yang ditransmisikan, diproses, dan disimpan sementara oleh gateway.

Kredensial & Akses: Kunci privat SSH (SSH Keys), kata sandi, dan token otentikasi yang digunakan oleh admin maupun standard user.

Konfigurasi Infrastruktur: Zona records DNS internal, aturan firewall, routing table, dan script operasional yang menjaga lab tetap berjalan.

Resource Komputasi (Gateway): Kapasitas CPU, memori, dan bandwidth jaringan dari perangkat server mini yang difungsikan sebagai pusat simulasi.

Risiko dan Ancaman Utama
Unauthorized Access (Akses Tidak Sah): Upaya penyusupan oleh pihak luar (atau user internal yang melewati batas hak akses) melalui serangan brute-force pada layanan SSH untuk mengambil alih kontrol gateway.

Data Interception & Tampering: Penyadapan, pencegatan, atau modifikasi paket data IoT yang mengalir di dalam jaringan sebelum mencapai tujuan, berpotensi merusak integritas hasil simulasi.

Resource Exhaustion (Denial of Service): Banjir lalu lintas data (traffic flood) yang menargetkan layanan DNS internal atau port gateway, menyebabkan sistem menjadi lambat atau mati total (downtime).

Human Error (Kelalaian Operasional): Kesalahan yang tidak disengaja oleh standard user, seperti menghapus file konfigurasi penting atau salah menerapkan hak akses direktori (chmod/chown).

Malware & IoT Botnet Infection: Pemanfaatan kerentanan pada sistem operasi gateway yang belum di-patch, memungkinkan peretas menanamkan skrip berbahaya atau mengubah server menjadi node botnet.

3.client dan server

PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes

4. foto terlampir

