<p align="center">
  <img src="assets/brand/logo-horizontal.png" width="520" alt="BeastEmu · Beast Edition">
</p>

<p align="center">
  <strong>Seus clássicos de Game Boy, Game Boy Color e Game Boy Advance em um só lugar.</strong><br>
  Your Game Boy, Game Boy Color and Game Boy Advance classics, together in one place.
</p>

<p align="center">
  <a href="docs/windows-instalador.md"><img src="https://img.shields.io/badge/Windows-x64-24292f" alt="Windows x64"></a>
  <a href="https://github.com/Beastpsych/BeastEmu/releases/tag/v0.2.0-beta.1"><img src="https://img.shields.io/github/v/release/Beastpsych/BeastEmu?include_prereleases&amp;label=beta&amp;color=C1121F" alt="Release mais recente, incluindo pré-releases"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/code-MIT-C1121F" alt="Código autoral sob MIT"></a>
  <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/Open%20source-Contribute-24292f" alt="Projeto open-source · contribua"></a>
  <a href="docs/desenvolvimento.md"><img src="https://img.shields.io/badge/Flutter-Dart-24292f" alt="Desenvolvido com Flutter e Dart"></a>
</p>

<p align="center"><strong>Português</strong> · <a href="README_EN.md">English</a></p>

BeastEmu é um emulador gratuito e open-source para **Windows x64**, feito em Flutter/Dart. A interface Beast Edition reúne sua biblioteca, seus controles e seu progresso em um tema escuro com a identidade dracônica do projeto.

## Baixe o BeastEmu

