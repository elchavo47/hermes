# Hermes Bytecode Analyzer

Hermes bytecode analizini GitHub Actions üzerinden gerçekleştirir.

## Kullanım

1. Hassas veya üçüncü taraf verileri için özel (private) bir depo kullanın. Yalnızca analiz etme ve yükleme yetkiniz olan dosyaları kullanın.
2. `main.jsbundle` dosyasını depo köküne ekleyin.
3. Actions → Hermes Bytecode Analyzer → Run workflow.
4. İşlem tamamlanınca Hermes-Analysis artifact dosyasını indirin.

## Çıktılar

- bundle_info.txt: sürüm, boyut, SHA-256
- bytecode_info.txt: metadata
- disassembly.hasm: disassembly
- decompiled.js: sözde JavaScript (orijinal kaynak kod değildir)
- strings.txt: okunabilir dizgiler
- *_errors.txt: hata günlükleri

Araç: https://github.com/P1sec/hermes-dec

Artifact saklama süresi: 7 gün. Workflow henüz gerçek bir bundle ile test edilmemiştir.
