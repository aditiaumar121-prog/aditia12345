Nama disimpan dalam array (list)
na#ma = list("Aditia")

# Proses mencari huruf A pertama
for i in range(len(nama)):
    if nama[i] == 'A' or nama[i] == 'a':
        print("Huruf A pertama ditemukan pada indeks:", i)
