# TBL2 - Fase 3

O objetivo da fase 3 do TBL é criar um plano de teste e roteiro de testes para o projeto "Sistema gerenciador de TBLs"

O sistema tem como objetivo prover uma plataforma de automatização das atividades do Team-Based Learning.

***
### Backlog do produto - Release 01
***

Neste tópico está o conjunto de atividades da primeira release do produto.

#### Sprint01 (Autenticação e Autorização)

![sprint01](https://user-images.githubusercontent.com/14116020/28004151-f739c728-6518-11e7-9aec-c96194e7d2c4.png)
![sprint01](https://user-images.githubusercontent.com/14116020/28004157-fec1d1e8-6518-11e7-90a7-c3af9e360a47.png)

#### Sprint02 (Disciplinas e Turmas)

![sprint02](https://user-images.githubusercontent.com/14116020/28004208-7a5b309c-6519-11e7-9f0a-7873349f9a0b.png)
![sprint02](https://user-images.githubusercontent.com/14116020/28004210-7c2c3448-6519-11e7-8c2c-1ed0d316d15f.png)

#### Sprint03 (Alunos)

![sprint03](https://user-images.githubusercontent.com/14116020/28004241-b302766c-6519-11e7-9444-865a22ebcbe2.png)

#### Sprint04 (Grupos)

![sprint04](https://user-images.githubusercontent.com/14116020/28004269-dd475e7e-6519-11e7-9d35-97e91ade5506.png)

#### Sprint05 (Sessões)

![sprint05](https://user-images.githubusercontent.com/14116020/28004295-068e2ab0-651a-11e7-9a70-da1650ca1f30.png)

***
### Foco da atividade - sprint01
***

Para a fase 3 do TBL vocês terão que elaborar uma estrategia para testar a funcionalidades descritas pelas US abaixo. Essa funcionalidade consiste em um CRUD completo de usuários. Dentro da estrategia será necessário identificar os níveis, focos de qualidade, tipos de teste, as técnicas a serem adotadas e ambientes que serão necessários. Com essas definições elabore um roteiro contendo todos os casos de teste que satisfaça a estrategia estabelecida. Finalmente construa o plano de teste para ser entregue aos testadores para ser executado. Maiores detalhes poderão ser encontrados ao longo deste texto.

As US são:

#### [US04] - Eu como usuário, desejo me cadastrar no sistema TBL, atualizar minhas informações e deletar minha conta

Porém para fins didaticos da disciplina ela será quebrado em 5 histórias de usuário:

* [US01] Eu como usuário desejo me cadastrar no sistema TBL.
* [US02] Eu como usuário desejo editar minhas informações pessoais.
* [US03] Eu como usuário desejo deletar minha conta.
* [US04] Eu como usuário desejo visualizar as minhas informações.
* [US05] Eu como usuário desejo atualizar minha senha.
* [US06] Eu como usuário desejo acessar o nome completo do usuário e seu nome curto, além de verificar se ele é professor ou aluno.

**Dica**: Além do CRUD foque também nas permissões de usuários professor, aluno e monitor e entre usuários, por exemplo, um usuário não pode editar ou deletar informações de outro usuário.

**Dica**: Não se limitem somente ao CRUD, pensem em possibilidades a serem testadas nesse contexto de autenticação. Os processos de login e logout já foram testados e aprovados. Lembre-se uma funcionalidade pode ter N casos de teste.

**Dica**: Tem testes para url invalida, campos invalidos, entre outros, as saídas sempre são um caso de status de requisição HTTP como 400 Bad request, 200 OK... além de alguns casos de mensagems como "Este campo não pode estar vazio", ... e comparação da quantidade de usuários, por exemplo, você inicialmente tem 2 usuarios no sistema, se deletar ele vai ficar com 1 usuários no sistema, com isso tem como fazer vários testes, isso tudo são para os testes de integração, os testes unitarios estão baseadas nos dados do usuário como nome completo, nome curto, e a diferença entre professor, monitor e aluno.

Link para requisições HTTP: https://httpstatusdogs.com/

#### [EN01] Eu como desenvolvedor desejo ter um ambiente de homologação e testes, ambos automatizados

* Critérios de aceitação:

  - Os ambientes terão que ser feitos no docker via Dockerfile e Docker-Compose.
  - O ambiente deve subir em apenas um comando.
  - O ambiente de homologação deve ser uma cópia exata do ambiente de produção.
  - O ambiente de teste deve ter um comandos para rodar os scripts de testes de forma automatizada.

**Dica**: Teste de instalação.

***
#### Modelo Entidade-Relacionamento - User
***

|Atributo|Tipo|Característica|Descrição|
|--------|----|--------------|---------|
|email|string|obrigatório|Email que será usado como username do usuário|
|name|string|obrigatório|Nome completo do usuário|
|institution|string|opcional|Universidade ou Escola que o usuário está inserido|
|course|string|opcional|Curso da universidade ou período escolar|
|photo|image|opcional|Foto do usuário|
|is_teacher|boolean|obrigatório|Verifica se o usuário é professor ou aluno|
|created_at|date|automático|Data de criação da conta|
|updated_at|date|automático|Data de modificação da informações da conta|

**Dica**: Não precisa criar todos os fluxos de dados, só validar os obrigatórios com foco maior no email que é único.

***
### Definições para o plano de teste
***

Criar um plano de teste respondendo as seguintes perguntas:

* Defina uma introdução ao documento do que são testes e defina o objetivo do documento.

* Defina quais os níveis de testes serão utilizados para identificar os casos de testes? Unitário, Integração e Sistema.

* Defina quais os tipos de testes que deverão ser feitos? Funcional e Não funcional

* Defina quais os métodos, técnicas e ferramentas usadas nos testes? Caixa preta, Caixa branca, Particionamento de equivalência e Análise de valor limite.

* Defina quais testes serão automatizados e quais serão feitos manualmente?

* Defina quais serão os ambientes onde os testes deverão ser feitos? Desenvolvimento, Teste, Homologação e produção

* Defina como será obtida a massa de dados a serem usados nos testes, criando uma tabela do tipo:

|Nível de teste|Volume de dados|Origem dos dados|Ambiente|
|--------------|---------------|----------------|--------|
|Unitario, integração, sistema ou aceitação|pequeno ou grande|manual, automatica, dados reais|desenvolvimento, teste, homologacao, produção|

***
### Template para o roteiro de teste
***

<table>
  <tr>
    <td colspan="2"><b>TC01: Nome do teste</b></td>
  </tr>
  <tr>
    <td>Objetivo</td>
    <td>O que o teste se propõe a testar</td>
  </tr>
  <tr>
    <td>Requisitos</td>
    <td>Caso de uso, especificação suplementar ou história de usuário</td>
  </tr>
  <tr>
    <td>Foco de qualidade</td>
    <td>Funcional, Desempenho, amigabilidade, etc...</td>
  </tr>
  <tr>
    <td>Nível</td>
    <td>Unitário, Integração, Funcional (sistema), Aceitação, etc...</td>
  </tr>
  <tr>
    <td>Técnica</td>
    <td>Caixa branca, caixa preta, etc...</td>
  </tr>
  <tr>
    <td>Ambiente</td>
    <td>Desenvolvimento, Homologação, etc...</td>
  </tr>
  <tr>
    <td>Atores participantes</td>
    <td>Professor, aluno, usuário, ferramenta, etc...</td>
  </tr>
  <tr>
    <td>Pré-Condições</td>
    <td>
      <ul>
        <li>As pré-condições requeridas para a execução dos testes</li>
        <li>...</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Entradas</td>
    <td>
      <ul>
        <li>As entradas requeridas para a execução dos testes</li>
        <li>...</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Saídas</td>
    <td>
      <ul>
        <li>As saídas esperadas dos testes</li>
        <li>...</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td>Status</td>
    <td>OK ou FAIL</td>
  </tr>
  <tr>
    <td>Defeito</td>
    <td>Caso de FAIL a descrição do defeito</td>
  </tr>
</table>

**Observação**: O campo de Status e Defeitos devem ser preenchido somente na execução dos testes, para fins didáticos insira OK no Status e N/A nos Defeitos.