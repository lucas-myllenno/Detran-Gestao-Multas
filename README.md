# Sistema de Gerenciamento de Multas

Aplicação desktop desenvolvida em C# com Windows Forms para o gerenciamento de multas de trânsito, proprietários, veículos e radares.

## Funcionalidades

- Login de administrador;
- Cadastro de proprietários;
- Cadastro de veículos associados a um proprietário;
- Cadastro de radares e localidades;
- Alteração dos dados de proprietários;
- Alteração dos dados de radares;
- Remoção de veículos;
- Consulta de veículos;
- Consulta de proprietários;
- Consulta de radares;
- Histórico de multas;
- Registro da data e hora de acesso.

## Tecnologias

- C#;
- Windows Forms;
- .NET Framework 4.5;
- MySQL;
- MySQL Connector/NET;
- Visual Studio.

## Estrutura do projeto

```text
Sistema de Multas do Detran/
├── Interface.cs
├── Interface.Designer.cs
├── Interface.resx
├── Program.cs
├── App.config
└── Properties/
Sistema de Multas do Detran.sln
```

`Interface.cs` contém a tela principal, os eventos dos controles e as operações realizadas no banco de dados. `Program.cs` inicia o formulário principal.

## Banco de dados

A aplicação usa uma conexão MySQL aberta no carregamento do formulário principal.

Antes de executar, configure o servidor, porta, banco de dados, usuário e senha na instância `MySqlConnection` declarada no início de `Interface.cs`.

As operações implementadas esperam um banco chamado por padrão `Sistema` e as seguintes tabelas:

| Entidade | Campos utilizados pela aplicação |
| --- | --- |
| `administrador` | `LOGIN`, `SENHA`, `NOME`, `CPF` |
| `proprietarios` | `CPF`, `RG`, `NOME`, `CIDADE`, `ESTADO`, `PONTOS`, `MULTAS` |
| `veiculos` | `PLACA`, `MARCA`, `MODELO`, `RESTRICAO`, `PROPRIETARIO` |
| `radares` | `ID`, `LOCALIZACAO`, `DETALHES`, `PESO` |
| `multas` | `PLACA`, `RADAR`, `VELOCIDADE`, `VALOR`, `DATA`, `HORA` |

> Não há um script SQL de criação das tabelas ou carga inicial de dados neste repositório. Esse esquema precisa ser criado no MySQL antes da execução.

### Segurança

O projeto atual configura a conexão diretamente no código e monta comandos SQL a partir dos campos digitados pelo usuário. Para uso real ou em ambiente compartilhado, recomenda-se remover as credenciais do código, usar parâmetros em todas as consultas e proteger o acesso ao banco.

## Executando o projeto

1. Instale o Visual Studio com suporte ao desenvolvimento desktop .NET.
2. Instale o MySQL e crie o banco e as tabelas utilizadas pela aplicação.
3. Instale uma versão compatível do MySQL Connector/NET.
4. Abra `Sistema de Multas do Detran.sln`.
5. Verifique a referência `MySql.Data` no projeto.
6. Configure a conexão MySQL em `Sistema de Multas do Detran/Interface.cs`.
7. Compile e execute a aplicação no Visual Studio.

Configuração atual do projeto:

| Item | Valor |
| --- | --- |
| Tipo de aplicação | Windows Forms |
| Framework | .NET Framework 4.5 |
| Plataforma | Any CPU |
| Banco de dados | MySQL |
| Assembly | `Sistema de Multas do Detran` |

## Uso

1. Execute o aplicativo.
2. Informe o usuário e a senha de um administrador cadastrado.
3. Use o menu para cadastrar ou consultar proprietários, veículos e radares.
4. Consulte o histórico de multas.
5. Use as opções de alteração ou remoção disponíveis na interface.

## Fluxo principal

- O administrador faz login;
- Proprietários são cadastrados com CPF, RG, nome e endereço;
- Veículos são associados a um proprietário pelo CPF;
- Radares armazenam localização, detalhes e peso;
- As telas de consulta apresentam os registros em controles de lista;
- O histórico consulta os dados da tabela `multas`.

## Telas

Login:

<img src="img_login.png" width="350" alt="Tela de login" />

Informações:

<img src="img_informacoes.png" width="350" alt="Tela de informações" />

### Cadastros

<img src="img_cadProprietarios.png" width="350" alt="Cadastro de proprietários" />
<img src="img_cVeiculo.png" width="350" alt="Cadastro de veículo" />
<img src="img_cLocal.png" width="350" alt="Cadastro de local" />

### Consultas

<img src="img_hmultas.png" width="350" alt="Histórico de multas" />
<img src="img_cVeiculos.png" width="350" alt="Consulta de veículos" />
<img src="img_cRadares.png" width="350" alt="Consulta de radares" />
<img src="img_cProprietarios.png" width="350" alt="Consulta de proprietários" />

### Alterações

<img src="img_aProprietarios.png" width="350" alt="Alteração de proprietários" />
<img src="img_aRadar.png" width="350" alt="Alteração de radar" />

### Remoção

<img src="img_rVeiculo.png" width="350" alt="Remoção de veículo" />
