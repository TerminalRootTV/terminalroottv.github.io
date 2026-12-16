---
layout: post
title: "orrery-tui, o Sistema Solar em 3D no seu Terminal"
date: 2026-12-16 18:12:41
image: '/assets/img/python/orrery-tui.jpg'
description: "🔳 Um modelo isométrico e rotacionável do Sistema Solar, com dados reais da NASA!"
icon: 'ion:terminal-sharp'
iconname: 'Python/TUI'
tags:
- python
- tui
---

![{{ page.title }}]({{ page.image }} '{{ page.description }}')

---

**orrery-tui** é um modelo ao vivo, isométrico e rotacionável do Sistema Solar, que roda direto no [terminal](https://terminalroot.com.br/tags#terminal). Foi escrito em [Python](https://terminalroot.com.br/tags#python) e é licenciado sob **MIT**.

As posições dos planetas vêm do **NASA/JPL Horizons**. Cada vetor de estado é convertido em uma órbita kepleriana osculadora, e quando o tempo simulado se afasta mais de 20 dias da época dos dados, o aplicativo busca dados novos em segundo plano.

Além dos planetas, é possível ver luas, asteroides, cometas e até um **mapa das estrelas mais próximas** do Sol.

---

## Instalação
O programa precisa do **Python 3.10+** e de um terminal com suporte a *truecolor*. Windows Terminal, iTerm2, kitty, WezTerm e a maioria dos terminais modernos do Linux funcionam.

Instale com o `pip` e execute:
{% highlight bash %}
pip install orrery-tui
orrery
{% endhighlight %}

Ou, se preferir isolar o aplicativo em seu próprio ambiente, use o [pipx](https://pipx.pypa.io/):
{% highlight bash %}
pipx install orrery-tui
{% endhighlight %}

> Se o comando `orrery` não for encontrado após um `pip install` simples, execute: `python -m orrery`

Para trabalhar no código, clone o repositório e instale em modo editável com as ferramentas de teste:
{% highlight bash %}
git clone https://github.com/tjyank/orrery-tui.git
cd orrery-tui
pip install -e ".[dev]"
python -m pytest
{% endhighlight %}

---

## Utilização
Algumas opções úteis:

+ `--scale log|sqrt|linear` - Compressão da distância radial
+ `--date 1977-09-05` - Inicia em uma data/hora UTC em vez de agora
+ `--offline` - Nunca contata o Horizons: usa o último cache ou as órbitas embutidas
+ `--ascii` - Usa glifos ASCII, para terminais com fontes Unicode ruins
+ `--once --size 140x40` - Imprime um único quadro e sai
+ `--system jupiter` - Inicia na visão do sistema de luas de um planeta
+ `--stars` - Inicia no mapa das estrelas próximas
+ `--fresh` - Ignora e não salva as configurações de visualização
+ `--no-mouse` - Não captura o mouse

Exemplo, vendo o Sistema Solar na data em que a Voyager 1 foi lançada:
{% highlight bash %}
orrery --date 1977-09-05
{% endhighlight %}

Os principais atalhos da visão do Sistema Solar são:

+ `←` `→` ou `h` `l` - Rotaciona em torno do polo da eclíptica
+ `↑` `↓` ou `k` `j` - Inclina a câmera, de lateral até vista de cima
+ `+` `-` - Zoom
+ `i` - Volta para a visão isométrica real
+ `Tab` / `Shift-Tab` - Seleciona o próximo corpo ou o anterior
+ `f` - Segue o corpo selecionado
+ `,` `.` - Tempo mais lento ou mais rápido, inclusive em reverso (de tempo real até 1 ano por segundo)
+ `espaço` - Pausa ou retoma o tempo
+ `t` - Volta para o presente, em tempo real
+ `m` - Alterna a escala de distância: log → sqrt → linear
+ `o` - Alterna as órbitas: todas → só a selecionada → nenhuma
+ `T` - Mostra os rastros por onde cada corpo passou
+ `a` - Gira a câmera automaticamente
+ `p` - Mostra/oculta o painel de informações
+ `?` - Mostra/oculta a legenda de teclas
+ `q` ou `Esc` - Sai

O mouse também funciona: arraste para rotacionar e inclinar, use a roda para zoom e clique em um corpo (ou no nome dele) para selecioná-lo. Dois cliques em um planeta abrem suas luas.

Viajando no tempo:

Pressione `J` para abrir o menu de saltos temporais. Você pode digitar uma data UTC ou um deslocamento em relação ao horário exibido, como `+30d` ou `-2y` (unidades `h`, `d`, `w`, `m` e `y`).

Também há momentos predefinidos, como:
+ O próximo eclipse solar total e o próximo eclipse lunar;
+ As próximas oposições de Marte e Júpiter;
+ O próximo periélio do cometa Halley;
+ O pouso da Apollo 11 e a Voyager 2 em Netuno.

Após um salto longo, o aplicativo usa o modelo offline enquanto o Horizons carrega os dados da nova data. Esse modelo é preciso para os anos de **1800 a 2050**; fora desse intervalo, as posições são apenas aproximadas até os dados reais chegarem.

A câmera, o zoom, a escala, os ajustes e a seleção são salvos ao sair e restaurados na próxima vez, no arquivo:
{% highlight bash %}
~/.config/orrery/settings.json
{% endhighlight %}

No Windows fica em `%APPDATA%\orrery\settings.json`. Use `--fresh` para começar do zero.

---

Para mais informações, acesse os links:
+ Repositório no GitHub: <https://github.com/tjyank/orrery-tui>
+ PyPI: <https://pypi.org/project/orrery-tui/>
+ NASA/JPL Horizons: <https://ssd.jpl.nasa.gov/horizons/>


