---
layout: post
title: "BamboUI: interfaces gráficas em C++20 renderizadas na GPU"
date: 2026-12-31 12:00:00
image: '/assets/img/cpp/bamboui.jpg'
description: "🎍 Uma biblioteca de UI nativa em C++20 com API fluente e renderizador WebGPU."
icon: 'ion:terminal-sharp'
iconname: 'C++/WebGPU'
tags:
- cpp
- gui
- dicas
- webgpu
- comandos
---

![{{ page.title }}]({{ page.image }} '{{ page.description }}')


---

Quem cria interface gráfica em [C++](https://terminalroot.com.br/tags#cpp) geralmente acaba no Qt, no GTK ou no Dear ImGui. O **BamboUI**, da equipe [Scrakk](https://github.com/Scrakk-Team), é mais uma opção: uma biblioteca nativa em **C++20**, com API fluente inspirada no Tailwind e renderização 100% na GPU via **WebGPU** (Dawn).

Não há Rust, *virtual DOM* nem macros de marcação: a interface é uma função C++ comum. O projeto é open source (Apache-2.0) e tem suporte a Linux e [Windows](https://terminalroot.com.br/tags#windows); o macOS ainda é experimental.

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
+ **Componentes prontos:** botões, inputs, editor de código, markdown, terminal e outros;
+ **Layout:** *flex*, *block* e *grid*, parecidos com os do CSS;
+ **Efeitos:** animações, *shaders* WGSL, Canvas2D e Scene3D;
+ **Desenvolvimento:** *hot reload* e DevTools;
+ **Reatividade:** atualizações automáticas com `Signal<T>`.

---

## Desempenho
No teste publicado pelo próprio projeto (painel com 25 cards e 32 barras animadas a 60 Hz, em um Core i3-3240 com Linux):

| Métrica | BamboUI | egui | iced | GPUI |
|---|---|---|---|---|
| Primeira renderização (ms) | 38,2 | 137,1 | 141,8 | 376,5 |
| Memória RSS (MiB) | 46,0 | 138,7 | 127,1 | 166,1 |
| CPU (%) | 11,5 | 12,8 | 10,8 | 20,5 |
| App + biblioteca (MiB) | 33,0 | 20,8 | 23,3 | 163,3 |

Repare que ele não vence em tudo: o iced usou menos CPU nesse cenário, e egui e iced geraram arquivos menores.

---

## Dependências
Você precisa de CMake 3.22 ou superior, [Git](https://terminalroot.com.br/tags#git), Ninja, um compilador C++20, GLFW 3, HarfBuzz, FreeType e ICU. O Dawn é baixado automaticamente.

No Debian/Ubuntu:

{% highlight bash %}
sudo apt update
sudo apt install git cmake ninja-build g++ \
    libglfw3-dev libharfbuzz-dev libfreetype-dev libicu-dev
{% endhighlight %}

---

## Compilar e testar
{% highlight bash %}
git clone https://github.com/Scrakk-Team/bamboui.git
cd bamboui
./build.sh --linux
./build/bamboo_text_example
{% endhighlight %}

O último comando abre a galeria de componentes.

---

## Exemplo de código
Uma janela com um texto:

{% highlight cpp %}
#include <bamboo/bamboo.hpp>

using namespace bamboo;

Element view(Ui& ui) {
    const Theme& t = ui.theme();
    Element surface = ui.components().create(
        "base", ui, Props{}.set("padding", 32.0).set("gap", 12.0));
    Element title = ui.components().create(
        "text", ui, Props{}.set("value", "Hello, **BamboUI**").set("size", 28.0));
    title.text_color(t.fg);
    surface.child(title);
    return surface;
}

int main() {
    WindowOptions options;
    options.title = "Hello, BamboUI";
    options.width = 800;
    options.height = 500;
    return App::run(options, Theme::dark(), view);
}
{% endhighlight %}

---

Para mais informaçõea acesse o [repositório do BamboUI no GitHub](https://github.com/Scrakk-Team/bamboui) e veja a [documentação oficial](https://bamboui.art/docs).


