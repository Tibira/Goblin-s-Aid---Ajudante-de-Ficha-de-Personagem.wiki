# Goblin's Aid.

### Tibiriçá Oliveira dos Santos
#### Orientador: Prof. Esp. Dartagnan Farias.

### Resumo

Goblin's Aid é um ajudante pessoal de montagem e administração de ficha de personagem de RPG(Role Playing Game).

Inicialmente o projeto será criado para suprir os requisitos da ficha do sistema **D&D 5e** (DUNGEONS & DRAGONS 5ª Edição), futuramente poderá ser desenvolvido para conter outros sistemas.

## Role Playing Game

O Role Playing Game (RPG) é um jogo onde cada jogador assume o papel de um personagem, não existe limites para o número de jogadores, entretanto só poderá haver um mestre.

Normalmente os jogadores e o mestre se encontram presencialmente para jogar, esses encontros são chamados de Mesa, em cada mesa é contada uma história, um conjunto de histórias é chamada de Aventura.

### Mestre

O mestre é responsável por narrar o jogo, é ele quem vai colocar inimigos no caminho dos jogadores, montar armadilhas, descrever o ambiente, controlar os NPCs (Non Playable Charater), etc.

### Jogadores

Os jogadores são responsáveis por interpretar os personagens que criaram, também são eles que decidem que rumo a aventura tomará.

### Ficha de Personagem

A ficha de personagem é onde contem todos os status, equipamentos, magias e características do personagem. Normalmente essa ficha é feita de papel e preenchida a lápis, e cada vez que o jogador for mudar algo de seu personagem, ele terá que apagar o conteúdo da ficha e reescrever com o status atualizado, após algumas jogatinas, as fichas se encontram muito danificadas por conta das inúmeras vezes que a borracha foi utilizada.

## Motivação

A motivação para a criação dessa ferramenta auxiliar os jogadores de RPG a construir, administrar e editar suas fichas mais rapidamente, sem perder tempo nem componentes importantes da jogatina.

O projeto também tem o intuito de ajudar os jogadores a consultar suas duvidas com relação aos seus status e o funcionamento de magias com mais rapidez e clareza.

## Objetivos

### Geral

O Objetivo do projeto é entregar ao publico uma ferramenta em português que ajude os usuários a completar e administrar suas fichas de RPG com rapidez e clareza. O sistema também permitirá a pesquisa de elementos do jogo e da ficha de forma mais clara.

### Específicos

Os objetivos específicos desse projeto são:

* Desenvolver diagrama de caso de uso.
* Desenvolver diagrama ER.
* Implementar banco de dados.
* Desenvolver área administrativa.
* Desenvolver área do usuários.
* Desenvolver aplicativo.
* Realizar testes e correções.
* Hospedar sistema.

## Requisitos

### Funcionais

Abaixo é apresentado os requisitos funcionais do sistema.

* [RF 01] O administrador poderá gerenciar os usuários.
* [RF 02] O administrador poderá gerenciar as fichas de RPG dos usuários.
* [RF 03] O administrador poderá gerenciar as informações cadastradas no banco de dados.
* [RF 04] O usuário poderá criar fichas de RPG seguindo certas limitações (Regras do Jogo).
* [RF 05] O usuário poderá editar suas fichas de RPG.
* [RF 06] O usuário poderá administrar suas fichas de RPG.
* [RF 07] O usuário poderá fazer consultas de magias e elementos da ficha independente de suas limitações.
* [RF 08] O usuário será logado por uma tela de autenticação.
* [RF 09] O administrador será logado por uma tela de login diferente da tela do usuário.


### Não-Funcionais

Abaixo é apresentado os requisitos não-funcionais do sistema.

* [RNF 01] Front-end desenvolvido em Bootstrap 3.
* [RNF 02] Back-end desenvolvido em Laravel.
* [RNF 03] Aplicativo desenvolvido em Android.
* [RNF 04] Aplicativo terá uma API de conversação.
* [RNF 05] Será necessário o uso de internet.


### Cronograma

<table>
<tr>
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
<td> Levantar de Pré-Requisitos </td>
<td> X </td> <td> </td> <td> </td> <td> </td> <td> </td><td> </td><td> </td><td> </td><td> </td><td> </td>
</tr> 
<tr> 
<td> Desenvolver Diagrama ER </td>
<td> X </td> <td> X </td> <td> </td> <td> </td> <td> </td><td> </td><td> </td><td> </td><td> </td><td> </td>
</tr>
<tr> 
<td> Desenvolver Diagrama de Caso de Uso </td>
<td> X </td> <td> X </td> <td> </td> <td> </td> <td> </td><td> </td><td> </td><td> </td><td> </td><td> </td>
</tr>
<tr> 
<td> Implementar do Banco de Dados </td>
<td> </td><td> X </td><td> X </td><td> X </td><td> X </td><td> </td><td> </td><td> </td><td> </td><td> </td>
</tr>
<tr> 
<td> Complementar o Banco de Dados </td>
<td> </td><td> </td><td> </td><td> </td><td> </td><td> </td><td> </td><td> </td><td> X </td><td> X </td>
</tr>
<tr>
<td> Desenvolvimento dos CRUDs </td>
<td> </td><td> </td><td> X </td><td> X </td><td> X </td><td> X </td><td> </td><td> </td><td> </td><td> </td>
</tr>
<tr>
<td> Desenvolvimento da Área Administrativa </td>
<td> </td><td> </td><td> </td><td> X </td><td> X </td><td> X </td><td> X </td><td> </td><td> </td><td> </td>
</tr>
<tr>
<td> Desenvolvimento da Área Do Usuário </td>
<td> </td><td> </td><td> </td><td> </td><td> </td><td> X </td><td> X </td><td> X </td><td> X </td><td> X </td>
</tr>
<tr>
<td> Desenvolvimento do Aplicativo </td>
<td> </td> <td> </td> <td> </td> <td> </td> <td> </td><td> X </td><td> X</td><td> X </td><td> X </td><td> X </td>
</tr>
<tr>
<td> Realizar Testes e Correções </td>
<td> </td><td> </td><td> </td><td> </td><td> X </td><td> X </td><td> X </td><td> X </td><td> X </td><td> X </td>
</tr>
<tr>
<td> Hospedagem do Sistema </td>
<td> </td><td> </td><td> </td><td> </td><td> </td><td> </td><td> </td><td> X </td><td> X </td><td> X </td>
</tr>

</table>

**Legenda**

:thumbsup: - Etapa concluída

:warning: - Etapa em atraso