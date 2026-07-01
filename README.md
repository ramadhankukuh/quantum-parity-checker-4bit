# Proyek Rangkaian Logika Digital - Quantum Computing

Repositori ini berisi kumpulan **Jupyter Notebook** untuk praktikum dan tugas akhir mata kuliah **Rangkaian Logika Digital** yang diimplementasikan menggunakan **Quantum Computing** dengan **Qiskit** (IBM Quantum SDK).

---

## Daftar Notebook

| #   | File                                                         | Topik                                                            
| --- | ------------------------------------------------------------ | ---------------------------------------------------------------- |
| 1   | `Quantum_Parity_Checker_4bit_Kelompok3.ipynb`      | **4-bit Parity Checker** — Deteksi kesalahan parity genap/ganjil |
| 2   | `Quantum_Half_Full_Adder_Rangkaian_Logika_Digital.ipynb` | **Half Adder & Full Adder** — Aritmatika biner kuantum           | 
| 3   | `quantum_parity_checker.ipynb`                               | **4-bit Parity Checker** — Versi bahasa Inggris                  |
| 4   | `Membangun_Rangkaian_Kuantum.ipynb`                          | **Tutorial Gerbang Kuantum** — Pengenalan Qiskit                 |
| 5   | `Qubit_Tunggal.ipynb`                                        | **Fundamental Qubit Tunggal** — State vector, Bloch sphere       |

---

## 1. Quantum Parity Checker 4-bit — Kelompok 3

| Informasi       | Detail                                                                                                                                                         |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Mata Kuliah** | Rangkaian Logika Digital                                                                                                                                       |                                                                                                                                    |
| **Anggota**     | <ul><li>Kukuh Ramadhan Prastiyo (A11.2024.15680)</li><li>Febtio Kholisane (A11.2024.15857)</li><li>Ahmad Fauzi (A11.2024.15948)</li><li>Sabrina Angel Lilga Putri Maharani (A11.2024.15596)</li></ul> |

### Konsep

Parity checker 4-bit memeriksa apakah jumlah bit `1` pada data 4-bit bernilai **ganjil** (odd parity → output = 1) atau **genap** (even parity → output = 0) untuk deteksi kesalahan sederhana.

**Fungsi Boolean:** $P = A \oplus B \oplus C \oplus D$

### Implementasi Quantum

- **5 qubit:** 4 qubit input (`q0`–`q3`) + 1 qubit ancilla untuk parity (`q4`)
- **4 gerbang CNOT berantai** yang mengakumulasi XOR ke qubit ancilla
- **Measurement** hanya pada qubit parity
- **100% akurat** pada semua 16 kombinasi input

### Perbandingan Klasik vs Quantum

| Aspek       | Klasik             | Quantum          |
| ----------- | ------------------ | ---------------- |
| Gerbang     | 3 XOR              | 4 CNOT           |
| Reversibel  | ❌ Tidak           | ✅ Ya            |
| Qubit/Input | 4 input + 1 output | 5 qubit          |
| Toffoli     | —                  | Tidak diperlukan |

---

## 2. Quantum Half Adder & Full Adder

### Half Adder

- **Fungsi:** $Sum = A \oplus B$, $Carry = A \cdot B$
- **Gerbang:** 2 CNOT + 1 Toffoli (CCX)
- **4 qubit:** 2 input + 1 Sum + 1 Carry

### Full Adder

- **Fungsi:** $Sum = A \oplus B \oplus C_{in}$, $C_{out} = AB + C_{in}(A \oplus B)$
- **6 qubit:** 3 input + 1 Sum + 1 Cout + 1 temp ancilla
- **Uncompute:** Mengembalikan ancilla ke $|0\rangle$ setelah komputasi
- **100% akurat** pada semua kombinasi (4 HA, 8 FA)

---

## 3. Quantum Parity Checker (English Version)

Versi bahasa Inggris dari 4-bit parity checker dengan gaya lebih formal dan visualisasi rangkaian klasik menggunakan **SchemDraw** elemen-level.

---

## 4. Membangun Rangkaian Kuantum

Notebook tutorial komprehensif yang mendemonstrasikan berbagai **gerbang kuantum Qiskit**:

- **Gerbang 1-qubit:** `H`, `X`, `Y`, `Z`, `S`, `Sdg`, `T`, `Tdg`, `Phase`, `U`, `Rx`, `Ry`, `Rz`
- **Gerbang 2-qubit:** `SWAP`, `CNOT (CX)`, `CY`, `CZ`, `CH`, `CRx`, `CRy`, `CRz`
- **Gerbang multi-qubit:** `Toffoli (CCX)`, `CSWAP`, `MCP`, `MCX`
- **Bell State:** Hadamard + CNOT (entanglement)
- **Visualisasi:** Circuit diagram, Statevector, Histogram

---

## 5. Qubit Tunggal

Notebook tutorial tentang fundamental **single qubit**:

- State vector $\psi = \alpha|0\rangle + \beta|1\rangle$
- Bloch sphere visualization
- Pauli gates (I, X, Y, Z), Hadamard, Phase, T gate
- Superposisi: $H|0\rangle = \frac{|0\rangle + |1\rangle}{\sqrt{2}}$
- Simbolik dengan SymPy

---

## Persyaratan (Requirements)

Library yang digunakan di seluruh notebook:

- Python 3.8+
- `qiskit` — Framework quantum computing IBM
- `qiskit-aer` — Simulator kuantum
- `pandas` — Manipulasi data
- `matplotlib` — Visualisasi
- `numpy` — Komputasi numerik
- `schemdraw` — Diagram rangkaian logika
- `pylatexenc` — Render LaTeX
- `sympy` — Komputasi simbolik (Qubit Tunggal)

### Instalasi

```bash
pip install qiskit qiskit-aer pandas matplotlib numpy schemdraw pylatexenc sympy
```

---

## Cara Menjalankan

1. Pastikan semua library terinstall (lihat bagian Requirements)
2. Buka notebook dengan Jupyter:
   ```bash
   jupyter notebook "<nama_notebook>.ipynb"
   ```
3. Jalankan sel secara berurutan (`Run All`)

Atau buka langsung di **VS Code** dan jalankan sel per sel.


