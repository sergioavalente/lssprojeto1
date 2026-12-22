# Orquestração de Plataforma Wiki Colaborativa com Docker Compose

Este projeto consiste na implementação de uma plataforma Wiki funcional utilizando tecnologias de virtualização leve. O sistema baseia-se no **BookStack**, uma aplicação *open-source* para organização de documentação técnica, suportada por uma base de dados relacional **MariaDB**.

A infraestrutura foi desenhada para ser totalmente portátil e reprodutível, utilizando o **Docker Compose** para orquestrar os serviços, gerir redes isoladas e garantir a persistência de dados críticos através de volumes. Esta solução permite reduzir drasticamente o tempo de configuração inicial e garantir que o ambiente de execução é idêntico em qualquer máquina.

O objetivo final é demonstrar como o uso de contentores simplifica a manutenção e a escalabilidade de aplicações modernas, proporcionando ao mesmo tempo um repositório centralizado e organizado para todo o conhecimento técnico do projeto.

## Arquitetura

### Arquitetura do Projeto

A arquitetura do projeto baseia-se num modelo de microsserviços orquestrados por Docker. A aplicação (BookStack) e a base de dados (MariaDB) correm em contentores isolados que comunicam através de uma rede interna do tipo *bridge*.

A comunicação é estabelecida via DNS interno do Docker, onde a aplicação localiza o servidor de dados através do nome de serviço `wiki_db`, garantindo segurança ao não expor a base de dados diretamente à rede externa.

![Diagrama de Arquitetura de Rede](assets/img/fig1.png)

### Arquitetura do Repositório

O código e a documentação estão organizados da seguinte forma para facilitar a manutenção e avaliação:

```text
.
├── assets/               # Capturas de ecrã (screenshots) do programa em execução 
│   └── img/              # Diagrama utilizado
├── docs/                 # Documentação completa em PDF (Wiki exportada)
├── app_data/             # Volume de dados da aplicação (criado na execução)
├── db_data/              # Volume de dados da base de dados (criado na execução)
├── docker-compose.yml    # Ficheiro de configuração da infraestrutura
├── .gitignore            # Ficheiros e pastas ignorados pelo Git
├── LICENSE               # Licença MIT do projeto
└── README.md             # Documentação principal do repositório

```

## Instalação e Execução

### Pré-requisitos

* Docker Desktop ou Docker Engine
* Docker Compose

### Execução

1. Clona o repositório para a tua máquina local:
```bash
git@github.com:sergioavalente/lssprojeto1.git
```

2. Navega para a diretoria do projeto e inicia os contentores em background:
```bash
docker compose up -d
```

3. Acede à aplicação através do navegador em:
`http://localhost:3000`

4. Utiliza as credenciais padrão para iniciar sessão:
* User: `admin@admin.com`
* Password: `password`

## Avaliação

O projeto foi validado através de testes de persistência e conectividade, garantindo que os dados sobrevivem ao reinício e remoção dos contentores. A interface abaixo demonstra a Wiki operacional e a navegação estruturada entre os capítulos técnicos documentados.

![Página Inicial - Livros](assets/print1.png)

![Visão Geral do Projeto](assets/print2.png)

![Capítulo 2 - Docker](assets/print3.png)

![Capítulo 5 - Redes Docker](assets/print4.png)

![Detalhe do Capítulo 5 - Redes](assets/print5.png)

![Diagrama Integrado na Wiki](assets/print6.png)

![Capítulo 9 - Git e GitHub](assets/print8.png)

![Capítulo 10 - Conclusão](assets/print7.png)

## Autores

* [**Sérgio Valente**](https://github.com/sergioavalente)
* [**Francisco Lourdes**](https://github.com/Francisco-Lourdes)
* [**Gonçalo Santos**](https://github.com/GoncaloSantos10)

## Licença

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.




