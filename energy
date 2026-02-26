import streamlit as st
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import numpy_financial as npf

st.set_page_config(page_title="GES Balkan Pro", layout="wide")

st.title("☀️ GES Balkan Pro – Solar Investment Intelligence")

# -----------------------------
# LOKASYON VERİSİ
# -----------------------------

lokasyon_data = {
    "Skopje": 1450,
    "Bitola": 1550,
    "Štip": 1600,
    "Tetovo": 1400,
    "Kumanovo": 1500
}

balkan_vergi = {
    "North Macedonia": 0.10,
    "Serbia": 0.15,
    "Albania": 0.15,
    "Kosovo": 0.10
}

# -----------------------------
# SIDEBAR INPUT
# -----------------------------

st.sidebar.header("Proje Parametreleri")

lokasyon = st.sidebar.selectbox("Lokasyon", list(lokasyon_data.keys()))
ulke = st.sidebar.selectbox("Ülke", list(balkan_vergi.keys()))

kapasite_mw = st.sidebar.number_input("Kurulu Güç (MW)", 1.0, 500.0, 10.0)
capex = st.sidebar.number_input("Toplam Yatırım (€)", 100000, 100000000, 8000000)
fiyat = st.sidebar.number_input("Elektrik Satış Fiyatı (€/MWh)", 10.0, 300.0, 70.0)

opex_orani = st.sidebar.slider("OPEX Oranı (%)", 1, 10, 2) / 100
kredi_orani = st.sidebar.slider("Kredi Oranı (%)", 0, 90, 70) / 100
faiz = st.sidebar.slider("Faiz (%)", 1, 15, 6) / 100
vade = st.sidebar.slider("Kredi Vadesi (Yıl)", 1, 20, 10)
iskonto = st.sidebar.slider("İskonto Oranı (%)", 1, 15, 8) / 100
karbon_fiyati = st.sidebar.number_input("Karbon Fiyatı (€/ton)", 0.0, 200.0, 30.0)

# -----------------------------
# HESAPLAMA
# -----------------------------

uretim_katsayi = lokasyon_data[lokasyon]
vergi = balkan_vergi[ulke]

yillik_uretim = kapasite_mw * 1000 * uretim_katsayi
yillik_gelir = yillik_uretim * fiyat / 1000
yillik_opex = capex * opex_orani

ozkaynak = capex * (1 - kredi_orani)
kredi = capex * kredi_orani
yillik_borc = npf.pmt(faiz, vade, -kredi)

nakit_akisi = [-ozkaynak]
net_gelir_list = []

for yil in range(25):
    borc_odeme = yillik_borc if yil < vade else 0
    vergi_sonrasi = (yillik_gelir - yillik_opex - borc_odeme) * (1 - vergi)
    nakit_akisi.append(vergi_sonrasi)
    net_gelir_list.append(vergi_sonrasi)

irr = npf.irr(nakit_akisi)
npv = npf.npv(iskonto, nakit_akisi)
roi = capex / (yillik_gelir - yillik_opex)
lcoe = (capex + yillik_opex * 25) / (yillik_uretim * 25)

karbon_geliri = (yillik_uretim / 1000) * 0.7 * karbon_fiyati

# -----------------------------
# SONUÇLAR
# -----------------------------

col1, col2, col3, col4 = st.columns(4)

col1.metric("IRR", f"{irr*100:.2f}%")
col2.metric("NPV (€)", f"{npv:,.0f}")
col3.metric("ROI (Yıl)", f"{roi:.2f}")
col4.metric("LCOE (€/MWh)", f"{lcoe:.2f}")

st.subheader("♻️ Karbon Geliri")
st.write(f"Yıllık Karbon Geliri: € {karbon_geliri:,.0f}")

# -----------------------------
# NAKİT AKIŞ GRAFİĞİ
# -----------------------------

st.subheader("📈 25 Yıllık Nakit Akış")

fig = plt.figure()
plt.plot(range(1, 26), net_gelir_list)
plt.xlabel("Yıl")
plt.ylabel("Net Nakit Akış (€)")
plt.title("Yıllık Net Gelir")
st.pyplot(fig)

# -----------------------------
# RKE SKORU
# -----------------------------

risk = 7
kapasite_skor = 8 if uretim_katsayi > 1500 else 7
ekonomik = 8 if vergi <= 0.10 else 6

rke = (risk * 0.3) + (kapasite_skor * 0.3) + (ekonomik * 0.4)

st.subheader("🧠 RKE Skoru")
st.write(f"Toplam RKE Skoru: {rke:.2f} / 10")

# -----------------------------
# BALKAN KARŞILAŞTIRMA
# -----------------------------

st.subheader("🌍 Balkan Vergi Karşılaştırması")

df_vergi = pd.DataFrame({
    "Ülke": list(balkan_vergi.keys()),
    "Kurumlar Vergisi (%)": [v*100 for v in balkan_vergi.values()]
})

st.dataframe(df_vergi)

st.success("GES Balkan Pro Analiz Tamamlandı ✅")  bu kodu visiual studio terminalinde çalıştırabilirmiyim
