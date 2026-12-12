---
layout: post
title: "ASM Editor, uma IDE Web para Aprender Assembly"
date: 2026-12-12 13:04:11
image: '/assets/img/assembly/asm-editor.jpg'
description: "🔳 Escreva, execute e depure M68K, MIPS, RISC-V, x86 e Z80 direto no navegador!"
icon: 'ion:terminal-sharp'
iconname: 'Assembly'
tags:
- assembly
---

![{{ page.title }}]({{ page.image }} '{{ page.description }}')

---

**ASM Editor** é uma [IDE web](https://terminalroot.com.br/tags#ide) para escrever, executar e aprender código [Assembly](https://terminalroot.com.br/tags#assembly) das arquiteturas **M68K**, **MIPS**, **RISC-V**, **x86** e **Z80**, com foco no ensino e na aprendizagem.

Ele traz diversas ferramentas de depuração e inspeção para ajudar você a entender o que cada instrução faz, sem precisar instalar simuladores separados para cada arquitetura.

O projeto é escrito com [SvelteKit](https://kit.svelte.dev/) e WebAssembly, e usa o editor [Monaco](https://microsoft.github.io/monaco-editor/), o mesmo do VS Code. Também foi descrito no artigo científico *ASM Editor: Understanding Language Abstractions Through Assembly Programming*, apresentado na conferência IEEE EDUCON 2026, no Cairo.

Os principais recursos do aplicativo:

+ Autocompletar e realce de sintaxe;
+ Executar o programa por inteiro ou passo a passo;
+ *Breakpoints* e **desfazer a execução** (voltar instruções);
+ Compilar **C/C++** para Assembly e executar, para entender como o código é rodado pela máquina;
+ Periféricos embutidos: terminal, tela, teclado, mouse e sistema de arquivos;
+ Inspeção de cada registrador e endereço de memória, mostrando o que mudou a cada instrução;
+ Criar e gerenciar projetos no próprio aplicativo e compartilhar por links ou arquivos de projeto;
+ Erros e avisos úteis, pensados para quem está aprendendo;
+ Documentação e *intellisense* embutidos, com modos de endereçamento, descrições e exemplos;
+ Configurações e atalhos personalizáveis, inclusive temas;
+ O editor pode ser **incorporado (embed)** em outros sites, e é possível criar provas, algo útil para escolas e universidades;
+ Cursos interativos para cada linguagem Assembly, para aprender baixo nível do zero.
+ Além de outros recursos, inclusive para depuração.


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

## Utilização
Não é preciso instalar nada. Basta acessar a página oficial:

<https://asm-editor.specy.app>

Os projetos ficam salvos **localmente no navegador**, e como o aplicativo também funciona **offline**, você pode criar e gerenciar tudo por ele mesmo.

A documentação embutida também está disponível como página separada:

<https://asm-editor.specy.app/documentation>

Se você é professor ou mantém um blog de tutoriais, pode incorporar o editor na sua página, definindo o código inicial e configurações adicionais. O gerador fica em:

<https://asm-editor.specy.app/embed>

Cada arquitetura usa um simulador próprio, todos do mesmo autor e rodando no navegador:

+ **MIPS**: [MARS](https://github.com/Specy/mars), escrito em Java e compilado para JavaScript;
+ **RISC-V**: [RARS](https://github.com/Specy/rars), escrito em Java e compilado para JavaScript;
+ **Z80**: [trs80](https://github.com/Specy/trs80), assembler e máquina;
+ **x86**: [x86-js](https://github.com/Specy/x86-js), escrito em C e compilado para WebAssembly;
+ **C/C++**: a compilação é feita pelo [Compiler Explorer](https://godbolt.org/).

Se quiser rodar na sua máquina ou contribuir, instale o [mise](https://mise.jdx.dev/), que prepara as ferramentas do repositório: Node.js, pnpm, Java, Maven e wasm-pack.

Depois execute:
{% highlight bash %}
git clone --recurse-submodules https://github.com/Specy/asm-editor.git
cd asm-editor
mise install
pnpm install
pnpm dev
{% endhighlight %}

O comando `pnpm dev` compila os emuladores e depois inicia o servidor de desenvolvimento. Na primeira execução os emuladores são compilados a partir do código-fonte, o que leva alguns minutos, mas ficam em *cache* nas próximas vezes.

Para gerar a versão final do aplicativo na pasta `build/`:
{% highlight bash %}
pnpm build
{% endhighlight %}

Ao desenvolver, você pode verificar apenas os arquivos que diferem da branch `main`:
{% highlight bash %}
pnpm changed
{% endhighlight %}

Antes de concluir uma alteração, rode as verificações completas, como faz o CI:
{% highlight bash %}
pnpm format:check
pnpm lint
pnpm check
pnpm test
{% endhighlight %}

---

Para mais informações, acesse os links:
+ Repositório no GitHub: <https://github.com/Specy/asm-editor>
+ Página oficial: <https://asm-editor.specy.app>
+ Documentação: <https://asm-editor.specy.app/documentation>
+ Gerador de embed: <https://asm-editor.specy.app/embed>
+ Artigo científico (IEEE): <https://doi.org/10.1109/EDUCON67543.2026.11574463>
