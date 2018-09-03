![Logo Fecomercio SENAC](http://www.senacrs.com.br/imagens/logo_fecomercio_senac.png)
______
# Goblin's Aid - Ajudante de Ficha de RPG 
<p align="center">
<img src="https://user-images.githubusercontent.com/28794961/41848186-ff8e4b44-7852-11e8-97eb-5b98b00725e1.png" width="400" height="350"/> Protótipo de logo
</p>

### Discente: Tibiriçá Oliveira dos Santos
#### Email: tibirasantos3b@gmail.com
#### Orientador: Prof. Esp. Dartagnan Dias de Farias.
#### [Versão Beta do Sistema](https://goblinsaid.herokuapp.com/)

### Resumo

_Goblin's Aid_ é um ajudante pessoal de montagem e administração de ficha de personagem de _RPG(Role Playing Game)_.

Inicialmente o projeto será criado para suprir os requisitos da ficha do sistema _**D&D 5e** (DUNGEONS & DRAGONS 5ª Edição)_, futuramente poderá ser desenvolvido para conter outros sistemas.

# Introdução

Para melhor entendimento do sistema, é necessário um pequeno conhecimento do jogo.

## _Role Playing Game_

O _Role Playing Game (RPG)_ é um jogo onde cada jogador assume o papel de um personagem, não existe limites para o número de jogadores, entretanto só poderá haver um mestre.

Normalmente os jogadores e o mestre se encontram presencialmente para jogar, esses encontros são chamados de Mesa, em cada mesa é contada uma história, um conjunto de histórias é chamada de Aventura.

A temática mais comum para os jogos de _RPG_ é a idade média misturada com fantasia, mas existe uma variedade de temas para jogar, como _cyberpunk_(ambiente futurístico pós-apocalíptico) ou até mesmo histórico (segunda guerra mundial, imperialismo, revolução industrial, etc).

### Mestre

O mestre é responsável por narrar o jogo, é ele quem vai colocar inimigos no caminho dos jogadores, montar armadilhas, descrever o ambiente, controlar os _NPCs (Non Playable Charater)_, etc.

### Jogadores

Os jogadores são responsáveis por interpretar os personagens que criaram, também são eles que decidem que rumo a aventura tomará.

### Ficha de Personagem

A ficha de personagem é onde contém todos os status, equipamentos, magias e características do personagem. Normalmente essa ficha é feita de papel e preenchida a lápis, e cada vez que o jogador for mudar algo de seu personagem, ele terá que apagar o conteúdo da ficha e reescrever com o status atualizado, após algumas jogatinas, as fichas se encontram muito danificadas por conta das inúmeras vezes que a borracha foi utilizada.

_____

## Motivação

A motivação para a criação dessa ferramenta é auxiliar os jogadores de _RPG_ a construir, administrar e editar suas fichas mais rapidamente, sem perder tempo nem componentes importantes da jogatina.Como o _RPG_ de mesa usa, de uma forma geral, a imaginação e a memória dos jogadores e do mestre, alguns componentes serão perdidos se o tempo de pesquisa for muito grande. 

Em entrevista com jogadores experientes de _RPG_, chegou-se a conclusão que o tempo médio para a criação de uma ficha para um jogador experiente é de **uma hora** e normalmente os jogadores inexperientes pedem ajuda para montar suas fichas, esse processo pode demorar **uma hora e meia**, se o jogador inexperiente for preencher a ficha sozinho, isso pode levar **um dia**.

## Referencial Teórico

A empresa que desenvolveu o jogo na qual esse projeto foi baseado é de origem americana, a TSR, Inc foi responsável por publicar a primeira versão de _Dungeons and Dragons_ em 1974. Hoje em dia, a [_Wizards of the Coast_](http://company.wizards.com/) publica as mais novas versões. O _D&D Next_ é a mais nova versão do sistema, cerca de 175.000 pessoas participaram da versão de teste, atualmente o numero de jogadores é o mais alto de todos os tempos.

Para esse projeto sera utilizado o [livro de regras](http://dnd.wizards.com/products/tabletop-games/rpg-products/rpg_playershandbook) de uma versão especifica do jogo como principal fonte de conteúdo.

### Sistema Similar

O sistema on-line mais conhecido para montar uma ficha de personagem é o _Roll 20_, nele o usuário é capaz de criar uma mesa e convidar jogadores para ela, o mestre é capaz de definir o modelo de ficha que vai ser utilizada dentre uma grande variedade, pode montar as fichas dos _NPCs_(os _Non Playable Character_, ou personagens não jogáveis) e dos monstros, montar mapas e colocar musica. O jogador pode criar sua ficha, rolar dados e se mover pelo senário criado pelo mestre.

O sistema _Roll 20_ é um sistema completo de criação e administração de fichas, tendo mais ferramentas que o _Goblin's Aid_, porém ele é mais aproveitado em partidas onde os jogadores não se encontram presencialmente, o que não é o foco desse projeto. Esse projeto tem o intuito de ajudar os jogadores que se encontram presencialmente, auxiliando os jogadores de uma forma rápida e simples.

<p align="center">
<img src="https://user-images.githubusercontent.com/28794961/41848622-64d271be-7854-11e8-84ad-f4f951a8842c.jpeg" width="600" height="200"/>
  </p>

## Objetivos

Assim apresentam-se os objetivos:

### Geral

O objetivo geral é entregar ao público uma ferramenta em português que ajude os usuários a completar e administrar suas fichas de _RPG_ com rapidez e clareza. O sistema também permitirá a pesquisa de elementos do jogo e da ficha de forma mais clara e que o usuário possa acessar do _Smartphone_ as mesmas informações do sistema web.

O desafio maior desse projeto é resumir de uma forma transparente ao usuário a quantidade de informações e possibilidades dentro da criação de uma ficha de personagem.

### Específicos

Os objetivos específicos desse projeto são:

* Desenvolver diagrama de caso de uso

* Desenvolver diagrama ER
* Implementar banco de dados
* Aprofundar o estudo do Framework _Laravel_
* **Desenvolver área administrativa**
* Desenvolver área do usuários
* Aprofundar o estudo da linguagem de programação Android
* Estudar a API de conversação
* Desenvolver aplicativo em Android
* Realizar testes e correções
* Hospedar sistema

## Requisitos

Assim apresenta-se os requisitos:

### Funcionais

Abaixo é apresentado os requisitos funcionais do sistema.

* [RF 01] O administrador poderá gerenciar os usuários

* [RF 02] O administrador poderá apenas ver as fichas de RPG dos usuários
* **[RF 03] O administrador poderá gerenciar as informações cadastradas no banco de dados**
* [RF 04] O usuário poderá criar fichas de RPG seguindo certas limitações (Regras do Jogo)
* [RF 05] O usuário poderá editar suas fichas de RPG
* [RF 06] O usuário poderá administrar suas fichas de RPG
* [RF 07] O usuário poderá fazer consultas de magias e elementos da ficha independente de suas limitações
* [RF 08] O usuário será logado por uma tela de autenticação
* [RF 09] O administrador será logado por uma tela de autenticação diferente da tela do usuário
* [RF 10] O usuário do aplicativo terá uma área de pesquisa por voz ou por texto
* [RF 11] O usuário web terá uma barra de pesquisa para a procura de informações
* **[RF 12] O administrador poderá adicionar novas informações ao banco de dados**


### Não-Funcionais

Abaixo é apresentado os requisitos não-funcionais do sistema.

* [RNF 01] Front-end desenvolvido em Bootstrap

* [RNF 02] Back-end desenvolvido em Laravel
* [RNF 03] Aplicativo desenvolvido em Android
* [RNF 04] Aplicativo terá uma API de conversação
* [RNF 05] O sistema precisará de internet para comunicação com banco de dados
* [RNF 06] Terá o suporte para vinte conexões simultâneas

## Tecnologias Utilizadas
As tecnologias que utilizarei no sistema serão:
* [MySQL](https://www.mysql.com/) - Banco de dados da aplicação

* [Laravel](https://laravel.com/) - Back-end da aplicação web

* [Android Studios](https://developer.android.com/studio/?hl=pt-br) - Desenvolvimento do aplicativo

* [IBM Watson](https://www.ibm.com/watson/br-pt/) - API de conversação

### Linguagens de programação
Segue as linguagens de programação utilizadas para a realização desse projeto.

<img src="https://user-images.githubusercontent.com/28794961/39816853-df4ed7fe-5372-11e8-9f1d-82d01c0d151e.png"   width="120" height="75"/> 

Estou utilizando [Java](https://www.java.com/pt_BR/) para implementar o aplicativo

<img src="https://http2.mlstatic.com/codigo-fonte-prontos-html-css-javascript-e-php-D_NQ_NP_763504-MLB27054835851_032018-F.jpg"   width="150" height="90"/> 

Estou utilizando [HTML](https://developer.mozilla.org/pt-BR/docs/Web/HTML/HTML5), [CSS](https://developer.mozilla.org/pt-BR/docs/Web/CSS/CSS3) e [Javascript](https://www.javascript.com/) como a principal forma de desenvolver a aplicação web.

<img src="https://user-images.githubusercontent.com/28794961/39816914-0d970488-5373-11e8-8a5d-fa9d0a3a22c1.png"   width="90" height="75"/> 

Para manipular o banco de dados, estou utilizando o [MySQL](https://www.mysql.com/)

## Diagrama ER

Assim apresenta-se o diagrama ER do projeto.

<p align="center">
<img src="https://user-images.githubusercontent.com/28794961/40239970-e1b8c6f4-5a8d-11e8-8604-56a52f7fe1aa.png" width="1000" height="900"/>
</p>

### Descrição das principais tabelas

As principais tabelas são as seguintes:

1) **Ficha**

A ficha é onde vão se encontrar as informações do personagem, nela temos as informações básicas do personagem, como tendencia, nível, pontos de vida, quantidade de dinheiro, etc.

2) **User**

O user (usuário) é contem as informações necessárias para fazer o login e se ligar com suas fichas.

3) **Definições**

Aqui encontra-se as respostas das perguntas que não podem ser respondidas pelas "definições" das outras tabelas.

4) **Equipamentos**

Onde todas as armas, armaduras e itens vão ser registrados para cada personagem

5) **Numero de magias**

Onde ficam armazenadas o numero de magias de cada classe conforme seu nível.

## Diagrama de Caso de Uso

Assim apresenta-se o diagrama de Caso de Uso do projeto.

<p align="center">
<img src="https://user-images.githubusercontent.com/28794961/40239943-cdaa8e4a-5a8d-11e8-8fc5-8ac8581c4aee.png" width="500" height="650"/>
  </p>

### Descrição dos atores

Os atores se dividem em duas categorias:

* **Administrador**

Responsável por cuidar das informações do sistema e monitorar as atividades

* **Usuário**

O usuário poderá criar sua ficha, administra-la e fazer perguntas ao sistema.

## Telas do Admin

Assim apresenta-se a tela inicial do Administrador

<p align="center">
<img src="https://user-images.githubusercontent.com/28794961/41472384-ab72f4a6-708c-11e8-8b79-e51a127d02b9.png" width="800" height="400"/>
</p>

<p align="center">
Tela Inicial do Admin</p>

## Protótipo de Telas do Sistemas

Assim apresenta-se os protótipos de telas do sistema.

<p align="center">
<img src="https://user-images.githubusercontent.com/28794961/41469192-bed690a2-7082-11e8-9450-2dc2c357c8ba.png" width="600" height="400"/>
</p>

<p align="center">
Tela Inicial do usuário</p>

<p align="center">
<img src="https://user-images.githubusercontent.com/28794961/41383917-7b5e3fd0-6f49-11e8-8c5e-265310763722.png" width="600" height="400"/>
</p>

<p align="center">
Tela principal da ficha de personagem</p>


## Cronograma

Assim apresenta-se o cronograma.

<table>
<tr>
<td> ✔️ </td>
<td></td>
<td> MAR </td>
<td> ABR </td>
<td> MAI </td>
<td> JUN </td>
<td> JUL </td>
<td> AGO </td>
<td> SET </td>
<td> OUT </td>
<td> NOV </td>
<td> DEZ </td>
</tr>
<tr>
<td> :thumbsup: </td>
<td> Levantar Requisitos </td>
<td> X </td> <td> </td> <td> </td> <td> </td> <td> </td><td> </td><td> </td><td> </td><td> </td><td> </td>
</tr> 
<tr>
<td> :thumbsup: </td> 
<td> Desenvolver Diagrama ER </td>
<td> X </td> <td> X </td> <td> </td> <td> </td> <td> </td><td> </td><td> </td><td> </td><td> </td><td> </td>
</tr>
<tr>
<td> :thumbsup: </td> 
<td> Desenvolver Diagrama de Caso de Uso </td>
<td> X </td> <td> X </td> <td> </td> <td> </td> <td> </td><td> </td><td> </td><td> </td><td> </td><td> </td>
</tr>
<tr> 
<td>:thumbsup:</td>
<td> Implementar do Banco de Dados </td>
<td> </td><td> X </td><td> X </td><td> X </td><td> </td><td> </td><td> </td><td> X </td><td> X </td><td> </td>
</tr>
<tr>
<td>:thumbsup:</td>
<td> Desenvolver os CRUDs </td>
<td> </td><td> X </td><td> X </td><td> X </td><td> X </td><td> </td><td> </td><td> </td><td> </td><td> </td>
</tr>
<tr>
<td>:computer:</td>
<td> Estudar o Framework Laravel </td>
<td> </td><td> X </td><td> X </td><td> X </td><td> X </td><td> X </td><td> X </td><td> X </td><td> </td><td> </td>
</tr>
<tr>
<td>:computer:</td>
<td> Estudar a linguagem Java para Android </td>
<td> </td> <td> </td> <td> X </td><td> X </td><td> X </td><td> </td><td> X</td><td> X </td><td> X </td><td> </td>
</tr>
<tr>
<td>:warning:</td>
<td> Fazer comunicação App/Web </td>
<td> </td> <td> </td> <td> X </td><td> X </td><td> X </td><td> </td><td> </td><td> </td><td> </td><td> </td>
</tr> 
<td> :thumbsup: </td> 
<td> Desenvolver Protótipos de Telas de Sistemas</td>
<td> </td> <td> </td> <td> </td> <td> X </td> <td> </td><td> </td><td> </td><td> </td><td> </td><td> </td>
</tr>
<tr>
<td>:thumbsup:</td>
<td> Hospedar Sistema </td>
<td> </td><td> </td><td> </td><td> X </td><td> X </td><td> </td><td> </td><td> </td><td> </td><td> </td>
</tr>
<tr>
<td></td>
<td> Realizar Testes e Correções </td>
<td> </td><td> </td><td> </td><td> </td><td> </td><td> X </td><td> X </td><td> X </td><td> X </td><td> X </td>
</tr>
<tr>
<td></td>
<td> Desenvolver a Área Do Usuário </td>
<td> </td><td> </td><td> </td><td> </td><td> </td><td> X </td><td> X </td><td> X </td><td> X </td><td> </td>
</tr>
<tr>
<td></td>
<td> Implementar Aplicativo </td>
<td> </td> <td> </td> <td> </td><td> </td><td> </td><td> </td><td> </td><td> X </td><td> X </td><td> </td>
</tr>


</table>

**Legenda**

:thumbsup: - Etapa concluída

:warning: - Etapa em atraso

X - Tempo estimado para realizar a atividade

:computer: - Em desenvolvimento

## Referências

Segue os documentos e o site de referencia.

Roll 20. Disponível em: <https://roll20.net/>. Acesso em: 20 mar. 2018.

FAN CONTENT POLICY. Disponível em: <http://company.wizards.com/pt-br/node/1321>. Acesso em: 01 abr. 2018.

TEAM, Wizards RPG. Player's Handbook. USA: TSR, Inc, 2014.