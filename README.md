# 💸 Ortak Hesap

Tatil, yemek ve arkadaş gruplarındaki ortak masrafları kolayca takip edin ve kimin kime ne kadar ödeme yapması gerektiğini hesaplayın.

**Canlı uygulama:** https://erenoden.github.io/ortakhesap/  
**GitHub deposu:** https://github.com/erenoden/ortakhesap

## ✨ Özellikler

- 👥 Gruptaki kişileri ekleme ve yönetme
- 💳 Kimin hangi harcamayı yaptığını kaydetme
- ➗ Her harcamanın kimler arasında paylaşılacağını belirleme
- 📊 Kişi bazında ödenen, paylaşılan ve net bakiye tutarlarını görüntüleme
- 🔄 Borçları mümkün olan en az sayıda ödeme transferiyle sadeleştirme
- 📋 Hesap özetini panoya kopyalayarak paylaşma
- 🧪 Uygulamayı denemek için örnek tatil verileri yükleme
- 📱 Mobil ekranlara uyumlu arayüz ve PWA desteği
- 🌙 Koyu tema

## 🚀 Kullanım

1. Uygulamayı açın.
2. Gruptaki kişileri ekleyin.
3. Harcamayı, tutarını ve ödemeyi yapan kişiyi kaydedin.
4. Harcamanın kimler arasında bölüştürüleceğini seçin.
5. Uygulamanın hesapladığı net bakiyeleri ve ödeme önerilerini inceleyin.
6. İsterseniz hesap özetini kopyalayıp grupla paylaşın.

## 🧮 Borç hesaplama

Ortak Hesap, her katılımcının yaptığı ödemeler ile kendisine düşen harcama payını karşılaştırır. Net bakiyeleri hesapladıktan sonra borç-alacak ilişkilerini daha az sayıda transferle kapatmaya yardımcı olan bir sadeleştirme algoritması kullanır.

## 💾 Veri saklama

Mevcut sürümde katılımcı ve harcama bilgileri tarayıcının `localStorage` alanında saklanır. Bu nedenle veriler aynı tarayıcı ve cihazda kullanılmak üzere tasarlanmıştır. Tarayıcı verilerinin silinmesi kayıtların kaybolmasına neden olabilir.

**Önemli:** Mevcut sürümde bulut senkronizasyonu veya kullanıcı hesabı bulunmamaktadır. Farklı cihazlarda otomatik veri paylaşımı garanti edilmez.

## 🛠️ Teknik altyapı

- HTML5
- CSS ve Tailwind CSS CDN
- Vanilla JavaScript
- Browser LocalStorage
- PWA manifest ve Service Worker
- Google Fonts

## 📱 Mobil kullanım

Uygulama mobil tarayıcılarda kullanılabilir. Destekleyen tarayıcılarda ana ekrana eklenerek uygulama benzeri bir deneyim sunar.

## 🔒 Gizlilik

Mevcut sürümde uygulama kayıtları tarayıcının yerel depolama alanında tutulur. Ortak Hesap'a hassas finansal veya kişisel bilgilerin girilmesi konusunda dikkatli olun. Tarayıcı verilerinizi düzenli olarak koruyun.

## 📄 Lisans

Bu depoda belirtilen lisans koşulları geçerlidir. Lisans dosyasını inceleyin.

Bu proje kişisel kullanım için geliştirilmiştir.
