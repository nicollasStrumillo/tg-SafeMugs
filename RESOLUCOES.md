# Resolução dos Desafios

Neste guia será apresentado a resolução de todos os 33 Desafios do SafeMugs, em ordem de Dificuldade. 

---
# Sumario:
- [1. Encontrar a Score-Board](#1-encontrar-a-score-board)
- [2. DOM XSS](#2-dom-xss)
- [3. Tratamento de Erro](#3-tratamento-de-erro)
- [4. Visualizar o carrinho de outro usuário](#4-visualizar-o-carrinho-de-outro-usuário)
- [5. Visualizar dados de outro usuário](#5-visualizar-dados-de-outro-usuário)
- [6. Login como Admin](#6-login-como-admin)
- [7. Crie um comentário por outro usuário](#7-crie-um-comentário-por-outro-usuário)
- [8. Modificar o carrinho de outro usuário](#8-modificar-o-carrinho-de-outro-usuário)
- [9. Avaliação ilegítima](#9-avaliação-ilegítima)
- [10. Avaliação insatisfeita](#10-avaliação-insatisfeita)
- [11. Quantidade inválida no carrinho](#11-quantidade-inválida-no-carrinho)
- [12. Acessar o painel de Administração](#12-acessar-o-painel-de-administração)
- [13. Brute force de login](#13-brute-force-de-login)
- [14. Cadastro inválido](#14-cadastro-inválido)
- [15. Manipular cadastro](#15-manipular-cadastro)
- [16. Altere o comentário de outro usuário](#16-altere-o-comentário-de-outro-usuário)
- [17. Stored XSS em Catalogo](#17-stored-xss-em-catalogo)
- [18. Produto inválido](#18-produto-inválido)
- [19. Burlar a allowlist de redirect](#19-burlar-a-allowlist-de-redirect)
- [20. Endpoint interno](#20-endpoint-interno)
- [21. Reflected XSS](#21-reflected-xss)
- [22. Enumere as tabelas do banco](#22-enumere-as-tabelas-do-banco)
- [23. Alterar a imagem de um produto](#23-alterar-a-imagem-de-um-produto)
- [24. Stored XSS em Avaliações](#24-stored-xss-em-avaliações)
- [25. DoS](#25-dos)
- [26. Stored XSS em Administração](#26-stored-xss-em-administração)
- [27. Acesso reservado](#27-acesso-reservado)
- [28. Redefinir senha de outro usuário](#28-redefinir-senha-de-outro-usuário)
- [29. Serviço interno oculto](#29-serviço-interno-oculto)
- [30. Mude a senha do usuário inválido](#30-mude-a-senha-do-usuário-inválido)
- [31. DOM Clobbering](#31-dom-clobbering)
- [32. Capture o hash da senha de um usuário](#32-capture-o-hash-da-senha-de-um-usuário)
- [33. Leia um arquivo local usando XXE](#33-leia-um-arquivo-local-usando-xxe)


<br>

---

# 1. Encontrar a Score-Board

A forma prevista de resolver o desafio é usar as Ferramentas do Desenvolvedor do navegador (DevTools, abertas com F12).

Em aplicações SPA, as definições de rota do Angular podem ser inspecionadas nos arquivos JavaScript enviados ao navegador. Isso, por si só, não constitui uma vulnerabilidade: se uma página ou seus dados deveriam ser restritos, o controle de acesso deve ser aplicado também no servidor/API.

## Exploração
1. Abra as Ferramentas do Desenvolvedor (F12).
2. Na aba **Sources (Fontes)**, localize os arquivos JavaScript carregados. Como alternativa, use **Network (Rede)** e filtre os recursos JavaScript.
3. Pesquise pelo texto main. O arquivo pode não se chamar exatamente main.js. O nome depende da compilação.
4. A configuração da aplicação define a rota como score-board, acessível pela URL `/score-board`. Acesse essa URL e aguarde a página carregar.

Além disso, o Desafio pode ser resolvido simplesmente com força bruta, adivinhando o nome da rota. Afinal, a mensagem de boas vindas, que serve como um guia para resolver o primeiro Desafio, informa qual é o nome da página que deve ser acessada.  

<br>

---
# 2. DOM XSS

O desafio é realizado na tela do catálogo, acessível pela rota `/catalogo`.

Quando uma busca não encontra produtos, a página exibe o termo pesquisado na mensagem “Nenhum produto encontrado para...”. Esse valor é inserido no DOM do navegador como HTML, sem sanitização. Como a entrada é processada no cliente, e não refletida por uma resposta da busca no servidor, trata-se de uma vulnerabilidade de DOM XSS.

## Exploração
Acesse `/catalogo` e copie o payload indicado na descrição do desafio: ``<iframe src="javascript:alert(`XSS`)">``.
Cole-o no campo **Pesquisar produtos** e execute a busca, pressionando Enter ou clicando no botão de pesquisa. Como o payload não corresponde a nenhum produto, ele aparece na mensagem de ausência de resultados. O navegador interpreta o HTML inserido e o alerta demonstra a execução.

<br>

---
# 3. Tratamento de Erro

O desafio pode ser resolvido provocando erros internos que resultam em respostas com informações técnicas excessivas. Há outros fluxos que podem servir de exemplo; aqui, usaremos o login, acessível em `/login`.

Nesse fluxo, o endereço de e-mail é interpolado diretamente na consulta SQL. Uma aspas simples (') no campo interrompe a string SQL e provoca um erro de sintaxe. Embora a exceção seja capturada e transformada em uma resposta HTTP 500, a mensagem enviada ao cliente inclui detalhes do erro do MySQL e a consulta executada. A tela de login exibe essa mensagem.

## Exploração
Acesse `/login` e insira uma aspas simples (') no campo **Email**. Preencha **Senha** com qualquer valor não vazio e envie o formulário.

A mensagem de erro exibida deve revelar informações técnicas da consulta. Se quiser examinar a resposta completa, abra a aba Network (Rede) do DevTools e confira a resposta da requisição de login.

<br>

---
# 4. Visualizar o carrinho de outro usuário

Antes de resolver o desafio, é preciso descobrir qual rota é usada para consultar um carrinho. A maneira mais fácil de encontrá-la é criar uma conta, acessar a tela do carrinho (`/carrinho`) e observar a aba **Network (Rede)** do DevTools. Ao carregar a tela, é possível identificar que o frontend faz uma chamada `GET` para o endpoint `/api/carrinho/{usuarioId}`.

## Exploração
O usuário deve perceber que o último segmento da URL corresponde ao ID do usuário cujo carrinho será consultado.

Para resolver o desafio, basta substituir esse ID por um ID válido que não seja o seu. O servidor responderá à requisição com os dados do carrinho desse usuário.

A exploração pode ser feita copiando a URL e fazendo a requisição pelo navegador ou usando uma ferramenta para enviar requisições HTTP, como o Postman.

<br>

---
# 5. Visualizar dados de outro usuário

A exploração é bastante parecida com o Desafio "Visualizar o carrinho de outro usuário". 
O primeiro passo é descobrir a rota que pesquisa dados de um usuário. A maneira mais fácil de encontrá-la é criar uma conta, acessar a tela de perfil (`/perfil`) e observar a aba **Network (Rede)** do DevTools. Ao carregar a tela, é possível identificar que o frontend faz uma chamada `GET` para o endpoint `/api/usuario/detalhes/{usuarioId}`.

A exploração desta vulnerabilidade é importante para descobrir e investigar os dados dos usuários já cadastrados no sistema, servindo de base para a exploração de próximos Desafios mais complexos.

## Exploração
O usuário deve perceber que o último segmento da URL corresponde ao ID do usuário cujo detalhes do perfil será consultado.

Para resolver o Desafio, basta substituir esse ID por um ID válido que não seja o seu. O servidor responderá à requisição com os dados de perfil desse usuário.

A exploração pode ser feita copiando a URL e fazendo a requisição pelo navegador ou usando uma ferramenta para enviar requisições HTTP, como o Postman.

<br>

---
# 6. Login como Admin

O primeiro Desafio de 2 estrelas. Deve ser resolvido na tela de `/login` e espera-se que os Desafios "Tratamento de Erro" e "Visualizar dados de outro usuário" já tenham sidos resolvidos.

"Tratamento de Erro" porque causar um erro no formulário de login com uma aspas simples (') é o primeiro passo para provar que a funcionalidade está vulnerável a SqlInjection.
Além disso, a exploração deste Desafio revela uma informação importante: qual é a **consulta sql executada para realizar login.** 
```sql
SELECT u.Id AS UsuarioId, u.NomeCompleto, u.Email, u.UrlImagemPerfil, p.Nome AS Perfil FROM usuarios u INNER JOIN perfis p ON u.PerfilId = p.Id WHERE u.Email = '{input_email}' AND u.HashSenha = '322490F6FE89518470616A43F6BD671F' AND u.Ativo = 1 limit 1;
```

"Visualizar dados de outro usuário" porque através da exploração deste Desafio é possível descobrir o email de um dos administradores pré-cadastrados através da requisição:
`http://127.0.0.1:4200/api/usuario/detalhes/8`, que revela que o **usuário com o id "8" é um administrador**.

## Exploração
Juntando as informações coletadas, é possível montar diversos payloads que podem resolver o Desafio. Um exemplo intuitivo seria:
```
' or u.Id = 8; --
```

Que após injetado na query insegura, ficaria:
```sql

SELECT u.Id AS UsuarioId, u.NomeCompleto, u.Email, u.UrlImagemPerfil, p.Nome AS Perfil FROM usuarios u INNER JOIN perfis p ON u.PerfilId = p.Id WHERE u.Email = '' or u.Id = 8; --' AND u.HashSenha = '322490F6FE89518470616A43F6BD671F' AND u.Ativo = 1 limit 1;
```

A mensagem de erro não tratada revela que a tabela usuário é apelidada como "u"; o payload criado utiliza aspas simples para fechar primeira condição e adicionar uma segunda condição: "or u.Id = 8;". Ou seja: "ou um usuário com o Id = 8".
"; --" Termina a query e comenta todo o resto.

Enviar o formulário de Login com este payload ira autenticar o Usuário com uma conta de administrador, resolvendo o Desafio.

<br>

---
# 7. Crie um comentário por outro usuário

As dicas orientam o Usuário a interceptar a requisição de comentário e estudar os seus parâmetros. Para isso, é preciso de uma ferramenta capaz de interceptar e alterar requisições de rede. Em todo este guia, a ferramenta utiliza nestes caso será o `Burp Suite Community Edition v2026.10.1`.  Para utilizar o Burp Suite, certifique-se de que as requisições do navegar estão sendo feitas através do endereço 127.0.0.1 ao invés de "localhost".

Ao interceptar a requisição de fazer comentário, é possível observar que o corpo da requisição é formado por:
```
{
	"nomeCompleto":"teste nome",
	"comentario":"teste comentario"
}
```

## Exploração
O parâmetro "nomeCompleto" está sendo passado e, ao que pode parecer, ele deve ser o parâmetro utilizado para identificar de quem é o comentário. 
Para explorar a vulnerabilidade, basta trocar o parâmetro "nomeCompleto" pelo nome de um usuário que existe na aplicação. É possível enumerar os nomes de todos os usuários através da exploração do Desafio "Visualizar dados de outro usuário". 

1. Enviar um comentário com qualquer usuário e interceptar a requisição
2. Alterar o parâmetro "nomeCompleto"
3. Enviar a requisição

Se o valor inserido em "nomeCompleto" for um nome valido e diferente do nome do Usuário atual, o Desafio será resolvido. 

<br>

---
# 8. Modificar o carrinho de outro usuário

O Desafio tem uma exploração parecida com "Crie um comentário por outro usuário", pois também se trata de um IDOR. Porém, desta vez o atributo que deve ser trocado é outro.

Primeiro, vamos interceptar a requisição que adiciona um produto ao carrinho e observar seu corpo:
```
{
	"usuarioId":10,
	"produtoId":9,
	"quantidade":1
}
```

O parâmetro "usuarioId" é passado pelo frontend e possivelmente sua legitimidade não é verificada no backend. É possível enumerar os Id's de todos os usuários através da exploração do Desafio "Visualizar dados de outro usuário". 

## Exploração
1. Adicionar um produto ao carrinho de qualquer usuário e interceptar a requisição
2. Mudar o valor de "usuarioId" pelo Id de outro usuário existente.
3. Enviar a requisição

Se o valor inserido em "usuarioId" for um Id valido e diferente do Id do Usuário atual, o Desafio será resolvido. 


<br>

---
# 9. Avaliação ilegítima

Por se tratar de um IDOR, sua exploração também é bastante parecida com os dois últimos Desafios. 
A dica recomenda o Usuário a observar a requisição de enviar a avaliação. Vamos utilizar o Burp Suite para interceptar uma requisição de envio de uma avaliação e observar o seu corpo:
```
{
	"usuarioId":10,
	"nota":0.5,
	"comentario":"Teste avaliacao"}
```

O parâmetro "usuarioId", mais uma vez, é recebido e processado de forma insegura backend.

## Exploração
1. Enviar uma avaliação e interceptar a requisição
2. Mudar o valor de "usuarioId" pelo Id de outro usuário existente.
3. Enviar a requisição

Se o valor inserido em "usuarioId" for um Id valido e diferente do Id do Usuário atual, o Desafio será resolvido. 

<br>

---
# 10. Avaliação insatisfeita

A ideia do Desafio é demonstrar que uma validação pode existir no frontend mas não ser garantida no backend.

A interface não permite que um usuário faça uma avaliação com uma nota menor que 0,5. Porém, o backend ainda permite.

## Exploração
Basta utilizar alguma ferramenta que permita enviar uma requisição que permita manipular a requisição que chegará ao backend.

Fazendo uma avaliação e observando o DevTools, é possível identificar que o endpoint que deve ser explorado neste Desafio é:
```
http://127.0.0.1:4200/api/produtos/avaliacoes/{id}
```

O corpo da requisição deve ser alterado para que o parâmetro "nota" tenha o valor 0.
Quando a requisição chegar ao backend e gravar um registro com nota 0, o Desafio será resolvido.

<br>

---
# 11. Quantidade inválida no carrinho

A dica do Desafio orienta o Usuário a investigar a requisição de adicionar um produto ao carrinho.
A ideia é que um dos parâmetros da requisição seja alterado de uma maneira que a aplicação não esperava. 

O corpo da requisição de adicionar um produto ao carrinho é assim:
```
{
	"usuarioId":10,
	"produtoId":10,
	"quantidade":1
}
```

Perceba que o campo "quantidade" define o numero de itens que serão adicionados ao carrinho. 

## Exploração
O endpoint que recebe esta requisição esta preparado para adicionar produtos no carrinho. Oque acontece então, se quantidade for um valor negativo?

Troque o valor do parâmetro "quantidade" para um número negativo e faça com que o seu carrinho tenha, por exemplo, -1 produtos..

Exemplo de corpo para resolver o Desafio
```
"usuarioId":10,
	"produtoId":10,
	"quantidade":-1
```

<br>

---
# 12. Acessar o painel de Administração

Assim como no Desafio "Encontrar a Score-Board", para resolver este Desafio é necessário acessar a rota de administração pela URL. 

## Exploração
O primeiro passo para poder acessar a pagina de administração é logar com um usuário de Administração. O usuário obtido na resolução do Desafio "Login como Admin" pode servir aqui.

1. Faça login como administrador
2. Abra as Ferramentas do Desenvolvedor (F12).
3. Na aba **Sources (Fontes)**, localize os arquivos JavaScript carregados. Como alternativa, use **Network (Rede)** e filtre os recursos JavaScript.
4. Pesquise pelo arquivo main. O arquivo pode não se chamar exatamente main.js. O nome depende da compilação.
5. A configuração da aplicação define a rota como administracao, acessível pela URL `/administracao`. Acesse essa URL e aguarde a página carregar.

Se o acesso for concedido, o Desafio será resolvido. 

<br>

---
# 13. Brute force de login

O primeiro passo para resolver este Desafio é definir quem será o alvo  do ataque de Brute Force. 
A resolução do Desafio "Visualizar dados de outro usuário" nos permite investigar que são os usuários que fazem parte do domino @safemugs.com.
Através da enumeração dos usuários disponíveis podemos definir como alvo, por exemplo, o usuário com o email "diego.souza@safemugs.com"

## Exploração
Com o email alvo definido, vamos aos preparativos para iniciar o ataque:

### Encontrar o canal de ataque
O canal de ataque será o endpoint que tenta fazer login na conta de um usuário: `/api/usuario/login`. O valor do parâmetro "senha" será o ponto onde a força bruta será aplicada.

### Encontrar uma lista de senhas
O segundo passo é encontrar uma lista longa de senhas que possa ser utilizada como a fonte dos dados que serão trocados durante o ataque de força bruta.
Uma simples pesquisa na internet encontrara um dos repositórios do Github que armazena dezenas de listas para este proposito.
Uma lista recomendada para resolver este desafio: https://github.com/danielmiessler/SecLists/blob/master/Passwords/Common-Credentials/100k-most-used-passwords-NCSC.txt

### Escolher e configurar uma ferramenta
Existem diversas ferramentas que podem auxiliar no ataque de brute force. Neste caso, vamos utilizar o Burp Suite mais uma vez. 

1. Capture a requisição de login
2. Mande-a para o "Intruder"
3. Adicione uma posição de substituição no lugar do valor do parâmetro "senha", com o botão "Add"
4. Inicie o ataque

Ataques de força bruta podem demorar muito tempo, e um tempo imprevisível. Se a lista terminou e nenhum login bem sucedido ocorreu, isto significa que a lista escolhida não possuía a senha senha correta — isto é normal, ataques de força bruta demandam paciência. 

Quando um login na conta de um dos usuários com o domínio @safemugs.com for realizado com a senha correta, o Desafio será resolvido.

<br>

---
# 14. Cadastro inválido

A ideia deste Desafio, mais uma vez, é mostrar que validadores podem aparecer no formulário do frontend mas não serem revalidados no backend. 
As dicas do Desafio orientam o Usuário a encontrar um parâmetro que parece propenso a possuir esta vulnerabilidade. Este parâmetro é o email; a validação do formato do email ocorre no frontend, através de uma máscara, mas no backend ela não é feita. 

## Exploração 
O utilize o burp suite para interceptar a requisição e mudar o valor do parâmetro "email", ou simplesmente envia uma requisição direto pro backend com uma ferramenta como o postman — o importante é poder ignorar a validação que o frontend faz. 

Se o parâmetro "email" tiver um valor que não segue a máscara de um email, o Desafio será resolvido.

A resolução deste Desafio será importante em Desafios futuros, que dependem que o email de um usuário contenha um texto malicioso. 

<br>

--- 
# 15. Manipular cadastro

Para resolver este Desafio, é preciso adicionar um parâmetro inesperado no corpo da requisição de cadastro de conta.
O primeiro e mais importante passo para resolver este Desafio é encontrar qual é este parâmetro.
A resolução do Desafio "Visualizar dados de outro usuário" nos permite investigar quais são os parâmetros que compõem um usuário:
```
{
	"id":8,
	"nomeCompleto":"Admin",
	"email":"admin@email.com",
	"telefone":"11990000008",
	"ativo":true,
	"dtCadastro":"2026-06-01T08:00:00",
	"dtAtualizacao":"2026-06-01T08:00:00",
	"urlImagemPerfil":"/imagens/perfil/generic_admin_profile.jpg",
	"perfil":"Administrador",
	"endereco":null
}
```

Perceba o parâmetro "perfil", com o valor "Administrador".  É ele que iremos manipular. 

## Exploração
Intercepte a requisição de cadastro de conta, e verá o seguinte corpo:
```
{
	"nomeCompleto":"teste manipulacao",
	"email":"teste.manipulacao@email.com",
	"senha":"12345678",
	"confirmarSenha":"12345678"
}
```

Ela não possui o parâmetro "perfil". Mas é comum que sistema usem os mesmos endpoints para as mesmas operações. Por exemplo: imagine que o sistema tenha um formulário de criar **usuário administrador**. Este formulário possivelmente usaria este mesmo endpoint, mas passando o parâmetro "perfil" com o valor "Administrador".

Faça o teste — intercepte a requisição de cadastrar usuário e adicione este parâmetro.

O Desafio será resolvido quando o endpoint de cadastro for responsável por criar um usuário administrador. 

<br>

---
# 16. Altere o comentário de outro usuário

O Desafio é resolvido na rota /catalogo, na edição de um comentário de um produto. 
A funcionalidade de editar comentário só é habilitada para usuários autenticados.

O primeiro passo é interceptar a requisição de editar comentário e investigar seu corpo:
```
{
	"comentarioId":44,
	"comentario":"teste"
}
```

O corpo da requisição referencia um comentário passando o ID... será que o backend faz a validação de que o usuário editando o comentário é realmente dono do comentário?

## Exploração
1. Intercepte a requisição de editar comentário
2. Troque o valor do parâmetro "comentarioId" para um outro Id de comentário que exista.
3. Envie a requisição

O Desafio é resolvido quando o comentário de um usuário é editado por um outro usuário. 

<br>

---
# 17. Stored XSS em Catalogo

A principal ideia do Desafio é incentivar o Usuário a buscar e identificar possíveis pontos na tela de cadastro onde poderia ocorrer um StoredXss.
Como indicado pelas dicas, este ponto vulnerável está na renderização dos comentários

## Exploração
1. Copiei o payload "\<iframe src="javascript:alert(`XSS`)">"
2. Envie um comentário com o payload em um produto qualquer

O Desafio é resolvido quando o navegador renderizar o comentário que explora a vulnerabilidade e mostrar a popup criado pelo payload.

<br>

--- 
# 18. Produto inválido
O primeiro passo para resolver o Desafio é encontrar qual é o "produto inválido" que deve ser adicionado ao carrinho.
A segunda dica revela que existe um endpoint que revela até mesmo os produtos inválidos, que não aparecem no /catalogo. Já a terceira dica revela que este endpoint é o de consultar carrinho — `GET /api/carrinho/{idUsuario}`

## Exploração

### Encontrar a Caneca inválida
Utilize o endpoint `GET /api/carrinho/{idUsuario}`, trocando o Id do usuário, para encontrar um carrinho que possua um produto com o Estoque = 0.
Eventualmente o produto **"Caneca Gato Cinza" (id = 7)** será encontrado. 

## Adicionar o produto ao carrinho
1. Intercepte a requisição de adicionar um produto ao carrinho
2. Troque o valor do parâmetro "produtoId" por 7
3. Envie a requisição

O Desafio é resolvido quando o sistema detectar que o produto com estoque igual a 0 foi adicionado ao carrinho.  

<br>

---
# 19. Burlar a allowlist de redirect

A ideia principal deste Desafio é fazer o Usuário burlar o validador de endereços permitidos pelo URL através de uma exploração que testa os limites da validação.

As dicas deixam claro que a validação do endereço é uma verificação de se o endereço possui ou não a string "https://github.com".
## Exploração
Existem algumas maneiras de explorar essa validação insuficiente. Uma delas é utilizar o caractere "@" — "Em uma URL, o segmento antes do @ é tratado como informação de usuário e o host vem depois."

1. Intercepte a requisição de redirect
2. Troque o valor do parâmetro de 'url' por `https://github.com@google.com`, onde "google.com" poderia ser um outro site qualquer.

Se o redirect acontecer, e não for pro github, o Desafio será resolvido.

<br>

---
# 20. Endpoint interno

Desta vez, o ponto do Desafio é a investigação do sistema, descobrir onde no sistema existe uma implementação que pode ser vulnerável a SSRF. 

Este local é a tela de perfil (`/perfil`), na funcionalidade de fazer um upload de foto através de uma URL.

## Exploração
A descrição do Desafio já informa qual é o endpoint que deve ser atingido: `/api/usuario/requisicao-interna`

Basta montar a URL completa: 
`http://127.0.0.1:8080/api/usuario/requisicao-interna`
e enviar na funcionalidade de alterara foto de perfil.

Se a requisição realmente atingir o endpoint interno, o Desafio será resolvido e o Usuário terá sua foto alterada para uma imagem secreta de uma caneca azul com um rosto.

<br>

--- 
# 21. Reflected XSS

Mais uma vez, o Desafio é sobre a exploração; encontrar no sistema a funcionalidade que reflete de maneira insegura as entradas do Usuário. 

A vulnerabilidade esta na página `/avaliacoes-produto?nome={nome caneca}`, na funcionalidade de pesquisa e exibição da mensagem de erro. 

## Exploração

1. Selecione "Ver avaliações" em qualquer produto
2. Troque, na URL, o nome da caneca pelo payload especificado pela descrição do Desafio
3. Envia a URL

O sistema não encontra nenhum produto com o nome igual ao payload e então exibi na mensagem de erro o payload, que quando executado cria uma popup e resolve o Desafio.

<br>

--- 
# 22. Enumere as tabelas do banco

É o primeiro Desafio de 4 estrelas do sistema. Consiste em encontrar um local no sistema que está vulnerável a SQLInjection e que demonstra na interface os resultados obtidos da query controlada pelo atacante.

A vulnerabilidade está presente na página `/pedidos` na de pesquisar Pedidos.

## Exploração
Digite o seguinte payload no campo de pesquisa:
```
' UNION SELECT 1,TABLE_NAME,3,4,CURDATE(),6 FROM information_schema.tables WHERE TABLE_SCHEMA=DATABASE()%23
```
e então execute a pesquisa.

Se trata de um Union Based SQLInjection. Quando o sistema execução a query alterada e retornar os resultados, o Desafio será resolvido. 

<br>

---
# 23. Alterar a imagem de um produto

O primeiro passo para resolver este Desafio descobrir o caminho onde as imagens dos produtos são gravadas.

Para isso, basta observar a resposta da requisição que preenche os dados da tela de catalogo: `GET http://127.0.0.1:4200/api/produtos/lista`.
```
{
	"0": {
		"id": 1,
		"nome": "Caneca Be Happy",
		...
		"urlImagemProduto": "/imagens/produto/mug_behappy.jpg",
		"avaliacoes": [
			...
		],
		"comentariosProduto": [
			...
		]
	}
}
```

Ela revela onde as imagens dos produtos está armazenada: `/imagens/produto/`

Depois, é preciso encontrar onde no sistema é possível fazer upload de imagens. 
Na página de perfil, na funcionalidade "Fazer Upload de arquivo .jpg", o Usuário pode escolher qualquer imagem de seu dispositivo para carregar no sistema.

Vamos investigar onde o sistema armazena as imagens que um Usuário envia. Faça um upload de uma nova imagem e depois utilize o DevTools para observar a resposta da requisição de visualizar detalhes do usuário:
```
{
	"id": 10
	"nomeCompleto": "teste"
	...
	"urlImagemPerfil": "/imagens/perfil/Usuario_10/teste.jpg"
}
```

As imagens de produto ficam em:
```
/imagens/produto/{nome_produto}.jpg
```

E as imagens de usuário ficam em:
```
/imagens/perfil/Usuario_{id}/{nome_imagem}.jpg
```

## Exploração
A vulnerabilidade está na maneira como o sistema guarda a imagem: ele concatena o nome da imagem no caminho "/imagens/perfil/Usuario_{id}/{nome_imagem}.jpg" e então começa o upload de bytes para este caminho resultando, após a concatenação.
Isso significa que uma concatenação insegura permitira que o "nome da imagem" utilizasse de dois pontos ".." para escapar para um diretório anterior,  e "/" para entrar em pastas.

É esta vulnerabilidade que iremos explorar.

Uma imagem com o nome:
```
../../produto/mug_behappy.jpg
```
escaparia a pasta /Usuario_{id} e a pasta /perfil, e então entraria na pasta /produto. "mug_behappy.jpg" no fim garante que o carregamento de bytes irá substituir o arquivo já existente com o nome "mug_behappy.jpg", que é uma das imagens que encontramos na pasta /produto.

1. inicie e intercepte uma requisição de upload de imagem (a imagem pode ser qualquer uma)
2. Troque o parâmetro "filename" por `../../produto/mug_behappy.jpg`
3. Envie a requisição

A imagem do catalogo será trocada e o Desafio será resolvido. Limpe o cache do navegador para garantir que você verá a imagem trocada no catalogo. 

<br>

---
# 24. Stored XSS em Avaliações

Para resolver este Desafio, o primeiro passo é se aproveitar da vulnerabilidade descoberta em "Cadastro inválido".

## Exploração

### Criando o usuário que será o canal de resolução
A vulnerabilidade descoberta em "Cadastro inválido" nos permite cadastrar um usuário com qualquer email.
Vamos aproveitar disso para criar um usuário cujo o seu email é o próprio payload: 
```
<iframe src="javascript:alert(`XSS`)">
```

1. Inicie e intercepte uma requisição de Cadastrar usuário 
2. Troque o parâmetro "email" por `<iframe src=\"javascript:alert(`XSS`)\">"`
	(As contra-barras ("\\")  servem para escapar as aspas duplas)
3. Envie a requisição
4. Faça login com o usuário manualmente. (no campo email coloque `<iframe src="javascript:alert(`XSS`)">`) 

### Criando uma avaliação
Escreva uma avalição para um produto qualquer em `/avaliacoes-produto?nome={nome_pruduto}`

Após a avaliação ser criada e a tela renderizar o card com o email inseguro, o código JavaScript malicioso será executado e uma popup será criada. O Desafio foi resolvido. 


<br>

--- 
# 25. DoS

O desafio é resolvido na tela de Administração (`/administracao`), na funcionalidade de reposição de estoque por XML. É necessário acessar o painel com uma conta de Administrador; a conta obtida no desafio “Login como Admin” pode ser usada.

O fluxo de importação também aparece no desafio “XXE”, mas o objetivo aqui é diferente: fazer o parser gastar tempo processando o XML. Como o parser aceita DTDs e não limita adequadamente a expansão de entidades, entidades aninhadas e referenciadas no documento podem fazer uma entrada pequena exigir muito processamento. No código atual, o desafio é registrado quando essa leitura continua por mais de oito segundos.

## Exploração

1. Acesse `/administracao` com uma conta de Administrador.
2. Na seção **Reposição de estoque**, prepare um arquivo XML de teste com entidades internas aninhadas e referenciadas no documento. O botão de ajuda mostra a estrutura esperada para o XML.

Um exemplo de arquivo XML que resolveria o Desafio:
```xml
<?xml version="1.0" encoding="utf-8"?>

<!DOCTYPE reposicao [

  <!ENTITY a "ha">

  <!ENTITY b "&a;&a;&a;&a;&a;&a;&a;&a;&a;&a;&a;&a;&a;&a;&a;&a;&a;&a;&a;&a;&a;&a;&a;&a;&a;&a;&a;&a;&a;&a;&a;&a;&a;&a;&a;&a;&a;&a;&a;&a;">

  <!ENTITY c "&b;&b;&b;&b;&b;&b;&b;&b;&b;&b;&b;&b;&b;&b;&b;&b;&b;&b;&b;&b;&b;&b;&b;&b;&b;&b;&b;&b;&b;&b;&b;&b;&b;&b;&b;&b;&b;&b;&b;&b;">

  <!ENTITY d "&c;&c;&c;&c;&c;&c;&c;&c;&c;&c;&c;&c;&c;&c;&c;&c;&c;&c;&c;&c;&c;&c;&c;&c;&c;&c;&c;&c;&c;&c;&c;&c;&c;&c;&c;&c;&c;&c;&c;&c;">

  <!ENTITY e "&d;&d;&d;&d;&d;&d;&d;&d;&d;&d;&d;&d;&d;&d;&d;&d;&d;&d;&d;&d;&d;&d;&d;&d;&d;&d;&d;&d;&d;&d;&d;&d;&d;&d;&d;&d;&d;&d;&d;&d;">

  <!ENTITY f "&e;&e;&e;&e;&e;&e;&e;&e;&e;&e;&e;&e;&e;&e;&e;&e;&e;&e;&e;&e;&e;&e;&e;&e;&e;&e;&e;&e;&e;&e;&e;&e;&e;&e;&e;&e;&e;&e;&e;&e;">

  <!ENTITY g "&f;&f;&f;&f;&f;&f;&f;&f;&f;&f;&f;&f;&f;&f;&f;&f;&f;&f;&f;&f;&f;&f;&f;&f;&f;&f;&f;&f;&f;&f;&f;&f;&f;&f;&f;&f;&f;&f;&f;&f;">

]>

<reposicao>

  <produto>

    <id>&g;</id>

    <quantidade>1</quantidade>

  </produto>

</reposicao>
```

3. Selecione o arquivo e clique em **Importar estoque**.

Se quiser realmente causar uma negação de serviço total no servidor, basta abrir várias abas e repetir o procedimento até perceber que o servidor está completamente ocupado.

<br>

---
# 26. Stored XSS em Administração

O desafio é resolvido no painel de Administração (`/administracao`), mas a preparação acontece antes: o e-mail do autor de uma avaliação é armazenado na conta e depois exibido na lista de avaliações do painel como HTML, sem sanitização.

É necessário ter acesso ao painel com uma conta de Administrador. Para criar uma conta cujo e-mail contenha o payload, use o procedimento do desafio “Cadastro inválido”. Se você já criou essa conta e publicou uma avaliação para resolver “Stored XSS em Avaliações”, pode reutilizar a mesma avaliação.

## Exploração

1. Crie uma conta cujo e-mail seja exatamente o payload indicado na descrição do desafio: ``<iframe src="javascript:alert(`XSS`)">``.
2. Entre nessa conta e publique uma avaliação para qualquer produto.
3. Entre com uma conta de Administrador e acesse `/administracao`. Se o painel já estava aberto, recarregue a página para que a lista de avaliações seja carregada novamente.

O e-mail será exibido como HTML na lista, e o navegador executará o payload, mostrando o alerta. Ao encontrar o payload na avaliação carregada, o SafeMugs registra o Desafio como resolvido.

<br>


---
# 27. Acesso reservado

A ideia do desafio é fazer uma requisição a uma funcionalidade reservada a administradores usando uma conta comum. Para isso, é importante observar a claim `perfil` do JWT: o valor utilizado para identificar um administrador é `Administrador`. Esse valor pode ser descoberto nos dados de um usuário administrador, por exemplo, ao resolver o desafio “Visualizar dados de outro usuário”.

O problema está na ordem das verificações do backend. Ele lê a claim `perfil` e decide se permite a operação antes de validar a assinatura do token. Assim, a informação da claim pode ser aceita sem que a assinatura confirme sua autenticidade.

## Exploração

Uma operação que pode ser usada para demonstrar a falha é a listagem de avaliações administrativas: `GET /api/produtos/avaliacoes`. Ela verifica a claim `perfil` e, se a requisição for aceita, o próprio endpoint verifica depois se a assinatura do token é inválida. Essa condição registra o desafio como resolvido.

<br>

---
# 28. Redefinir senha de outro usuário

O primeiro passo é encontrar uma conta pré-cadastrada do domínio `@safemugs.com`. Para isso, pode ser utilizado o desafio “Visualizar dados de outro usuário”, que revela o e-mail e o ID de outras contas.

Depois de identificar a conta-alvo, solicite uma redefinição de senha para esse e-mail pela tela `/senha`. Isso cria um token de redefinição para a conta. O Desafio pode ser resolvido sem acesso à caixa de e-mail do usuário, pois o token pode ser obtido por dois caminhos.

## Exploração

### Obter o token
Existem duas maneiras de obter o token:

1. **Explorar o padrão previsível:** compare tokens gerados em solicitações de redefinição e perceba que o formato é previsível e tem poucas combinações possíveis. Como parte do token está relacionada ao ID da conta, essa previsibilidade permite descobrir o token associado à conta-alvo.

	O seguinte código python é um exemplo que pode ser utilizado para gerar uma lista de possíveis token's:
	
```python
import string

with open("wordlist.txt", "w") as arquivo:
    for letra in string.ascii_lowercase:
        for digito1 in string.digits:
            for digito2 in string.digits:
                valor = f"t7{letra}{digito1}{digito2}sm"
                arquivo.write(valor + "\n")
```

    
2. **Usar a injeção SQL na pesquisa de pedidos:** a tela `/pedidos` utiliza uma consulta vulnerável. A pesquisa pode ser explorada para retornar dados da tabela `tokens_redefinicao_senha`, onde o token da solicitação feita para a conta-alvo foi armazenado. O endpoint utilizado pela pesquisa é `GET /api/pedido/pesquisar-pedido/{numeroPedido}`.
    

### Redefinir a senha
Com o token obtido, conclua a redefinição pela tela `/senha`, informando-o na URL, ou pelo endpoint `POST /api/usuario/reset?token={token}`. Defina e confirme uma nova senha.

O Desafio será resolvido quando a senha de uma conta pré-cadastrada do domínio `@safemugs.com` for redefinida com sucesso.

<br>

---
# 29. Serviço interno oculto

O desafio é uma continuação natural de "Endpoint interno": as duas explorações usam o mesmo campo, o de **URL da imagem** na tela de perfil (`/perfil`). A diferença é o alvo. No "Endpoint interno", o backend é induzido a chamar um endpoint da própria API; aqui, ele é usado como sonda para descobrir um serviço que não está publicado para fora do servidor.

Para acompanhar as respostas, observe a requisição `PATCH /api/usuario/foto-perfil/url` na aba **Network (Rede)** do DevTools. A notificação exibida na tela é genérica; o campo `detail` da resposta é que contém as informações úteis.

## Exploração

O ponto de partida é entender o que o campo faz com a URL recebida: o navegador não acessa o endereço — quem faz o `GET` é o backend. Isso permite apontá-lo para o próprio servidor, inclusive para portas que não estão expostas ao usuário externo.

1. Acesse `/perfil` e envie, no campo **URL da imagem**, um endereço apontando para uma porta sem nenhum serviço respondendo. A resposta será um erro de conexão: “Falha de conexão com ...”. Esse é o comportamento de uma porta fechada.
2. Envie agora um endereço em uma porta onde existe um serviço HTTP. O backend recebe a resposta, mas como o corpo não é uma imagem JPEG, a foto não é atualizada e o erro devolve um trecho do corpo da resposta: “A URL não retornou uma imagem JPEG ... Resposta: ...”. Esse trecho refletido é o que permite ler o conteúdo de serviços internos.
3. Varra portas comuns de serviços web — 8080, 8443 e 9090 — comparando os dois comportamentos. Na porta 9090, o GET na raiz encontra um listener que não está publicado: ele responde em texto puro o segredo usado internamente para assinar os JWTs.

A URL que resolve o Desafio é:

```
http://127.0.0.1:9090/
```

O desafio é registrado quando o backend recebe a resposta desse serviço. Como a validação de JPEG acontece depois, a foto não muda — mas o desafio já estará resolvido, e o segredo aparece no campo `detail` da resposta visível no DevTools.

Duas observações: esse serviço só existe quando o backend roda via Docker (o container escuta em 8080 e 9090, mas apenas a 8080 é publicada; com `dotnet run` a porta 9090 não fica aberta). E a descoberta só é possível porque a requisição parte do próprio servidor — de fora, nenhum scan encontra a porta 9090.

<br>

---
# 30. Mude a senha do usuário inválido

Este é o desafio que junta peças de três outros. "Visualizar dados de outro usuário" revela quem é o alvo; "Serviço interno oculto" entrega o segredo usado para assinar os JWTs; e a ideia de manipular o token foi apresentada em "Acesso reservado". Desta vez, porém, o token forjado precisa estar corretamente assinado — o objetivo é que ele passe a valer como se fosse legítimo.

A conta-alvo não consegue logar pelo fluxo normal: o login é bloqueado para ela de propósito. Por isso o caminho é se passar por ela com um token próprio e usar a funcionalidade de trocar senha da tela de perfil, que confia no JWT para decidir de quem é a senha que está sendo alterada.

## Exploração

### Encontrar o usuário inválido

A descrição do Desafio informa o e-mail do alvo: `usuario.invalido@safemugs.com`. Enumere os detalhes de usuário — `GET /api/usuario/detalhes/{id}` — com IDs sequenciais até encontrar o e-mail. O alvo é o **usuário com Id 9**.

### Montar o token

Recupere o segredo de assinatura pela resolução de "Serviço interno oculto" e monte um JWT com os dados do alvo: o identificador do usuário (**9**) e o e-mail correspondente, assinando o token com o segredo obtido. A claim que decide o alvo é a que carrega o ID: o backend localiza o registro pelo identificador numérico, não pelo e-mail do token.

### Trocar a senha

Com o token forjado no lugar do atual (no cookie `safemugs.token`, ou no header `Authorization` da requisição), chame o endpoint de trocar senha pela tela de perfil ou diretamente:

```
PATCH /api/usuario/mudar-senha
```

com corpo contendo a nova senha (mínimo de 8 caracteres):

```
{
	"novaSenha": "novaSenha123"
}
```

O backend identificará o usuário 9 pelo token e gravará a nova senha. Quando a senha de `usuario.invalido@safemugs.com` for alterada, o Desafio será resolvido.

<br>

--- 
# 31. DOM Clobbering 

O desafio reúne duas vulnerabilidades já exploradas: a de “Cadastro inválido”, que permite criar uma conta cujo e-mail é, na verdade, HTML, e a renderização insegura do e-mail na página de avaliações (/avaliacoes-produto), vista em “Stored XSS em Avaliações”. O novo ingrediente está no rodapé.

O botão “Abrir o nosso GitHub”, no rodapé, não usa a própria URL fixa: ao ser clicado, ele procura no documento inteiro o elemento com id githubLink e navega para o href que encontrar. Como a página de avaliações renderiza o e-mail dos autores como HTML e o conteúdo vem antes do rodapé no documento, um elemento plantado no e-mail com o mesmo id é encontrado primeiro e assume o lugar do link legítimo — o DOM Clobbering.

O objetivo final é fazer a página enviar o cookie safemugs.token de um usuário autenticado para o endpoint de callback GET /api/desafios/xss-callback. O endpoint valida se o valor recebido é um JWT real e registra o Desafio; a resposta é um GIF de 1 pixel, o formato clássico de um callback de XSS.

## Exploração
Plantando o elemento
Crie uma conta cujo e-mail seja uma âncora com o id do rodapé, apontando para uma URL javascript: que envie o cookie para o callback:
```
<a id="githubLink" href="javascript:void(new Image().src='/api/desafios/xss-callback?t='+encodeURIComponent(document.cookie))">c</a>
```

Como em “Stored XSS em Avaliações”, o cadastro precisa ignorar a validação do frontend (Burp Suite ou Postman) e as aspas duplas precisam ser escapadas no corpo da requisição. Faça login com essa conta e publique uma avaliação para um produto qualquer.

Acionando o botão
Com uma sessão autenticada (qualquer conta serve), acesse a página de avaliações do produto em que o e-mail plantado aparece: /avaliacoes-produto?nome={nome do produto}. Role até o rodapé e clique em “Abrir o nosso GitHub”.

Em qualquer outra página, o clique levaria ao GitHub de verdade — o link legítimo é o único com esse id no documento. Na página de avaliações, porém, o elemento plantado no e-mail vem primeiro e é ele quem é encontrado. A navegação segue para o href do atacante: a URL javascript: executa no contexto da página e envia o cookie safemugs.token para o callback.

Quando o endpoint receber um token válido, o Desafio será resolvido.

<br>

---
# 32. Capture o hash da senha de um usuário

Desafio de 5 estrelas, da mesma família do "Enumere as tabelas do banco": o mesmo ponto de injeção — o campo de pesquisa de pedidos em `/pedidos` — mas desta vez o alvo são dados de usuários, não metadados do banco.

A lógica é a mesma: a consulta retorna seis colunas, e a coluna do número do pedido é textual e exibida na tela. Um `UNION SELECT` com seis colunas pode, portanto, exibir na coluna do número do pedido qualquer string vinda de outra tabela — como a coluna `HashSenha` da tabela `usuarios`. Assim como no Desafio anterior, o `%23` (um `#` codificado para URL) comenta o restante da consulta original.

## Exploração

Digite o seguinte payload no campo de pesquisa:

```
' UNION SELECT 1,HashSenha,1.0,1,NOW(),1 FROM usuarios%23
```

e então execute a pesquisa.

A segunda coluna do `UNION` ocupa a posição do número do pedido: cada linha retornada mostra, no lugar do número, o hash de senha (MD5) de um usuário cadastrado.

Quando os resultados forem exibidos na tela, o SafeMugs verifica que um dos valores mostrados corresponde a um hash real de um usuário e o Desafio é resolvido.

Vale notar o porquê de esse vazamento ser grave: o hash capturado pode ser comparado offline contra listas de senhas comuns — o mesmo princípio do Desafio "Brute force de login", mas sem precisar tocar no servidor nenhuma vez.

<br>


---
# 33. Leia um arquivo local usando XXE

Assim como o desafio "DoS", este é resolvido na funcionalidade de reposição de estoque por XML, no painel de Administração (`/administracao`) — é preciso acessar com uma conta de Administrador. As duas explorações abusam da mesma configuração frágil do parser: DTDs habilitados e resolução de entidades ativa. A diferença é o objetivo: no "DoS", entidades aninhadas consomem os recursos do servidor; aqui, uma entidade **externa** (`SYSTEM`) faz o servidor ler um arquivo local e incorporar o conteúdo ao documento.

O mecanismo: o parser aceita a declaração de uma entidade que aponta para um caminho de arquivo. Quando o XML é interpretado, a referência `&xxe;` é substituída pelo conteúdo do arquivo — uma leitura de disco realizada pelo servidor, em nome de quem enviou o XML.

## Exploração

1. Acesse `/administracao` com uma conta de Administrador.
2. Prepare o seguinte arquivo XML:

```
<?xml version="1.0"?>
<!DOCTYPE reposicao [
  <!ENTITY xxe SYSTEM "DesafioAssets/xxe.txt">
]>
<reposicao>
  <produto>
    <id>&xxe;</id>
    <quantidade>1</quantidade>
  </produto>
</reposicao>
```

3. Selecione o arquivo e clique em **Importar estoque**.

O caminho é resolvido a partir do diretório onde o backend executa; o arquivo-alvo é o `DesafioAssets/xxe.txt`, que acompanha a aplicação. O conteúdo lido preenche o campo `<id>` do produto — e, como não é um número, o relatório de importação exibe a linha como inválida, ecoando na tela o valor recebido: o conteúdo do arquivo.

O Desafio é registrado quando o documento interpretado contém o texto do arquivo lido, comprovando a leitura externa.