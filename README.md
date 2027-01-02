<div align="center">

<img src="docs/psp/capa.jpg" alt="Crash Twinsanity Pocket" width="100%">

# Crash Twinsanity Pocket

### O clássico do PlayStation 2, agora no PSP.

![PSP](https://img.shields.io/badge/PSP-2000%20ou%20superior-1F6FEB?style=for-the-badge&logo=playstation&logoColor=white)
![PPSSPP](https://img.shields.io/badge/PPSSPP-funciona-2EA44F?style=for-the-badge)
![C++](https://img.shields.io/badge/C%2B%2B-nativo-FF7A1A?style=for-the-badge&logo=cplusplus&logoColor=white)
![Status](https://img.shields.io/badge/status-em%20desenvolvimento-7A2BD6?style=for-the-badge)


<p align="center">
  <a href="https://discord.gg/8Ctd7RhV4"><img src="https://img.shields.io/badge/Discord-Comunidade-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://youtube.com/@realsregulus?si=rCC0uLo4D7mVIBLO"><img src="https://img.shields.io/badge/YouTube-%40realsregulus-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube"></a>
</p>

[O que é](#-o-que-é) · [Novidades](#-novidades) · [Estado](#-estado) · [Como jogar](#-como-jogar) · [Controles](#-controles) · [Desempenho](#-desempenho) · [Próximos passos](#-próximos-passos) · [Como funciona](#-como-funciona) · [Créditos](#-créditos)

</div>

> [!IMPORTANT]
> **O jogo não vem junto.** Você precisa da imagem do **seu próprio disco**, na versão europeia (PAL, **SLES-52568**).
> Este repositório não tem a ISO nem arquivos tirados dela, e não há links para baixá-la: não peça e não compartilhe.
> O `pocket.dat` tem arquivos modificados do jogo e também não deve ser distribuído.

## 🌴 O que é

Um port do **Crash Twinsanity** para o PSP. O código do jogo, reescrito em C++ por fãs, é compilado direto para o
processador do PSP e desenha com a placa de vídeo dele. Não é um emulador de PS2: fases, músicas e modelos são lidos do
seu disco enquanto você joga. Os menus e as dicas podem ficar em português, inglês ou espanhol.

O projeto parte do Crash Twinsanity Beyond que é um projeto de port Android ainda não lançado do Crash Twinsanity feito pelo Lawliet. O código do port não é público ainda por causa da beta mas aqui ficam o jogo para baixar,
as novidades e os relatos de defeito.

<table>
<tr>
<td width="50%"><img src="docs/psp/menu.png" alt="Menu principal em discos de água"></td>
<td width="50%"><img src="docs/psp/praia.png" alt="Crash na praia da ilha N. Sanity"></td>
</tr>
<tr>
<td align="center"><sub>Menu novo, em discos de água animados</sub></td>
<td align="center"><sub>Ilha N. Sanity</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/psp/cortex.png" alt="Cortex disfarçado de Coco na floresta"></td>
<td width="50%"><img src="docs/psp/chefe.png" alt="A luta contra o Cortex, com sombras"></td>
</tr>
<tr>
<td align="center"><sub>Cortex disfarçado de Coco, na floresta</sub></td>
<td align="center"><sub>O primeiro chefe, já com sombras</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/psp/caverna.png" alt="A entrada das cavernas"></td>
<td width="50%"><img src="docs/psp/totem.png" alt="O rio do Totem"></td>
</tr>
<tr>
<td align="center"><sub>Cavernas</sub></td>
<td align="center"><sub>O rio do Totem</sub></td>
</tr>
</table>

<img src="docs/psp/idiomas.png" alt="O menu principal em português, espanhol e inglês" width="100%">

<div align="center"><sub>Português, espanhol e inglês: a opção Idioma troca os menus e as dicas na hora</sub></div>
<br>
<div align="center"><sub>Imagens do PPSSPP, na resolução do PSP (480 × 272).</sub></div>

## 🆕 Novidades

**30/12/2026: beta 1**
- **Câmera nas setas.** O PSP não tem o analógico direito, então a pé as setas giram a câmera. No PPSSPP, o segundo analógico também funciona.
- **Personagens piscando: corrigido.** Uma perna, um braço ou a câmera saía do lugar por um quadro. O PS2 corta as casas decimais numa conta de ângulo e o PSP arredonda; agora o resultado é o do PS2 (300 mil rotações comparadas, nenhuma diferente).
- **Mais leve:** nas mesmas cenas, medidas no PPSSPP, o barco ficou 26% mais rápido, a entrada da escola 17% e a aldeia do Totem 13%. No telhado da escola, parado no mesmo ponto, 13%.
- **Engasgo da abertura menor:** na cena do Cortex congelado, preparar texturas e modelos leva menos da metade do tempo.
- **Escola completa:** em 15 trechos com muita coisa na tela, parte do cenário ao fundo não era desenhada.
- **Texturas e modelos** que faltavam por falta de memória voltam a aparecer.
- **Primeiro chefe, cavernas e Totem testados de novo:** do Mecha-Bandicoot derrotado às cavernas, os 11 trechos delas e os 5 do
  Totem rodaram em teste automático sem travar.
- **Explosões de volta:** o fogo da TNT, a nuvem da nitro e outros efeitos (faíscas, brilhos) ficavam escondidos atrás do cenário
  e só apareciam bem perto da câmera. Agora aparecem na hora certa.
- **Português, inglês e espanhol:** a opção Idioma do menu principal troca os menus e as dicas na hora e guarda a escolha.
  As vozes continuam em inglês.
- **Preparado para o modo de repouso do PSP:** os arquivos são abertos de novo ao voltar (testado só em simulação).
- **PSP-1000:** um aviso na tela, em vez de travar.

**30/12/2026**
- **Sombras** dos personagens no chão.
- **Totem completo:** os modelos não somem mais quando há muita coisa na tela. A lista de desenho caiu de 449 KB para 254 KB.
- **`EBOOT.PBP` sem os dados do executável original:** o que falta é lido da sua ISO quando o jogo abre.
- **Avisos de ISO errada:** faltando, estragada, incompleta, modificada ou de outra região. Antes o jogo travava ou nem abria.
- **Primeiro chefe esclarecido:** depois do Cortex começa a segunda fase, contra o Mecha-Bandicoot, e ela roda.

**29/12/2026**
- Título 3D com **POCKET**, ícone e menus novos.
- Partículas, explosões e marcas no chão.
- Game Over, primeiro chefe e cavernas sem travar.

## 🚦 Estado

Atualizado em **30/12/2026**. Roda no PPSSPP, no computador e no celular. **Ainda não foi testado num PSP de verdade, por falta do aparelho.**

| Parte | Situação | Detalhe |
| --- | :---: | --- |
| Título, menus e pausa | ✅ | Logo 3D com **POCKET**; menus novos no início, pausa original |
| Cenário, personagens, luz e céu | ✅ | Com transparências e texturas animadas |
| Mar e ilhas no horizonte | ✅ | |
| Efeitos, músicas e falas | ✅ | |
| Saves | ✅ | Grava e carrega; ficam na pasta `save`, ao lado do jogo |
| Primeira fase | 🟡 | Jogável; testada só em parte |
| Personagens piscando | ✅ | Corrigido na beta 1 |
| Partículas e explosões | ✅ | Poeira, água, giro, TNT e nitro; falta a distorção do ar |
| Marcas no chão | ✅ | Pegadas e anéis na água |
| Sombras | ✅ | Dos personagens, no chão |
| Reflexos | ✅ | O brilho do gelo e dos objetos, com as contas do jogo original |
| Idiomas | ✅ | Menus e dicas em português, inglês e espanhol; vozes em inglês |
| Balanço das folhas | ✅ | As ondas do jogo original |
| Vídeos | 🔴 | São pulados |
| Game Over | ✅ | |
| Aviso de ISO errada | ✅ | Em português e inglês |
| Primeiro chefe | 🟡 | As duas fases rodam (Cortex e Mecha-Bandicoot) e a vitória leva às cavernas, sem travar; a vitória foi provocada em teste, falta vencer jogando |
| Cavernas | 🟡 | Os 11 trechos abrem e se ligam um ao outro até a saída, em teste automático, sem travar e sem modelos sumindo; falta jogar do começo ao fim |
| Totem | 🟡 | Os 5 trechos percorridos por teste automático, sem travar e sem modelos sumindo; falta jogar do começo ao fim |
| Demais fases | 🟡 | Abertas uma a uma em teste automático, sem jogar do começo ao fim; vários defeitos ainda podem aparecer |

<sub>✅ funciona · 🟡 funciona com defeito ou em parte · 🔴 falta fazer · ❔ não se sabe</sub>

## 🎮 Como jogar

Monte esta pasta no cartão de memória do PSP ou na pasta de memória do PPSSPP:

```text
PSP/GAME/CrashBeyond/
├── EBOOT.PBP     o jogo
├── pocket.dat    o título e o logo com POCKET (opcional)
└── crash.iso     a imagem do seu disco, com este nome
```

1. Tire a ISO do **seu disco** europeu no computador (no Windows, por exemplo, com um leitor de DVD e o ImgBurn).
2. Dê a ela o nome `crash.iso` e confira o do jogo: `EBOOT (1).PBP`, por exemplo, não é reconhecido.
3. Abra pelo ícone **Crash Twinsanity Pocket**. A `crash.iso` é um disco de PS2 e não abre sozinha.
4. Para atualizar, troque o `EBOOT.PBP`, e o `pocket.dat` se você usa um. A `crash.iso` nunca muda e os saves continuam.

**Você precisa de:** PPSSPP, ou um PSP-2000 ou superior (pela memória) com firmware customizado; e uns 2,6 GB livres.
Num PSP de verdade ainda é um teste: ninguém confirmou que roda.

> [!IMPORTANT]
> **Este projeto é grátis.** Se você pagou por ele, foi enganado. Baixe só na página de [versões](https://github.com/Lawliet1516/Crash-Twinsanity-PSP/releases) deste repositório: cópias de
> outros lugares podem ter sido alteradas. O código SHA-256 de lá mostra se o seu `EBOOT.PBP` é o original.

Baixe o `EBOOT.PBP` na página de [versões](https://github.com/Lawliet1516/Crash-Twinsanity-PSP/releases). Sem o `pocket.dat` tudo funciona, só
que com o título original.

<details>
<summary><b>O jogo mostrou um aviso sobre a crash.iso</b></summary>

| Aviso | O que fazer |
| --- | --- |
| Falta a crash.iso | Ponha a ISO na mesma pasta do `EBOOT.PBP`, com o nome `crash.iso` |
| Não é uma imagem de disco | O arquivo está compactado, em outro formato ou estragado: ele precisa ser uma `.iso` |
| Não é a versão europeia | A ISO é de outra região ou de outro jogo: só serve a SLES-52568 |
| O jogo foi modificado | Use a ISO original, sem mods nem tradução |
| Está incompleta | A cópia parou no meio: tire a ISO do disco de novo |

</details>

> [!TIP]
> No celular, desligue a economia de bateria do Android: ela reduz a velocidade do processador e pode causar engasgos.

## 🕹️ Controles

| PSP | No jogo original |
| --- | --- |
| Analógico | Analógico esquerdo |
| ✕ ○ □ △ | ✕ ○ □ △ |
| Setas (direcional) | Analógico direito: giram a câmera. Nos menus escolhem; em pranchas e veículos, dirigem |
| Segundo analógico, no PPSSPP | Analógico direito: gira a câmera |
| L / R | L1 / R1 |
| START / SELECT | START / SELECT |

## 📊 Desempenho

Medido no PPSSPP em um computador. O emulador não imita a velocidade real da placa de vídeo do PSP, então
**estes números não valem para o aparelho**.

| Onde | Quadros por segundo |
| --- | :---: |
| Menus | 58–59 |
| Tela de título | 57–58 |
| Começo da primeira fase | 52–54 |
| Entrada da floresta | 44–46 |

No celular (Redmi Note 13 Pro 5G, pelo PPSSPP) roda liso, com engasgos leves a caminho da floresta.

<img src="docs/psp/floresta.png" alt="Entrada da floresta, com caixas de nitro" width="880">

## 🚀 Próximos passos

**Correções**
- [x] Ícone do rosto do Crash na posição certa
- [x] Travamento na entrada do primeiro chefe e na tela de Game Over
- [x] Modelos que somem no Totem
- [x] Personagens que piscam
- [x] Passagem do primeiro chefe para as cavernas
- [ ] Vencer o Mecha-Bandicoot jogando

**Desempenho**
- [ ] Engasgos no caminho da floresta
- [ ] Ilha inteira mais leve: descarte do que não aparece, colisão e fila de desenho

**Efeitos**
- [x] Partículas
- [x] Explosão das caixas de nitro
- [x] Marcas no chão
- [x] Sombras
- [x] Balanço das folhas
- [x] Reflexos
- [ ] Distorção do ar

**Depois**
- [ ] Teste num PSP de verdade
- [ ] Cavernas e Totem jogados do começo ao fim
- [ ] Demais fases
- [ ] Vídeos
- [ ] Tela 16:9

## 🧠 Como funciona

| No PlayStation 2 | No Pocket |
| --- | --- |
| Modelos em pacotes para a VU1 | Convertidos para vértices da placa do PSP na primeira vez que aparecem |
| Contas na VU0 | Refeitas como contas diretas no processador |
| Um quadro por vez | Processador e placa em paralelo, com três telas |
| Sombras num buffer à parte | Volumes contados no stencil da placa do PSP |
| Efeitos na SPU2 | 32 vozes no mixer do PSP; músicas e falas lidas da ISO |
| Dados do executável | Lidos do `SLES_525.68` da sua ISO ao abrir |
| Memory card | Arquivos na pasta `save` |
| Título original | `pocket.dat` substitui só os arquivos trocados; a ISO fica intacta |

**Achou um defeito?** Crie um arquivo vazio `registro.txt` ao lado do `EBOOT.PBP`, repita o defeito e junte o `log.txt` que aparece ali, com uma captura de tela e o lugar onde aconteceu.

## 💛 Créditos

| Quem | O quê |
| --- | --- |
| [Smartkin](https://github.com/Smartkin/twinsanity-reversed) | A descompilação do jogo em C++ |
| [HAB3X](https://github.com/HAB3X/Crash-Twinsanity-Mac) | O porte nativo para Mac |
| [GioPixelGH](https://github.com/GioPixelGH/Crash-Twinsanity-Windows) | O porte para Windows e Linux |
| [Lawliet1516](https://github.com/Lawliet1516) | O Beyond (Android) e o Pocket (PSP) |

Também usa o [pspdev](https://github.com/pspdev) (PSPSDK e newlib), cabeçalhos do PS2SDK, partes do
[TwinsanityEvolved](https://github.com/menaman123/TwinsanityEvolved), de menaman123, e a fonte Luckiest Guy, de Astigmatic.

## 📜 Licença

O `EBOOT.PBP` é grátis: baixe e jogue. Não venda, não mude os créditos e não o apresente como seu.

O port usa código de outras pessoas, com os avisos na pasta [licencas](licencas). A descompilação e o porte para Mac foram
publicados sem licença, e os direitos continuam com os autores.

Crash Twinsanity e Crash Bandicoot são marcas da Activision. PlayStation e PSP são marcas da Sony Interactive Entertainment.
Este é um projeto de fã, sem vínculo com nenhuma delas.
