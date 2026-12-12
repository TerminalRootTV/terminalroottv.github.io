---
layout: post
title: "Orfeo, um App Gratuito para Aprender Piano com Arquivos MIDI"
date: 2026-12-12 08:21:30
image: '/assets/img/multimidia/orfeu.jpg'
description: "🔳 Notas caindo sobre o teclado, detecção de acordes em tempo real e edição de MIDI, tudo de graça!"
icon: 'ion:terminal-sharp'
iconname: 'Multimidia'
tags:
- multimidia
- typescript
- audio
---

![{{ page.title }}]({{ page.image }} '{{ page.description }}')

---

**Orfeo** é um aplicativo gratuito, de código aberto e multiplataforma que transforma qualquer arquivo [MIDI](https://terminalroot.com.br/tags#multimidia) em uma aula interativa de piano. As notas caem sobre um teclado virtual em tempo real, as teclas acendem conforme tocam e você pode reduzir a velocidade, repetir trechos, transpor a música e explorar cada passagem no seu ritmo.

O projeto é escrito com [Electron](https://terminalroot.com.br/2023/11/como-criar-um-mini-projeto-com-electronjs.html) e licenciado sob **GPL-3.0**.

Principais recursos:

+ Importa `.mid`/`.midi` e também MusicXML, Guitar Pro, Capella e karaokê `.kar` (convertidos automaticamente);
+ Notas caindo sobre teclados de 61, 73 ou 88 teclas, com cores por trilha (há tamanhos menores de 25, 37 e 49 teclas para teclados portáteis);
+ **Controle de tempo**: diminui ou aumenta a velocidade sem alterar o tom;
+ **Mudar tom**: transpõe a música inteira por semitons;
+ **Região de loop**: desenhe um loop direto na cascata de notas para treinar uma seção;
+ **Metrônomo** que acompanha as mudanças de andamento do arquivo, com contagem inicial de 1 a 4 compassos;
+ **Tap Tempo**: para músicas cujo metrônomo não bate com o som, você marca o ritmo com a barra de espaço e o Orfeo guarda o ajuste sem modificar o arquivo;
+ Painel de trilhas e **mixer**, com mudo, solo, volume, pan, chorus e reverb por canal;
+ **Modo Foco**: você escuta teclas, baixo e bateria, mas vê somente o teclado;
+ **Exportação de áudio** em MP3 (320 kbps) ou WAV (qualidade de CD);
+ **Modo Apresentação** (`F11`), que mostra apenas o roll e o teclado.


<!-- SQUARE - GAMES ROOT -->
<script async src="//pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script>
<ins class="adsbygoogle"
style="display:inline-block;width:336px;height:280px"
data-ad-client="ca-pub-2838251107855362"
data-ad-slot="5351066970"></ins>
<script>
(adsbygoogle = window.adsbygoogle || []).push({});
</script>

---

## Instalação
Baixe a versão mais recente na página de [releases](https://github.com/Squarebow/Orfeo/releases):

+ **Windows**: instalador `Orfeo-Setup-<versão>.exe` (com atualizações automáticas) ou versão portátil `.exe`. Também está na [Microsoft Store](https://apps.microsoft.com/detail/9NJ9Q01P8JQD);
+ **macOS**: `.dmg` para Apple Silicon (M1 ou superior) ou para Macs Intel;
+ **Linux** *(experimental)*: pacotes `.deb` (Ubuntu, Debian, Mint, Pop!_OS), `.rpm` (Fedora, openSUSE) e `.AppImage` (qualquer distro).

Exemplo no Debian/Ubuntu:
{% highlight bash %}
sudo apt install ./Orfeo-<versão>-linux-amd64.deb
{% endhighlight %}

Exemplo com AppImage:
{% highlight bash %}
chmod +x Orfeo-<versão>-linux-x86_64.AppImage
./Orfeo-<versão>-linux-x86_64.AppImage
{% endhighlight %}

Compilando do código-fonte:

É necessário ter o [Node.js](https://nodejs.org) 20 LTS ou mais recente:
{% highlight bash %}
git clone https://github.com/Squarebow/Orfeo.git
cd Orfeo
npm install
npm run dev
{% endhighlight %}

---

## Utilização
Basta abrir o aplicativo e carregar um arquivo `.mid`, ou dar duplo clique em um `.mid`, `.midi` ou `.kar` para abri-lo com o Orfeo. Na primeira execução há dois tours curtos que mostram onde fica cada recurso.

As configurações ficam na janela de ajustes (`Ctrl` + `,`), organizadas em onze grupos, com busca e descrições. A interface tem traduções feitas pela comunidade, inclusive em **Português**, que podem ser ativadas em *Settings › Language* depois de ligar a opção *Show language switcher*.

Todos os atalhos de teclado e mouse estão listados em [docs/SHORTCUTS.md](https://github.com/Squarebow/Orfeo/blob/main/docs/SHORTCUTS.md).

---

Para mais informações, documentação e dúvidas, acesse os links:
+ Repositório no GitHub: <https://github.com/Squarebow/Orfeo>
+ Página oficial: <https://orfeo.cc>
+ Manual do usuário: <https://orfeo.cc/docs>
+ Releases: <https://github.com/Squarebow/Orfeo/releases>
+ Tradução (Weblate): <https://hosted.weblate.org/engage/orfeo/>