**[Abrir a release oficial v0.2.0-beta.1 →](https://github.com/Beastpsych/BeastEmu/releases/tag/v0.2.0-beta.1)**

| Escolha seu pacote | Como usar |
|---|---|
| [Instalador Windows x64](https://github.com/Beastpsych/BeastEmu/releases/download/v0.2.0-beta.1/BeastEmu-0.2.0-beta.1%2B4-Windows-x64-Setup.exe) | Instala na sua conta, cria atalhos e atualiza a versão pública anterior. |
| [Portátil ZIP Windows x64](https://github.com/Beastpsych/BeastEmu/releases/download/v0.2.0-beta.1/BeastEmu-0.2.0-beta.1%2B4-Windows-x64-Portable.zip) | Extraia a pasta completa e abra `beastemu.exe`. Os dados permanecem no perfil Windows. |

A versão atual é uma **pré-release** para Windows 10/11 x64. O instalador **não possui assinatura digital Authenticode**. Instale o [Visual C++ v14 Redistributable x64 da Microsoft](https://aka.ms/vc14/vc_redist.x64.exe) se solicitado. Confira os arquivos com o [SHA256SUMS.txt oficial](https://github.com/Beastpsych/BeastEmu/releases/download/v0.2.0-beta.1/SHA256SUMS.txt).

## Três consoles, uma biblioteca

| Game Boy | Game Boy Color | Game Boy Advance |
|---|---|---|
| SameBoy Libretro | SameBoy Libretro | mGBA Libretro |

Importe seus arquivos próprios `.gb`, `.gbc` e `.gba`. Os pacotes incluem os núcleos e seus avisos de licença. ROMs comerciais e BIOS proprietário ficam fora da distribuição.

**Link Cable Local** está disponível em caráter experimental para **GB/GBC**. O GBA opera em modo individual.

## Conheça a interface

<p align="center">
  <img src="design/previews/inicio.png" width="960" alt="Captura real histórica da tela inicial Beast Edition, anterior ao suporte GBA">
</p>

*Captura real da interface anterior, registrada na beta 0.1. A versão 0.2 acrescenta GBA à biblioteca. Esta imagem documenta a identidade visual existente.*

<details>
<summary>Ver janela compacta e tela Sobre</summary>

<p align="center">
  <img src="design/previews/janela-estreita.png" width="560" alt="Captura real histórica da interface em uma janela estreita">
</p>

*Janela estreita da interface anterior.*

<p align="center">
  <img src="design/previews/sobre.png" width="760" alt="Captura real histórica da tela Sobre do BeastEmu">
</p>

*Tela Sobre da interface anterior. A versão exibida pertence ao registro histórico.*

</details>

## Feito para jogar do seu jeito

| Recurso | No BeastEmu |
|---|---|
| Sua coleção | Biblioteca unificada, filtros por console, favoritos, recentes e capas locais escolhidas por você. |
| Seu progresso | Saves normais de cartucho, cinco slots manuais e um estado rápido por ROM. GBA inclui EEPROM, SRAM e Flash. |
| Seus controles | Teclado remapeável e gamepads Xbox/XInput, com direcional, analógico esquerdo e L/R do GBA. |
| Seu ritmo | Aceleração de 1× a 4×, com 4× temporário ao segurar Tab. O desempenho depende da máquina e do jogo. |
| Sua tela e áudio | Proporção preservada, escala e filtragem configuráveis, tela cheia, áudio estéreo, volume e mudo. |
| Seus atalhos | F5/F9 para estado rápido, F8 para velocidade, Tab para 4× temporário, M para mudo e F11 para tela cheia. Tudo configurável. |

Depois de carregar um estado, o save normal do cartucho fica protegido até reabrir a sessão. Guarde os avanços dessa sessão nos slots ou no estado rápido. A aceleração silencia o áudio temporariamente e restaura o volume escolhido ao voltar a 1×. [Entenda os saves e as pastas de dados](docs/beta-0.2.md).

## Comece em quatro passos

1. **Baixe** o instalador ou o portátil na release oficial.
2. **Instale ou extraia** o ZIP inteiro e abra o BeastEmu.
3. **Importe seus próprios jogos** em Biblioteca → Adicionar jogos GB/GBC/GBA.
4. **Clique em Jogar.** Setas/WASD movem, X é A, Z é B, Enter é Start e Shift é Select. No GBA, Q/E acionam L/R quando livres de conflitos e LB/RB atuam no XInput.

Ajuste controles, atalhos, volume e imagem em **Configurações**. Ao terminar, use **Sair** e aguarde o fechamento da sessão.

O proprietário confirmou testes manuais com GB/GBC/GBA, FireRed e Emerald, áudio, RTC, saves, controles e testes externos, além do ciclo de atualização 0.1.1 → 0.2. Esses resultados referem-se aos testes informados. A compatibilidade de outras ROMs e revisões deve ser verificada por jogo.

## Desenvolva com a gente

O projeto usa Flutter/Dart e auxiliares nativos Windows. Para compilar, você precisa de Flutter, Visual Studio com C++ e Windows SDK, além das DLLs dos núcleos nas revisões validadas. [Preparar o ambiente e compilar](docs/desenvolvimento.md).

Leia [CONTRIBUTING.md](CONTRIBUTING.md), procure uma [Issue existente](https://github.com/Beastpsych/BeastEmu/issues) ou abra um relato com a versão, o console e os passos para reproduzir. Sugestões e contribuições podem ser em português ou inglês. Preserve os dados pessoais ao compartilhar capturas e logs.

| Explore o projeto | Referência |
|---|---|
| Instalação e atualização | [Guia Windows](docs/windows-instalador.md) · [Beta 0.2 e importação opcional do GBA Dev](docs/beta-0.2.md) |
| O que mudou | [CHANGELOG](CHANGELOG.md) · [Notas da versão 0.2](docs/release-0.2.md) |
| Código e identidade | [MIT do código autoral](LICENSE) · [Política da marca](MARCA.md) |
| Núcleos e dependências | [Créditos](docs/terceiros.md) · [Fontes mGBA](docs/mGBA-fontes.md) |

<p align="center">
  <img src="assets/brand/symbol.png" width="64" alt="Símbolo BeastEmu">
  <br><strong>BeastEmu · Beast Edition</strong><br>
  Conheça o projeto, conte o que encontrou e, se gostar, deixe uma estrela.
</p>
