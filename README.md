# laravel-domainhunter

<p align="center">
  <a href="https://github.com/bahricanli/laravel-domainhunter/actions/workflows/tests.yml"><img src="https://github.com/bahricanli/laravel-domainhunter/actions/workflows/tests.yml/badge.svg" alt="tests"></a>
  <a href="https://scorecard.dev/viewer/?uri=github.com/bahricanli/laravel-domainhunter"><img src="https://api.scorecard.dev/projects/github.com/bahricanli/laravel-domainhunter/badge" alt="OpenSSF Scorecard"></a>
  <a href="https://github.com/bahricanli/laravel-domainhunter/actions/workflows/tests.yml"><img src="https://img.shields.io/badge/PHP-8.1%20%7C%208.2%20%7C%208.3%20%7C%208.4%20tested-777BB4?logo=php&amp;logoColor=white" alt="PHP 8.1–8.4 tested"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0--or--later-blue" alt="GPL-3.0-or-later"></a>
  <a href="https://github.com/sponsors/bmericc"><img src="https://img.shields.io/badge/sponsor-%E2%9D%A4-ea4aaa?logo=githubsponsors" alt="Sponsor"></a>
</p>

[English](README.md) | [Türkçe](README.tr.md)

Framework-agnostic WHOIS lookup and domain-name parsing library, extracted
from [domainhunter](https://github.com/bmericc/domainhunter) so the same
logic can be shared between:

- **domainhunter** (Slim 4) — the original CLI/web domain-watch tool
- **domainhunter-app** (Laravel) — the multi-user, registrar-API/MCP-enabled rewrite

## What it does

- `BahriCanli\DomainHunter\WhoisService` — performs WHOIS/RDAP lookups
- `BahriCanli\DomainHunter\WhoisResult` — value object for parsed WHOIS data
- `BahriCanli\DomainHunter\DomainParser` — compound-TLD detection, Punycode/IDN
  conversion and label validation

No framework dependencies — only `ext-intl` is required.

## Installation

```bash
composer require bahricanli/domainhunter
```

## License

Licensed under the [GNU General Public License v3.0 or later](LICENSE) (GPL-3.0-or-later).
