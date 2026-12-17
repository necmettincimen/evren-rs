# evren-rs

EVREN CLI'ın Rust ile yeniden yazımı. Tek `evren` ikilisi; Python gerekmez.
Python sürümü ([evren-cli](https://github.com/necmettincimen/evren-cli), 3.11.0'da arşivlendi) ile aynı `.evren/` dosya biçimlerini, `evren --stdio`
protokolünü (v1, `protocol/stdio-v1.schema.json`) ve `evren -p` başsız kipini kullanır.

Kullananlar: evren-sdlc (`evren --stdio --role R --task-ref T -w W --yes`) ve
evren-vscode (`cliPath` ayarı, `evren --stdio --workspace W`).

## Mimari

| Crate | Görev |
|---|---|
| `evren-cli` | `evren` ikilisi: argümanlar, kipler (`--stdio`, `-p`, REPL) |
| `evren-agent` | Ajan döngüsü: adım yürütme, araç kapıları, tekrar kırıcı, bağlam sıkıştırma, iz |
| `evren-api` | EVREN LLM API / OpenAI uyumlu istemci: sohbet, model listesi, kota |
| `evren-core` | Yapılandırma, izin ayarları, model kayıtları, gizli değer kasası, araçlar |
| `evren-protocol` | `evren --stdio` NDJSON protokolü (v1) tipleri |
| `evren-tui` | Etkileşimli terminal arayüzü ve slash komutları |

## Derleme

GNU araç zinciri (`x86_64-pc-windows-gnu`) ve WinLibs MinGW `PATH`'te olmalı.

```bash
cargo build --release
cargo test
cargo clippy --all-targets -- -D warnings
```

## Hazır ikili (Rust gerekmez)

[Sürümler](https://github.com/necmettincimen/evren-rs/releases/latest) sayfasında Windows
(`x86_64-pc-windows-gnu`, zip) ve Linux (`x86_64-unknown-linux-gnu`, tar.gz) ikilileri ve
`SHA256SUMS.txt` var. macOS için kaynaktan derle.

Linux:

```bash
curl -LO https://github.com/necmettincimen/evren-rs/releases/download/v4.5.0/evren-v4.5.0-x86_64-unknown-linux-gnu.tar.gz
tar -xzf evren-v4.5.0-x86_64-unknown-linux-gnu.tar.gz
install -m 755 evren-v4.5.0-x86_64-unknown-linux-gnu/evren ~/.local/bin/evren
evren --version
```

Windows: zip'teki `evren.exe` dosyasını `%LOCALAPPDATA%\evren\bin` klasörüne koy, klasörü
kullanıcı `PATH`'ine ekle, yeni terminalde `evren --version`.

## Kurulum (Windows)

Yeni bilgisayarda önce Rust araç zinciri (GNU hedefi), MinGW araçları (`dlltool` için WinLibs)
ve depo; sonra yeni terminal aç:

```bash
winget install --id Rustlang.Rustup -e
winget install --id BrechtSanders.WinLibs.POSIX.UCRT -e
rustup default stable-x86_64-pc-windows-gnu
git clone https://github.com/necmettincimen/evren-rs.git
```

Kurulum ve sürüm yükseltme aynı komut (depo klasöründe):

```bash
powershell -ExecutionPolicy Bypass -File scripts/install.ps1
```

Betik şunları yapar:

1. `cargo build --release` (atlamak için `-NoBuild`).
2. `target\release\evren.exe` dosyasını `%LOCALAPPDATA%\evren\bin\evren.exe` konumuna, varsa
   `%USERPROFILE%\.evren-cli\bin\evren.exe` konumuna da kopyalar (eski Python başlatıcısı
   sistem `PATH`'inde önde durduğu için değiştirilir).
3. Yerine konan her Python başlatıcısını önce `evren.exe.bak-<tarih>` olarak yedekler.
4. Python sürümü kuruluysa `evren-py` adıyla bırakır (`%LOCALAPPDATA%\evren\bin\evren-py.cmd`).
5. `%LOCALAPPDATA%\evren\bin` kullanıcı `PATH`'inde yoksa başa ekler (yeni terminal gerekir).

Sürüm yükseltme: `git pull` ardından aynı betik; önceki Rust kurulumunun üzerine yazar.

Doğrulama (yeni terminalde):

```bash
where evren
evren --version
```

API anahtarı ve model: `evren` açıp `/keys` ile ekle ya da başka makinedeki
`%LOCALAPPDATA%\evren\bin\config.json` dosyasını kopyala (depoya koyma). evren-sdlc için
`~/.evren-sdlc.toml` içinde `command = ["evren"]`.

## Geri alma

```bash
powershell -ExecutionPolicy Bypass -File scripts/uninstall.ps1
```

Her konumdaki en son `evren.exe.bak-<tarih>` yedeğini geri koyar ve `evren-py.cmd`'yi siler.
Yedekler silinmez; elle de geri konabilir.

## Durum

Bu sürümde neyin çalıştığı ve kalan işler: [docs/surum-4.0.0-durum.md](docs/surum-4.0.0-durum.md).

## English summary

**evren-rs** is the Rust rewrite of the EVREN CLI, an AI coding assistant for the terminal with a
Turkish-first UX. It ships as a single `evren` binary (no Python runtime) and keeps the same
`.evren/` file formats, the versioned NDJSON editor protocol (`evren --stdio`, v1,
[schema](protocol/stdio-v1.schema.json)) and the headless `evren -p` mode as the Python version.
Every file change is shown as a diff and needs approval; tool calls go through permission rules,
step/token budgets and a repeat breaker. Clients: [evren-vscode](https://github.com/necmettincimen/evren-vscode)
and a role-based SDLC orchestrator. Behaviour parity with the Python version is checked by a
compatibility test suite that uses the Python CLI as the oracle. MIT licensed.

Full technical overview: [docs/EVREN-overview.md](docs/EVREN-overview.md).

Prebuilt binaries for Windows and Linux (with `SHA256SUMS.txt`) are on the
[releases](https://github.com/necmettincimen/evren-rs/releases/latest) page; on macOS build from source.
