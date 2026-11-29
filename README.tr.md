[English](README.md) | **Türkçe**

<p align="center">
  <img src="docs/assets/banner.tr.png" alt="Node blog: Express, MongoDB ve Handlebars ile bir blog: yazılar, kategoriler, arama." width="100%">
</p>

<p align="center">
  <img alt="Öğrenme arşivi" src="https://img.shields.io/badge/durum-%C3%B6%C4%9Frenme%20ar%C5%9Fivi-2f5bd3?labelColor=1f2937">
  <img alt="Node.js Express" src="https://img.shields.io/badge/Node.js-Express-2f5bd3?labelColor=1f2937&logo=nodedotjs&logoColor=white">
  <img alt="2022" src="https://img.shields.io/badge/y%C4%B1l-2022-2f5bd3?labelColor=1f2937">
</p>

# Node blog

> **Öğrenme arşivi.** Bunu 2022 yılında öğrenirken yazdım. Kayıt olarak duruyor ve salt okunur: bakımı yapılmıyor, üretimde kullanmak için değil.

Express ve MongoDB öğrenmek için Temmuz ve Ağustos 2022'de Node.js ile yazılmış bir blog. Kapak görselli yazılar, kategoriler, arama, oturumla kayıt ve giriş, bir yönetim alanı ve e-posta gönderen iletişim formu.

## İçinde ne var

| Yol | İçinde ne var |
|---|---|
| `app.js` | Express uygulaması, MongoDB'de tutulan oturumlar, Handlebars ayarı |
| `models` | Mongoose modelleri: `Post`, `Category`, `User` |
| `routes` | Site, yazı, kullanıcı, iletişim ve `admin` rotaları |
| `views` | Handlebars layout, partial, site ve yönetim sayfaları |
| `helpers` | Handlebars yardımcıları |
| `public` | Statik dosyalar |

Ana paketler: Express 4, Mongoose 5, express-handlebars, connect-mongo ile express-session, express-fileupload, Nodemailer.

## Çalıştırmak

Node.js ve yerel bir MongoDB gerekiyor. `npm install`, sonra `npm start` (`app.js`'i nodemon ile çalıştırır).

## Bugünkü işlerim

Bu repo nasıl öğrendiğimin bir kaydı, bugün nasıl yazdığımın değil. Güncel işler için [payment-core](https://github.com/cahitarslan/payment-core), [aldanma](https://github.com/cahitarslan/aldanma), [evrakci](https://github.com/cahitarslan/evrakci) ve [cahitarslan.com](https://cahitarslan.com).
