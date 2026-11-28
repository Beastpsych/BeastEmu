# Compilar e contribuir no Windows

O BeastEmu integra GB/GBC com SameBoy e GBA com mGBA. Use Flutter 3.47.9, Dart 3.13.7, Visual Studio com a carga Desenvolvimento para desktop com C++ e Windows SDK. Execute os comandos na raiz do checkout.

```powershell
flutter doctor -v
flutter pub get
flutter analyze
flutter test --concurrency=1
flutter build windows
```

Os testes de integração Windows exigem os núcleos locais validados. Coloque somente as DLLs de execução em `cores/windows`. Elas podem ser extraídas dos pacotes oficiais. O Git ignora esses binários.

| Núcleo | Revisão | SHA-256 da DLL |
|---|---|---|
| `sameboy_libretro.dll` | `90e2899` | `491AAF9074EF2F1CF641D87B3B17F44D488E648D111CD48825072D95916D7D7B` |
| `mgba_libretro.dll` | `7a12d6d4b9acb14c0ae62c9166b6a2f3d08007f6` | `AAD5891C91611C226A864E3D308E791038C862CA7E3A06491E6AA2B11BBC792F` |

Uma recompilação pode produzir outro hash e exige revalidação antes de atualizar as verificações. [Fontes SameBoy](https://github.com/libretro/SameBoy/tree/90e2899) · [Fonte e licença mGBA](mGBA-fontes.md)

Depois do build Windows, gere uma pasta de runtime com os auxiliares compilados. Use a pasta completa indicada pelo empacotador ao testar os binários.

```powershell
dart run tool/package_windows.dart
$env:BEASTEMU_TEST_PACKAGE = (Resolve-Path -LiteralPath (Read-Host 'Pasta gerada pelo empacotador')).Path
flutter test --concurrency=1
```

Para o instalador, use PowerShell 7 e Inno Setup 7 x64 conforme o [guia Windows](windows-instalador.md#reproduzir-o-instalador). A distribuição inclui os núcleos, os auxiliares, a saída de áudio e os avisos de licença. Os testes usam ROMs sintéticas, sem BIOS proprietário ou dados pessoais.

Os perfis públicos e GBA Dev têm caminhos diferentes. Confira o [guia da beta 0.2](beta-0.2.md) antes de testar importação ou atualização. Faça alterações concentradas, preserve dados existentes e diferencie testes automatizados de resultados com hardware. [Como contribuir](../CONTRIBUTING.md) · [Protocolo SameBoy](sameboy-ipc.md)
