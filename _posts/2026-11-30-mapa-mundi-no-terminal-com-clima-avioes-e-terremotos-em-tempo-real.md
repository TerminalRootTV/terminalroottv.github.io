---
layout: post
title: "Mapa-múndi no Terminal com clima, aviões e terremotos em tempo real"
date: 2026-11-30 12:08:56
image: '/assets/img/python/terrascope.jpg'
description: "🌍 Feito com Python."
icon: 'ion:terminal-sharp'
iconname: 'TUI/Python'
tags:
- python
- tui
- terminal
---

---

![{{ page.title }}]({{ page.image }} '{{ page.description }}')

---

**Terrascope** é um mapa-múndi interativo para o [terminal](https://terminalroot.com.br/tags#terminal). Ele desenha países, nomes de lugares, aeronaves ao vivo, clima das cidades, radar meteorológico, terremotos e as faixas de dia e noite usando `curses`, células Unicode Braille e cores do terminal, tudo isso em uma [interface de terminal (TUI)](https://terminalroot.com.br/tags#tui).

O programa é leve na instalação: os dados maiores dos mapas são baixados para um cache do usuário na primeira vez em que são necessários e reutilizados nas execuções seguintes.

Entre seus principais recursos estão:

- **Mapa renderizado em Braille:** países, divisões de estados/províncias e cidades, com mais detalhes conforme você aplica zoom.
- **Aeronaves ao vivo:** posições, trilhas e categorias de aviões, além de marcadores de aeroportos.
- **Clima das cidades:** condições atuais, painel de previsão e sobreposição de radar.
- **Terremotos:** eventos sísmicos exibidos diretamente no mapa.
- **Camada de dia e noite:** faixas de luz, informações do Sol e da Lua e seleção de fuso horário.
- **Teclado e mouse:** navegue com `WASD` ou setas, arraste para mover e use a roda para zoom.
- **Modo offline:** execute usando apenas os dados já armazenados em cache.
- **Configuração em YAML:** personalize cores, zoom e camadas por arquivo ou por linha de comando.
- **Sem telemetria:** o projeto não possui análises nem rastreamento.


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
Existem algumas maneiras de instalar o Terrascope. Você pode utilizar o [pipx](https://terminalroot.com.br/tags#python), o Homebrew, o Nix ou executar diretamente a partir do código-fonte.

Antes de começar, vale observar os requisitos:

- **Python 3.10 ou superior** no macOS ou GNU/Linux/Unix;
- Um terminal com suporte a **UTF-8**;
- Um terminal com suporte a 256 cores ou true-color para melhor aparência;
- Acesso à rede para o download inicial dos mapas e para as camadas ao vivo (opcional).

As dependências Python são instaladas automaticamente: `numpy`, `Pillow` e `PyYAML`.

> O projeto informa suporte para macOS e Linux/Unix. No Windows, uma alternativa é utilizar o [WSL](https://terminalroot.com.br/tags#windows).

### **[pipx](https://terminalroot.com.br/tags#python)**
Para o uso normal, essa é a maneira mais simples:

{% highlight bash %}
pipx install terrascope
terrascope
{% endhighlight %}

### **[macOS](https://terminalroot.com.br/tags#macos)** — Homebrew
No macOS (ou onde houver Homebrew), adicione o tap do projeto e instale:

{% highlight bash %}
brew tap a-shygun/terrascope https://github.com/a-shygun/Terrascope.git
brew install a-shygun/terrascope/terrascope
{% endhighlight %}

### **[GNU/Linux](https://terminalroot.com.br/tags#gnulinux)** — Nix
Se você utiliza Nix, pode executar a partir de uma cópia do repositório:

{% highlight bash %}
nix run ./packaging/nix
{% endhighlight %}

O repositório também inclui uma receita para o Arch Linux na pasta `packaging/`.

### **Compilando a partir do código-fonte**
Para desenvolvimento local:

{% highlight bash %}
git clone https://github.com/a-shygun/terrascope.git
cd terrascope
python3 -m venv .venv
source .venv/bin/activate
pip install -e .
terrascope
{% endhighlight %}

Também é possível executar sem instalar o comando:

{% highlight bash %}
PYTHONPATH=src python3 -m terrascope
{% endhighlight %}

---

## Utilização
Com o Terrascope instalado, basta abrir o terminal e executar:

{% highlight bash %}
terrascope
{% endhighlight %}

Na primeira execução, o programa baixa arquivos GeoJSON do Natural Earth para o diretório `$XDG_CACHE_HOME/terrascope`. Caso a variável não esteja definida, o padrão é `~/.cache/terrascope`. Os nomes e abreviações de países, além de nomes e localizações de aeroportos, já vêm embutidos e funcionam offline.

Comandos úteis para o cache:

{% highlight bash %}
terrascope --show-paths
terrascope --clear-cache
terrascope --offline
{% endhighlight %}

### Opções comuns

{% highlight bash %}
terrascope --help                         # todas as opções e valores padrão
terrascope --tab weather --offline        # abre uma aba usando apenas dados em cache
terrascope --panel-orientation vertical   # coloca o painel em uma barra lateral esquerda
terrascope --no-radar --no-airports       # desativa sobreposições opcionais
terrascope --disable-layer night          # inicia com uma camada desativada
terrascope --config ~/terrascope.yaml     # carrega configurações adicionais
terrascope --set 'map.zoom.max=128'       # altera uma configuração nesta execução
terrascope --dump-config                  # mostra as configurações efetivas
terrascope --list-keys                    # mostra os atalhos de teclado ativos
{% endhighlight %}

As flags da linha de comando sobrescrevem a configuração durante a execução, e o `--set` sobrescreve as flags.

### Abas e camadas

- **MAP:** mapa-múndi base com países, estados/províncias e cidades, conforme o zoom.
- **TIME:** faixas de dia e noite, informações do Sol e da Lua e seleção de fuso horário.
- **WEATHER:** clima das cidades, painel de previsão, radar e terremotos do USGS.
- **PLANES:** posições de aeronaves do OpenSky, trilhas, categorias e aeroportos.

### Atalhos

| Tecla                | Ação                                          |
| -------------------- | --------------------------------------------- |
| `1`-`9`              | Alternar entre abas                           |
| `WASD` ou setas      | Mover o mapa                                  |
| `+` / `-`            | Aumentar / diminuir o zoom                    |
| `0`                  | Redefinir a visualização                      |
| Arrastar com mouse   | Mover o mapa                                  |
| Roda do mouse        | Zoom                                          |
| Clique do mouse      | Selecionar um marcador ou rótulo              |
| `<` / `>`            | Percorrer seleções sobrepostas                |
| `/`                  | Pesquisar                                     |
| `O`                  | Abrir o filtro                                |
| `H`                  | Mostrar ou ocultar o painel                   |
| `?`                  | Abrir a ajuda                                 |
| `Esc`                | Fechar prompts ou limpar seleção/filtro       |
| `Q`                  | Sair                                          |

E os atalhos específicos de cada camada:

| Tecla     | Camada                                |
| --------- | ------------------------------------- |
| `P`       | Voos                                  |
| `K`       | Aeroportos na aba de aviões           |
| `C`       | Rótulos de clima das cidades          |
| `E`       | Terremotos                            |
| `N`       | Camada de dia e noite                 |
| `L`       | Modo de preenchimento/tonalidade      |
| `[` / `]` | Controle de tempo, quando disponível  |

---

## Configuração
Na primeira execução, o Terrascope copia as configurações padrão para o seu diretório pessoal:

{% highlight bash %}
~/.config/terrascope/default.yaml
{% endhighlight %}

Se `XDG_CONFIG_HOME` estiver definido, será usado `$XDG_CONFIG_HOME/terrascope/default.yaml`. Arquivos existentes são mantidos nas atualizações.

Você pode sobrescrever configurações sem editar o pacote:

{% highlight bash %}
terrascope --config ~/terrascope.yaml
terrascope --set 'map.zoom.max=128'
terrascope --set 'map.land_color="#101018"'
{% endhighlight %}

---

## Fontes de dados
O Terrascope reúne informações de diversos serviços públicos:

- **Natural Earth:** contornos de países e estados/províncias e locais povoados;
- **OpenSky Network:** posições de aeronaves;
- **Open-Meteo:** clima e previsões das cidades;
- **RainViewer:** radar meteorológico (uso pessoal/educacional, com atribuição obrigatória);
- **USGS:** terremotos;
- **Cálculos estilo NOAA/Meeus:** informações de dia, noite e Lua.

Cada fonte possui suas próprias regras de disponibilidade e limite de requisições. Quando quiser rodar apenas com dados em cache, utilize `--offline`.

Sobre privacidade: o projeto não possui telemetria nem análises. Com as camadas ao vivo ativadas, as requisições vão para os provedores de dados, que recebem o seu endereço IP e o User-Agent do Terrascope. As requisições de clima incluem as coordenadas das cidades exibidas.

---

> **Observação:** o próprio autor classifica o projeto como software em fase inicial. O mapa, as abas, a navegação e as camadas ao vivo já funcionam, mas a API e detalhes visuais ainda podem mudar.

Para mais informações acesse o [repositório](https://github.com/a-shygun/Terrascope).


