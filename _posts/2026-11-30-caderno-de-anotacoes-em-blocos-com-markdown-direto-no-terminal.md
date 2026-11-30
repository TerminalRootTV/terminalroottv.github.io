---
layout: post
title: "Caderno de anotações em blocos com Markdown direto no Terminal"
date: 2026-11-30 12:12:28
image: '/assets/img/go/tsuzuri.jpg'
description: "📓 Feito com Go."
icon: 'ion:terminal-sharp'
iconname: 'TUI/Go'
tags:
- go
- tui
- terminal
---

![{{ page.title }}]({{ page.image }} '{{ page.description }}')


---

**Tsuzuri** (綴り) é um caderno de anotações baseado em blocos para o [terminal](https://terminalroot.com.br/tags#terminal), em uma [interface de terminal (TUI)](https://terminalroot.com.br/tags#tui). Suas notas continuam sendo arquivos Markdown comuns, sem banco de dados e sem aprisionamento a um formato: você pode usar o git, sincronizar a pasta e abrir os arquivos em qualquer outro editor.

Ele é distribuído como um único binário, sem dependências, e foi construído com [Bubble Tea](https://github.com/charmbracelet/bubbletea) e [Lip Gloss](https://github.com/charmbracelet/lipgloss).

Entre seus principais recursos estão:

- **Arquivos Markdown comuns:** sem banco de dados, compatível com git e com qualquer editor.
- **Espaço de trabalho completo:** tela inicial, árvore de arquivos, abas, barra de status e 96 temas.
- **Edição modal pelo teclado:** com suporte a mouse, abas não salvas e "Salvar como".
- **Menu de blocos com `/`:** insira títulos, listas de tarefas, tabelas, callouts, blocos de código, imagens e mais.
- **Pré-visualização ao vivo:** com realce de sintaxe, imagens e banners de capa desenhados no próprio terminal.
- **Quadros, calendários, linhas do tempo, gráficos e formulários:** armazenados como texto e editáveis a partir da pré-visualização.
- **Pesquisa rápida:** busca por nomes de arquivos e pelo conteúdo das notas.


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
Existem algumas maneiras de instalar o Tsuzuri: por script de instalação, baixando o binário manualmente ou utilizando [Go](https://terminalroot.com.br/tags#go).

O programa funciona no macOS (Intel e Apple Silicon), no Windows 10/11 e em qualquer distribuição GNU/Linux x86-64. Em outras arquiteturas, como o Raspberry Pi, a instalação deve ser feita com o Go. Também é recomendado instalar uma [Nerd Font](https://www.nerdfonts.com/) no terminal para visualizar corretamente os ícones.

### **[GNU/Linux](https://terminalroot.com.br/tags#gnulinux)** e **[macOS](https://terminalroot.com.br/tags#macos)**
Basta executar o script de instalação:

{% highlight bash %}
curl -fsSL https://raw.githubusercontent.com/jaisuriya-11/tsuzuri/main/install.sh | sh
{% endhighlight %}

### **[Windows](https://terminalroot.com.br/tags#windows)**
No PowerShell, execute:

{% highlight powershell %}
irm https://raw.githubusercontent.com/jaisuriya-11/tsuzuri/main/install.ps1 | iex
{% endhighlight %}

### **Download manual**
Se preferir, baixe o pacote correspondente ao seu sistema na [página de releases](https://github.com/jaisuriya-11/tsuzuri/releases/latest):

- `tsuzuri-macos.tar.gz`
- `tsuzuri-linux.tar.gz`
- `tsuzuri-windows.zip`

Depois, extraia o arquivo e coloque o executável `tsuzuri` em um diretório presente no `PATH`.

### **Utilizando Go**
Caso já tenha o Go instalado:

{% highlight bash %}
go install github.com/jaisuriya-11/tsuzuri/cmd/tsuzuri@latest
{% endhighlight %}

Certifique-se de que o diretório `bin` do Go esteja no seu `PATH`.

---

## Utilização
Com o Tsuzuri instalado, entre na pasta onde ficam suas anotações (qualquer pasta serve; os arquivos `.md` aparecerão no explorador) e execute:

{% highlight bash %}
cd ~/notes
tsuzuri
{% endhighlight %}

Dentro do aplicativo, pressione `?` para ver todos os atalhos disponíveis.

Também é possível usar algumas opções na linha de comando:

{% highlight bash %}
tsuzuri --dir ~/notes          # abre uma pasta específica
tsuzuri --theme <nome>         # escolhe um tema para esta sessão
tsuzuri --list-themes          # lista os temas disponíveis
{% endhighlight %}

---

## Desinstalação
Suas anotações nunca são alteradas. Para remover, basta apagar o binário da mesma forma como foi instalado:

{% highlight bash %}
rm -f /usr/local/bin/tsuzuri ~/.local/bin/tsuzuri   # macOS / GNU/Linux
{% endhighlight %}

No Windows, apague a pasta `%LOCALAPPDATA%\Programs\tsuzuri` e remova-a do `PATH`.

As configurações ficam em:

- **GNU/Linux:** `~/.config/tsuzuri`
- **macOS:** `~/Library/Application Support/tsuzuri`
- **Windows:** `%APPDATA%\tsuzuri`

---

Para mais informações acesse o [repositório](https://github.com/jaisuriya-11/tsuzuri).


