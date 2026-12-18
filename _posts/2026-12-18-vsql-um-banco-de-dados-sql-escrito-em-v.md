---
layout: post
title: "vsql, um Banco de Dados SQL escrito em V"
date: 2026-12-18 10:08:16
image: '/assets/img/vlang/vsql.jpg'
description: "🔳 Banco de dados SQL transacional em um único arquivo, compatível com clientes PostgreSQL!"
icon: 'ion:terminal-sharp'
iconname: 'V/Banco de Dados'
tags:
- vlang
- sql
- database
---

![{{ page.title }}]({{ page.image }} '{{ page.description }}')

---

**vsql** é um banco de dados [SQL](https://terminalroot.com.br/tags#sql) transacional, que segue o padrão SQL, escrito em [V](https://terminalroot.com.br/2022/01/vlang-a-linguagem-de-programacao-que-vem-fazendo-muito-sucesso.html) puro e **sem nenhuma dependência**.

[Veja aqui como instalar a linguagem de programação V(Vlang)](https://terminalroot.com.br/2022/01/vlang-a-linguagem-de-programacao-que-vem-fazendo-muito-sucesso.html):
+ <https://terminalroot.com.br/2022/01/vlang-a-linguagem-de-programacao-que-vem-fazendo-muito-sucesso.html>

Ele guarda o banco inteiro em um **único arquivo** (ou na memória), e pode ser usado de três formas: pelo terminal (CLI), por qualquer cliente PostgreSQL, graças ao servidor embutido compatível com o protocolo, ou embutido dentro dos seus próprios programas em V (ou C/C++).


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
Existem várias formas de instalar, dependendo de como você quer usar:

+ Docker, a forma mais fácil se você já tem o Docker instalado;
+ Binários pré-compilados para macOS, Windows e Linux, que não exigem o V instalado;
+ Gerenciador de pacotes do V, melhor opção para usar como biblioteca;
+ Compilar do código-fonte, melhor opção para quem quer modificar ou contribuir.

Via Docker:
{% highlight bash %}
docker pull elliotchance/vsql:latest
{% endhighlight %}

Os binários pré-compilados estão na página de [releases](https://github.com/elliotchance/vsql/releases).

Para usar como biblioteca nos seus projetos em V:
{% highlight bash %}
v install elliotchance.vsql
{% endhighlight %}

Para compilar do zero:
{% highlight bash %}
git clone https://github.com/elliotchance/vsql.git
cd vsql
make bin/vsql
{% endhighlight %}

---

## Utilização pelo terminal
Para ver a lista de comandos e as opções de cada um:
{% highlight bash %}
vsql help
vsql <comando> -help
{% endhighlight %}

O comando `cli` abre um prompt para executar instruções SQL. O arquivo é criado se não existir:
{% highlight bash %}
vsql cli test.vsql
{% endhighlight %}

{% highlight sql %}
vsql> CREATE TABLE foo (a INT);
vsql> INSERT INTO foo (a) VALUES (5678);
vsql> SELECT * FROM foo;
{% endhighlight %}

Os resultados são exibidos como tabela, com números alinhados à direita. Para sair, digite `exit` ou pressione `Ctrl + c`.

Se quiser controlar as transações manualmente, desative o *autocommit*:
{% highlight bash %}
vsql cli -autocommit=false test.vsql
{% endhighlight %}

Também é possível abrir mais de um arquivo. Os demais são anexados como catálogos adicionais, cada um com o nome do arquivo até o primeiro ponto:
{% highlight bash %}
vsql cli main.vsql archive.vsql
{% endhighlight %}

{% highlight sql %}
vsql> SELECT * FROM archive.public.orders;
{% endhighlight %}

Importando dados:

O comando `in` carrega um arquivo SQL, CSV, TSV ou JSON para dentro de um banco:
{% highlight bash %}
vsql in mydatabase.vsql < myfile.sql
{% endhighlight %}

Exemplo importando um CSV e mapeando colunas:
{% highlight bash %}
vsql in -file people.csv -table PEOPLE -map surname=LAST_NAME -map id=ID mydatabase.vsql
{% endhighlight %}

Existe até o parâmetro `-compat sqlite3`, que carrega SQL escrito para o SQLite, como a saída do comando `.dump`, o que ajuda quem quer migrar de um para o outro.

Interface web:
> O comando `app` inicia um servidor web para navegar e consultar arquivos de banco de dados pelo navegador. Basta abrir o endereço que ele imprimir no terminal.

Usando como biblioteca em V:

O vsql também pode ser usado dentro dos seus programas em [V](https://terminalroot.com.br/tags#vlang). Todos os comandos SQL são executados com `query()`:

{% highlight v %}
import elliotchance.vsql.vsql

fn example() ! {
	mut db := vsql.open('test.vsql')!

	db.query('CREATE TABLE foo (a INT)')!
	db.query('INSERT INTO foo (a) VALUES (123)')!

	result := db.query('SELECT * FROM foo')!
	for row in result {
		println(row.get_f64('A')!)
	}
}
{% endhighlight %}

> O nome do arquivo `:memory:` cria um banco inteiramente em memória: é mais rápido, mas todos os dados são perdidos ao fechar a conexão.

---

Para mais informações, documentação e dúvidas, acesse os links:
+ Repositório no GitHub: <https://github.com/elliotchance/vsql>
+ Documentação: <https://vsql.readthedocs.io>
+ Instalação: <https://vsql.readthedocs.io/en/latest/install.html>
+ CLI: <https://vsql.readthedocs.io/en/latest/cli.html>
+ Servidor PostgreSQL: <https://vsql.readthedocs.io/en/latest/server.html>
+ Releases: <https://github.com/elliotchance/vsql/releases>


