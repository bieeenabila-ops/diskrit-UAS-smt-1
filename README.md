UAS MATEMATIKA DISKRIT

nama: Nabila Najwa Syakira

nim: 312510344

kelas: TI25 C.05


output pohon biner

<img width="611" height="244" alt="image" src="https://github.com/user-attachments/assets/6d88a258-8700-4538-813b-dcc807bc8200" />


1. Binary Tree (Pohon Biner)
🔹 Deskripsi

Binary Tree adalah struktur data hierarki di mana setiap simpul (node) memiliki maksimal dua anak, yaitu anak kiri dan anak kanan. Struktur ini sering digunakan untuk merepresentasikan hubungan data secara bertingkat.

🔹 Struktur Pohon

Pohon biner yang digunakan terdiri dari 7 simpul dan dibangun secara manual. Simpul A bertindak sebagai root, dengan dua anak yaitu B dan C. Simpul B memiliki anak D dan E, sedangkan simpul C memiliki anak F dan G. Struktur ini membentuk pohon biner lengkap dengan tiga level.

🔹 Traversal Pohon Biner

Traversal merupakan proses mengunjungi seluruh simpul dalam pohon dengan urutan tertentu.

Preorder Traversal (Root – Left – Right)
Digunakan untuk mengunjungi root terlebih dahulu sebelum anak-anaknya.

Inorder Traversal (Left – Root – Right)
Digunakan untuk mengunjungi simpul kiri terlebih dahulu, lalu root, dan diakhiri simpul kanan.

Postorder Traversal (Left – Right – Root)
Digunakan untuk mengunjungi semua anak terlebih dahulu sebelum root.

Setiap metode traversal menghasilkan urutan kunjungan simpul yang berbeda meskipun struktur pohonnya sama.

output spanning tree

<img width="695" height="272" alt="image" src="https://github.com/user-attachments/assets/1ebc21d3-e673-43a8-a16b-fd7f492f797c" />

2. Spanning Tree
🔹 Deskripsi

Spanning Tree adalah subgraf dari graf terhubung yang mencakup seluruh simpul tanpa membentuk siklus. Spanning tree selalu memiliki jumlah sisi sebanyak jumlah simpul dikurangi satu.

🔹 Representasi Graf

Graf direpresentasikan menggunakan Adjacency List, di mana setiap simpul memiliki daftar simpul lain yang terhubung langsung dengannya. Graf awal memiliki beberapa siklus sehingga perlu diubah menjadi spanning tree.

🔹 Spanning Tree dengan DFS

Metode Depth First Search (DFS) menelusuri graf secara mendalam dari satu simpul ke simpul lainnya. Setiap simpul yang baru dikunjungi akan ditambahkan ke dalam spanning tree. Pendekatan ini cenderung menghasilkan struktur tree yang memanjang.

🔹 Spanning Tree dengan BFS

Metode Breadth First Search (BFS) menelusuri graf secara bertingkat atau per level. Proses dimulai dari simpul awal dan mengunjungi semua tetangganya sebelum melanjutkan ke tingkat berikutnya. Metode ini menghasilkan struktur tree yang lebih melebar.

🔹 Perbedaan DFS dan BFS

Walaupun DFS dan BFS menghasilkan bentuk spanning tree yang berbeda, keduanya tetap valid karena:

Menghubungkan seluruh simpul

Tidak mengandung siklus

Memenuhi syarat jumlah sisi (|V| − 1)
