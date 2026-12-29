---
layout: page
title: "Rootman The Dev"
permalink: "/rootman/"
image: '/assets/img/gamedev/rootman-the-dev/rootman-the-dev.png'
description: 'A saga de todo Distro hopping resumida em um jogo!'
---

![{{ page.title }}]({{ page.image }} "{{ page.description }}")

---

> [ENGLISH VERSION](https://en.terminalroot.com.br/rootman)

**Rootman The Dev** é um jogo de plataforma 2D desenvolvido com [C++](https://terminalroot.com.br/cpp) usando a biblioteca [SFML](https://terminalroot.com.br/sfml).

Conta a história/saga de um desenvolvedor que inicia sua jornada de migração para distros [GNU](https://terminalroot.com.br/tags#gnu)/[Linux](https://terminalroot.com.br/tags#gnulinux) partindo do [Windows](https://terminalroot.com.br/tags#windows).

O jogo é composto por 10 fases, onde cada fase representa um sistema operacional e uma interface gráfica ou gerenciador de janelas específico. Para passar de fase, você precisa coletar terminais e encontrar o GNU, que só aparece depois de coletados, no mínimo, 100 terminais.

Cada fase possui inimigos e desafios baseados em vírus, gerenciadores de pacotes, bugs, janelas, falhas, processos... tudo relacionado àquele sistema. Na batalha final, você ainda precisa digitar comandos a tempo para evitar danos.

Você começa no Windows (Windowsland), depois vai para o Ubuntu (Ubuntuland) e segue até o final, com surpresas durante o processo. Ao final você vê o resultado de ter completado essa jornada, mas é preciso lembrar: o jogo não é fácil!

Antes de começar, escolha a dificuldade: **Fácil**, **Médio** ou **Difícil**. O jogo está disponível em português, inglês e espanhol.

A cada ponto de restauração que você atingir, você ganha mais uma vida.

---

## Controles do Rootman
1. **← →** fazem o Rootman correr, e **A / D** fazem andar (um toque no **Shift** esquerdo inverte essas teclas);
2. **Espaço**, **W** ou **↑** para pular (segure para ir mais alto);
3. **↓** ou **S** para agachar;
4. **C** para dar socos (3 por fase);
5. **X** para arremessar um objeto e mandar o inimigo para o `cat /dev/null > enemy` (3 por fase);
6. **Z** para rolar no chão;
7. **↑ / ↓** (ou **W / S**) para subir e descer escadas;
8. **M** liga/desliga o som e **Esc** abre a opção de sair.

Para pausar o jogo, basta teclar **F2** ou minimizar a janela interna, bem como sair/enecerrar é só clicar no **X** da janela interna.

Você tem 3 pontos de vida. Pular em cima de alguns inimigos também os derrota.

---

## Sobre as fases
### 1. Windowsland
Onde tudo começa. Você encontrará bugs, lixeiras que arremessam lixo, o Clippy com suas "dicas", enxurradas de caixas de erro e vazamentos de memória. Errou? Tela azul!

### 2. Ubuntuland
Rampas e túneis, com OOM Killer, fork bombs, o apt daemon, Snaps pulantes, processos fantasmas, o Apport e um Atualizador que despenca.

### E depois?
Aí é surpresa! São mais 8 fases, e cada uma você só descobre chegando lá. O que dá para adiantar:

- daemons malditos travando o seu caminho;
- musl e glibc disputando quem vai corromper o seu `malloc()` primeiro;
- forks sem freio, ponteiros soltos e um belo *segmentation fault* esperando um passo em falso;
- dependências circulares que se multiplicam enquanto a compilação não termina;
- um `rm -rf / --no-preserve-root` correndo atrás de você (não olhe para trás);
- firewalls que bloqueiam tudo e *jails* das quais só se sai no braço;
- uma horda de inimigos que invertem seus controles, teletransportam e engolem o que você arremessa;
- um chefe final de 6 braços que só respeita quem sabe digitar o comando certo. `bash: command not found` não será perdoado.

---

## Onde conseguir
> No momento está disponível somente na **Itch.io**, mas já estamos trabalhando para futuramente disponibilizar na **Steam** e também outras plataformas.

<a href="https://cutt.ly/7yXIJfmB" class="btn btn-lg btn-danger btn-block my-2 py-3">
  <i class="fas fa-graduation-cap"></i> Comprar na Itch.io
</a>

## Jogue o Demo gratuitamente
+ Download para Windows(.exe): <https://github.com/terroo/rootman/releases/download/appimage/Rootman-Demo-windows.zip>
+ Download para GNU/LInux(AppImage): <https://github.com/terroo/rootman/releases/download/appimage/Rootman-Demo-x86_64.AppImage>


---

## Veja algumas capturas de tela do Rootman The Dev
> As capturas de tela estão em Português, mas lembrando que o jogo pode ser jogado em Inglês e Espanhol também, logo, todos os textos estarão nos idiomas escolhidos ou detectados pelo próprio jogo.

> Fase 1 → Windowsland
![Fase 1 → Windowsland](/assets/img/gamedev/rootman-the-dev/rootman-01.png) 

> Pausa em Windowsland
![Pausa em Windowsland](/assets/img/gamedev/rootman-the-dev/rootman-02.png) 

> Quando perde as 3 vidas em Windowsland
![Quando perde as 3 vidas em Windowsland](/assets/img/gamedev/rootman-the-dev/rootman-03.png) 

> Quando passa da Windowsland para a Ubuntuland
![Quando passa da Windowsland para a Ubuntuland](/assets/img/gamedev/rootman-the-dev/rootman-04.png) 

> Menu de fases desbloqueadas
![](/assets/img/gamedev/rootman-the-dev/rootman-05.png)

> Fase 2 → Ubuntuland
![Menu de fases desbloqueadas](/assets/img/gamedev/rootman-the-dev/rootman-06.png)

> Pausa em Ubuntuland(ela usa GNOME, mas cada fase tem seu Ambiente desktop ou gerenciador de janelas específico)
![Pausa em Ubuntuland(ela usa GNOME, mas cada fase tem seu Ambiente desktop ou gerenciador de janelas específico)](/assets/img/gamedev/rootman-the-dev/rootman-07.png)

> Quando perde as 3 vidas em Ubuntuland
![Quando perde as 3 vidas em Ubuntuland](/assets/img/gamedev/rootman-the-dev/rootman-08.png)

> SPOILER, essa é uma parte da Gentooland, mas a ordem dela, com certeza, não é uma das primeiras! :)
![SPOILER, essa é uma parte da Gentooland, mas a ordem dela, com certeza, não é uma das primeiras! :)](/assets/img/gamedev/rootman-the-dev/rootman-09.png)


