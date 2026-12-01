# laravel-domainhunter

<p align="center">
  <a href="https://github.com/bahricanli/laravel-domainhunter/actions/workflows/tests.yml"><img src="https://github.com/bahricanli/laravel-domainhunter/actions/workflows/tests.yml/badge.svg" alt="tests"></a>
  <a href="https://scorecard.dev/viewer/?uri=github.com/bahricanli/laravel-domainhunter"><img src="https://api.scorecard.dev/projects/github.com/bahricanli/laravel-domainhunter/badge" alt="OpenSSF Scorecard"></a>
  <a href="https://github.com/bahricanli/laravel-domainhunter/actions/workflows/tests.yml"><img src="https://img.shields.io/badge/PHP-8.1%20%7C%208.2%20%7C%208.3%20%7C%208.4%20tested-777BB4?logo=php&amp;logoColor=white" alt="PHP 8.1–8.4 tested"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0--or--later-blue" alt="GPL-3.0-or-later"></a>
  <a href="https://github.com/sponsors/bmericc"><img src="https://img.shields.io/badge/sponsor-%E2%9D%A4-ea4aaa?logo=githubsponsors" alt="Sponsor"></a>
</p>

[English](README.md) | [Türkçe](README.tr.md)

[domainhunter](https://github.com/bmericc/domainhunter) projesinden ayrıştırılmış,
framework bağımsız WHOIS sorgulama ve alan adı ayrıştırma kütüphanesi.
Aynı mantığın **domainhunter** (Slim 4) ve **domainhunter-app** (Laravel)
projelerinde paylaşılmasını sağlar.

## Özellikler

- `BahriCanli\DomainHunter\WhoisService` — WHOIS/RDAP sorguları
- `BahriCanli\DomainHunter\WhoisResult` — ayrıştırılmış WHOIS verileri için değer nesnesi
- `BahriCanli\DomainHunter\DomainParser` — bileşik TLD tespiti, Punycode/IDN dönüşümü ve etiket doğrulama

Framework bağımlılığı yoktur. PHP 8.1 veya sonrası ve `ext-intl` gerektirir.

## Kurulum

```bash
composer require bahricanli/domainhunter
```

## Lisans

[GNU General Public License v3.0 veya sonrası](LICENSE) (GPL-3.0-or-later) ile lisanslanmıştır.
