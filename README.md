1. Criação da Conta e Configuração do Servidor 

O primeiro passo foi acessar a plataforma InfinityFree e criar uma conta gratuita para hospedar o projeto. 
Após o cadastro, entrei no painel de controle (cPanel) e selecionei a ferramenta phpMyAdmin, responsável pela gestão do banco de dados e fiz a criação da tabela. 

 

2. Criação do Banco de Dados 

Dentro do phpMyAdmin, criei um novo banco de dados MySQL. 
Em seguida, elaborei o script SQL contendo a estrutura necessária para o sistema, incluindo a criação de duas tabelas principais: 

cadastro — responsável por armazenar os dados de usuários ou informações inseridas no sistema. 

listas — utilizada para exibir ou relacionar os dados cadastrados. 

Durante essa etapa, substituí o nome do banco de dados “teste” pelo ID real do banco de dados gerado automaticamente pelo InfinityFree, garantindo a conexão correta com o servidor remoto. 

 

3. Criação do Repositório no GitHub 

Após configurar o banco de dados, criei um repositório no GitHub para armazenar e versionar os arquivos do projeto. 
Os seguintes arquivos foram adicionados ao repositório: 

conectar.php → responsável por estabelecer a conexão entre o site e o banco de dados MySQL. 

estilos.css → arquivo de estilo para definir o layout e a aparência das páginas. 

pesquisa.html → página principal do sistema, onde o usuário realiza consultas ou cadastros. 

pesquisa_resultado.php → página responsável por exibir os resultados retornados do banco de dados conforme a pesquisa realizada. 

 
