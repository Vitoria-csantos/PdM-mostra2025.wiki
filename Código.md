<h2>Sobre o código</h2>
<p>O código foi feito com 4 abas que se conectam entre si.</p>
<h3>Aba Main</h3>
<p>Na aba Main, temos as configurações iniciais do projeto. É onde a página inicial da aplicação está. Nessa página, apresenta-se um código base para a criação das páginas com o Scaffold (indicando) que os widgets usados serão para o sistema android. Ao clicar nos posters inseridos, o usuário irá a uma página, com as informações sobre o jogo. A classe MyApp, que dá o pontapé para a configuração do aplicativo, tem o estado Stateless Widget, indicando que o widget dela é estático. Já a classe MyHomePage, onde estão inseridos os widgets gerais da aplicação, são Stateful Widgets, indicando maior flexibilidade na sua programação.</p>
<img width="400" alt="pagina Main" src="https://github.com/user-attachments/assets/71a2ece7-f5e3-4fcd-81c4-6a38e8bb2a61"/><br>
<br>
<h3>Classe MyHomePage </h3> 
<br>
<img width="400"  src="https://github.com/user-attachments/assets/eb0e72e5-2d49-47ca-869f-6c4e45a103c4"/>



<h3>Aba secondpage</h3>
<p>Na aba secondpage, tem-se as informações do jogo "Alfred is a Bad Guy" e tem um texto informativo informando ao usuário sua presença na segunda página da aplicação.</p>
<img width="400"  src="https://github.com/user-attachments/assets/1d793ece-848c-438d-a865-b3eb00d4fa80"/>

<h3>Classe Jogos</h3>
<p>A classe Jogos foi criada para que a lista contendo as informações do jogo funcionasse,no começo, o arquivo importa o arquivo por meio do codigo  import package:appjogos/pages/pagalfred.dart </p>
<img width="400"  src="https://github.com/user-attachments/assets/e1b7171c-ea87-42f8-ad11-88ddc9689d94"/>



<h3>Aba NavBar</h3>
<p>A aba NavBar abriga o menu drawer, contendo informações sobre o login do usuário. Na construção do widget, é demandado que ele retorne uma drawer. Abaixo, está toda a configuração do menu drawer, desde suas cores até o estilo da fonte. Logo abaixo, está programado o ícone da home, onde, caso clicado, retornará para a página inicial.</p>
<img width="400"  src="https://github.com/user-attachments/assets/ad70535c-dcd8-4679-a9e8-fac6d332e3e5"/>

<h3>Classe Game Item<h3>
<p> a Classe Game Item é criada para armazenar atributos tipo Final String com Nome do Jogo, Sinopse, Produção e entre outros. 
Ele tambem utiliza Um Map para organizar e localizar as Strings da classe de forma externa com Links.<br>

<img width="405" height="235" alt="image" src="https://github.com/user-attachments/assets/a4ddbf67-788a-4d02-a466-b42582104506" />

<h4>Constructor GameItem<h4>
<p> O constructor acompanha todos os atributos tipo string e destaca por meio do termo _Required_ que todos estes itens para serem construidos devem possuir tais atributos preenchidos.<br>

<img width="366" height="255" alt="image" src="https://github.com/user-attachments/assets/f1f6a44e-ab82-4eae-b535-a1ec6f6e3bb6" />

<h4>Método Factory<h4>
<p> O metodo Factory é um tipo de Constructor que permite maior controle com instâncias de classes.<br>
<img width="591" height="258" alt="image" src="https://github.com/user-attachments/assets/1a829ad0-bf09-41d7-a854-f14e8c8a9e04" />

<h4>Método Future <Void> </h4>
<p> É utilizado para carregar as informações que irão ser apresentadas. rootBundle.loadString carrega arquivos em json da pasta Assets para a aplicação. Await é o comando que indica que o carregamento de informações deve ocorrer junto ao carregamento da aplicação.  Json.decode(response) converte o arquivo Json para um Map em Dart. SetState atualiza a interface da Aplicação. <br>
<img width="781" height="214" alt="image" src="https://github.com/user-attachments/assets/bba8bb25-3a39-4325-8316-f84b27a106f1" />


