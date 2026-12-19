# SilvIA
### Sistema Inteligente de Localização, Validação e Inventário de Ativos

![Status](https://img.shields.io/badge/Status-Em%20desenvolvimento-blue)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E)
![HTML5](https://img.shields.io/badge/HTML5-E34F26)
![CSS3](https://img.shields.io/badge/CSS3-1572B6)
![PWA](https://img.shields.io/badge/Aplicação-PWA-5A0FC8)

## Sobre o projeto

O **SilvIA** é um sistema desenvolvido para auxiliar na execução, no controle e na modernização dos processos de inventário patrimonial, concebido a partir das necessidades operacionais.

O projeto busca reduzir atividades manuais, facilitar a identificação e a conferência de bens, minimizar erros operacionais e melhorar a padronização e a rastreabilidade dos registros patrimoniais.

Desenvolvido como uma aplicação web progressiva (Progressive Web App — PWA), o SilvIA permite a utilização em computadores e dispositivos móveis, sem exigir a instalação convencional de um software.

O sistema encontra-se em desenvolvimento contínuo, com uma versão operacional voltada à execução de inventários e uma arquitetura centralizada prevista para suas próximas etapas de evolução.

## Acesso ao sistema

**[Acessar o SilvIA](https://wagneramengual.github.io/Sistema-de-inventario/)**

Para demonstrações e testes, recomenda-se utilizar planilhas fictícias ou anonimizadas, compatíveis com os formatos de importação da aplicação.

## Objetivos

- Agilizar a execução dos inventários patrimoniais.
- Reduzir erros de identificação e registro de bens.
- Padronizar os procedimentos de conferência patrimonial.
- Facilitar a identificação de divergências e a realização de diligências.
- Automatizar a geração de etiquetas e relatórios.
- Subsidiar a gestão e a tomada de decisão com informações estruturadas.
- Preparar a centralização e a consolidação dos resultados dos inventários.

## Funcionalidades da aplicação

| Funcionalidade | Descrição |
| --- | --- |
| Importação de planilhas | Carregamento de listas de bens patrimoniais em formatos compatíveis. |
| Identificação patrimonial | Registro manual ou por leitura de códigos de barras, considerando numerações patrimoniais antigas e novas. |
| Conferência de bens | Registro dos bens localizados, não localizados e encontrados fora da lista. |
| Scanner e câmera | Recursos de leitura por dispositivos compatíveis, sujeitos às permissões do navegador. |
| Diligências | Modo específico para conferência de bens anteriormente não localizados. |
| Indicadores e filtros | Acompanhamento do progresso e consulta aos registros conforme critérios de seleção. |
| Registro fotográfico | Associação opcional de fotografias aos bens inventariados. |
| Etiquetas patrimoniais | Geração de etiquetas para identificação dos bens. |
| Relatórios e exportação | Geração de arquivos para conferência, consolidação e documentação do inventário. |
| Persistência local | Manutenção do progresso no dispositivo, conforme os recursos disponíveis na aplicação. |

A disponibilidade e o comportamento de determinados recursos, especialmente câmera e scanner, podem variar conforme a versão da aplicação, o navegador e o dispositivo utilizado.

## Fluxo operacional

1. Exportar a relação de bens do sistema patrimonial de origem ou preparar uma planilha compatível.
2. Importar a relação de bens no SilvIA.
3. Realizar a conferência física mediante leitura ou digitação do número patrimonial.
4. Registrar a situação dos bens, divergências e informações complementares.
5. Acompanhar os indicadores de progresso e realizar as conferências necessárias.
6. Exportar os resultados para análise, validação e documentação.
7. Realizar diligências complementares, quando necessário.

## Compatibilidade com o sistema de patrimônio original

Considerando a ausência de uma interface de integração disponibilizada pelo sistema de gestão atual para o fluxo em questão, o SilvIA adota a importação e a exportação de arquivos através de planilhas como mecanismo de intercâmbio de informações.

A aplicação foi concebida para trabalhar com estruturas de planilhas utilizadas e com arquivos provenientes do sistema patrimonial de origem.

O SilvIA atua como ferramenta complementar de apoio ao inventário.

## Tecnologias

### Aplicação atual

| Tecnologia | Finalidade |
| --- | --- |
| HTML5 | Estrutura da interface. |
| CSS3 | Estilização, responsividade e organização visual. |
| JavaScript | Regras de negócio, processamento de dados e interatividade. |
| PWA | Acesso à aplicação web em diferentes dispositivos. |
| GitHub Pages | Hospedagem da interface web. |
| XLSX / CSV | Intercâmbio de dados por arquivos, conforme os formatos suportados pela versão. |

### Arquitetura em evolução

| Tecnologia | Finalidade prevista |
| --- | --- |
| Node.js | Ambiente de execução do backend. |
| Express.js | Implementação da API e dos serviços do sistema. |
| PostgreSQL | Armazenamento estruturado e centralizado dos dados. |
| JSON | Intercâmbio de informações entre frontend e backend. |
| HTTPS | Proteção dos dados em trânsito. |

## Arquitetura atual

```mermaid
flowchart LR
    A[APE / Planilhas] -->|Importação| B[SilvIA - PWA]
    C[Inventariante] <-->|Conferência| B
    B <-->|Persistência local| D[Navegador]
    B -->|Exportação| E[Relatórios e arquivos]
```

Na versão operacional baseada em planilhas, o processamento dos dados de inventário ocorre localmente no navegador. A hospedagem da interface não implica, por si só, o armazenamento centralizado dos registros patrimoniais.

## Arquitetura planejada

```mermaid
flowchart TD
    A[Inventariantes] --> B[Frontend - PWA]
    G[Gestores] --> B
    B <-->|API / JSON / HTTPS| C[Backend - Node.js e Express]
    C <--> D[(PostgreSQL)]
    C <--> E[Armazenamento privado de arquivos]
    C --> F[Autenticação, permissões e auditoria]
```

A evolução para uma arquitetura centralizada busca integrar as atividades de execução, acompanhamento, validação e consolidação dos inventários em um único ambiente.

## Roadmap de desenvolvimento

- [ ] Consolidar a arquitetura de backend e banco de dados.
- [ ] Implementar e homologar autenticação e controle de acesso por perfil.
- [ ] Estruturar campanhas de inventário e distribuição de tarefas por centro de custo.
- [ ] Centralizar o armazenamento e a sincronização dos registros.
- [ ] Implementar mecanismos de versionamento, histórico e auditoria.
- [ ] Integrar a consulta ao cadastro patrimonial geral para bens fora da lista.
- [ ] Estruturar o fluxo de validação e diligências complementares.
- [ ] Desenvolver painéis gerenciais e indicadores consolidados.
- [ ] Aprimorar a compatibilidade e a estabilidade da leitura em dispositivos móveis.
- [ ] Homologar a solução em ambiente institucional.

O roadmap representa objetivos de evolução e homologação, incluindo recursos que podem já possuir implementações experimentais.

## Segurança e privacidade

A versão baseada em planilhas foi concebida para evitar o envio dos registros de inventário a servidores externos durante o fluxo operacional local.

Para a futura operação centralizada, estão previstas medidas como:

- Autenticação e autorização por perfil de usuário e centro de custo.
- Validação de permissões no servidor.
- Comunicação criptografada.
- Armazenamento privado de documentos e fotografias.
- Registro de operações e trilhas de auditoria.
- Rotinas de backup e recuperação de dados.

Dados patrimoniais reais, credenciais, fotografias e documentos internos não devem ser publicados no repositório público. 
## Status do projeto

**Em desenvolvimento contínuo.**

O SilvIA possui uma aplicação operacional para apoio às atividades de inventário patrimonial. A ampliação de suas funcionalidades, a consolidação da arquitetura centralizada e a eventual implantação institucional dependem de desenvolvimento, testes e homologação.

## Autoria

**Wagner Amengual**  
Técnico em Logística

Projeto desenvolvido a partir das necessidades identificadas nas atividades de inventário patrimonial.

---

*SilvIA — Tecnologia aplicada à modernização dos processos de inventário patrimonial.*
