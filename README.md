# Screenmatch
Projeto desenvolvido no Nível 1 "Aplicações Web com Java e Spring" da Carreira Desenvolvimento Back-End Java da Alura.

## Descrição

O Screenmatch é uma aplicação de console que permite aos usuários interagir com informações sobre séries de TV. A aplicação consome a API do OMDb para buscar dados de séries, como sinopse, avaliação, número de temporadas e muito mais. Além disso, o Screenmatch oferece funcionalidades para filtrar e classificar as séries com base em diferentes critérios, como gênero, número de temporadas e avaliação.

## Funcionalidades

- **Buscar séries**: Pesquise séries de TV pelo título e salve-as no banco de dados.
- **Buscar episódios**: Encontre todos os episódios de uma série específica.
- **Listar séries buscadas**: Exiba uma lista de todas as séries salvas.
- **Filtrar séries**: Filtre as séries por número de temporadas e avaliação.
- **Top 5 séries**: Veja as 5 séries mais bem avaliadas.
- **Buscar por categoria**: Encontre séries de um gênero específico.

## Tecnologias Utilizadas

- **Java 17**: A linguagem de programação principal utilizada no projeto.
- **Spring Boot**: O framework utilizado para criar a aplicação.
- **Spring Data JPA**: Para facilitar o acesso e a manipulação de dados.
- **PostgreSQL**: O banco de dados utilizado para armazenar as informações das séries.
- **OMDb API**: A fonte de dados para as informações das séries.
- **Jackson**: Para a desserialização de dados JSON.

## Como Executar

Para executar o projeto, siga os passos abaixo:

1. **Clone o repositório**:
   ```bash
   git clone https://github.com/seu-usuario/screenmatch.git
   ```

2. **Configure o banco de dados**:
   - Crie um banco de dados PostgreSQL.
   - Atualize as configurações de conexão no arquivo `application.properties`.

3. **Execute a aplicação**:
   - Abra o projeto em sua IDE de preferência.
   - Execute a classe `ScreenmatchApplication`.

A aplicação iniciará no console, onde você poderá interagir com o menu de opções.
```