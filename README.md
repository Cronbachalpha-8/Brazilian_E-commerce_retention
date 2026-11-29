# Customer Segmentation & Retention Analysis (Brazilian E-Commerce)

## Latar Belakang
Analisis perilaku pelanggan e-commerce Olist (2016-2018) untuk
memahami segmen pelanggan dan tingkat retention.

## Pertanyaan Bisnis
1. Seperti apa segmen pelanggan berdasarkan recency, frequency, dan monetary?
2. Berapa persen pelanggan yang kembali order, dan bagaimana tren retention per cohort?
3. Segmen mana yang paling layak ditargetkan untuk program retensi?

## Data
- Sumber: Brazilian E-Commerce Public Dataset by Olist (Kaggle)
- Cakupan: sekitar 100 ribu order, 2016-2018
- Tabel utama: orders, customers, order_payments

## Metodologi
- Filter order berstatus `delivered`
- Identitas pelanggan memakai `customer_unique_id`
- Analisis RFM dan cohort retention bulanan dengan SQL (DuckDB) dan Python
- Aturan cleaning: hanya berstatus 'delivered', harus punya pembayaran, nilai pembayaran lebih dari nol

## Temuan Utama
- Hanya 3% pelanggan yang order lebih dari sekali
- Mayoritas order 'delivered', unique_customers lebih sedikit dari customer_id di rentang 2016-2018
- [Temuan 2 dari analisis RFM]
- [Temuan 3 dari cohort retention]

## Rekomendasi Bisnis
1. [Contoh: Beri voucher order kedua untuk segmen New High-Value]
2. [Rekomendasi 2]
3. [Rekomendasi 3]

## Keterbatasan
- Sebagian besar pelanggan hanya order sekali, sehingga retention rendah
- Data tidak mencakup biaya akuisisi pelanggan

## Tools
Python, SQL (DuckDB), pandas, matplotlib/seaborn, Looker Studio

## Struktur Repo
- `notebooks/` : notebook analisis
- Dataset dari https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce
