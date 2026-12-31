---
layout: post
title: "Mango Editor: uma IDE no terminal escrita em Go"
date: 2026-12-31 12:00:00
image: '/assets/img/go/mango-editor.jpg'
description: "🥭 Um editor para terminal com LSP, Git, Markdown Preview e agentes de IA em um único binário."
icon: 'ion:terminal-sharp'
iconname: 'Go/Terminal'
tags:
- go
- terminal
- dicas
- editor
- comandos
---

![{{ page.title }}]({{ page.image }} '{{ page.description }}')


---

Quem vive no [terminal](https://terminalroot.com.br/tags#terminal) sabe: ter um editor leve é ótimo, mas transformá-lo em uma IDE costuma exigir plugins e muito tempo de configuração. O **Mango Editor** (comando `mg`), criado por [Mark Varga](https://github.com/MarkVarga), tenta resolver isso entregando quase tudo pronto.

Ele é escrito em **Go puro** (`CGO_ENABLED=0`), usa a licença MIT e roda no Linux, macOS, [Windows](https://terminalroot.com.br/tags#windows) e Android (via Termux).

Segundo o próprio projeto, o binário sem símbolos tem cerca de **14 MB**, o editor consome entre **15 e 30 MB** de RAM (sem contar os servidores LSP) e abre em **10 a 25 ms** no desktop.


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

## Recursos
+ **Três áreas de trabalho:** Editor (`Alt+1`), Git (`Alt+2`) e Agentes/Terminais (`Alt+3`);
+ **LSP:** vários servidores por arquivo, autocompletar, ir para definição, referências, renomear e instalação automática de servidores;
+ **Git:** interface inspirada no Magit, com *stage* por arquivo, trecho ou linha, *stash* e *blame*;
+ **Agentes de IA:** terminais embutidos para Claude Code, Codex, OpenCode, Aider e outros;
+ **Mentor Mode:** um modo guiado que marca pontos no código para você aprender praticando;
+ **Edição:** múltiplos cursores, `.editorconfig`, *Markdown Preview* e modo modal **Meow** opcional;
+ **Visual:** 12 temas claros e escuros, com pré-visualização ao vivo (`Ctrl+K t`).

---

## Dependências
Para instalar, você precisa do [Go](https://go.dev/dl/) **1.27** ou superior e, para compilar pelo código-fonte, do [Git](https://terminalroot.com.br/tags#git).

Os recursos de Git usam o comando `git` do sistema. Já as funções de IA dependem de uma ferramenta de linha de comando ou API que você já tenha, como o Ollama.

---

## Instalação
A forma mais rápida:

{% highlight bash %}
go install github.com/MarkVarga/mango-editor/cmd/mg@latest
{% endhighlight %}

> O binário vai para `$(go env GOPATH)/bin`, confira se esse diretório está no seu `PATH`.

Ou compilando pelo código-fonte (exemplo para sistemas [Unix-like](https://terminalroot.com.br/tags#unix)):

{% highlight bash %}
git clone https://github.com/MarkVarga/mango-editor.git
cd mango-editor
go build -ldflags="-s -w" -o mg ./cmd/mg
sudo install -m 755 mg /usr/local/bin/mg
{% endhighlight %}

> **Atenção:** existe outro editor chamado `mg` (um clone leve do Emacs). Se você o tiver instalado, rode `which -a mg` para saber qual está sendo executado.

---

## Uso
{% highlight bash %}
# Tela de boas-vindas com projetos e arquivos recentes
mg

# Abre o diretório atual
mg .

# Abre um arquivo direto na linha 42
mg main.go:42

# Mostra a versão
mg --version
{% endhighlight %}

---

## Principais atalhos
O atalho que você precisa memorizar é o `Ctrl+K`, que abre um menu com os comandos. Com `Ctrl+K ?` você vê a lista completa.

| Atalho | Ação |
|---|---|
| `Ctrl+K Space` | Paleta de comandos |
| `Ctrl+K p` | Abrir arquivo rapidamente |
| `Ctrl+K /` | Buscar e substituir no projeto |
| `Ctrl+K b` | Focar na árvore de arquivos |
| `Ctrl+K d` | Ir para a definição |
| `Ctrl+D` | Selecionar a próxima ocorrência |
| `Ctrl+S` / `Ctrl+Q` | Salvar / Sair |

---

## Configuração
As opções ficam em um arquivo `config.json`. Para descobrir onde ele está:

{% highlight bash %}
mg --config-path
{% endhighlight %}

Exemplo:

{% highlight json %}
{
  "theme": "mango-midnight-dusk",
  "tabWidth": 4,
  "wordWrap": true,
  "formatOnSave": true
}
{% endhighlight %}

---

Se quiser desinstalar, basta remover o binário:

{% highlight bash %}
rm "$(which mg)" # use sudo se instalou em /usr/local/bin
{% endhighlight %}

---

Para mais informações acesse o [repositório do Mango Editor no GitHub](https://github.com/MarkVarga/mango-editor).



