"[Conventional Commits]" é uma convenção para escrever mensagens de commit de forma padronizada, tornando-as claras, concisas e fáceis de entender para todos os membros da equipe.

A convenção define uma estrutura específica para as mensagens, incluindo informações sobre o tipo de alteração, um título claro e descritivo e, opcionalmente, uma descrição detalhada. Além disso, existem regras para uso de letra maiúscula, minúscula, emojis e outros elementos.

O objetivo é garantir mensagens de commit claras e fáceis de compreender, manter o histórico do projeto organizado e facilitar o rastreamento de alterações no código ao longo do tempo.

## Estrutura do Commit
A estruturação da mensagem de commit deve seguir este padrão:

```
<tipo>[escopo opcional]: <descrição>
```

## Tipos
Os tipos para comunicar a intenção ao usuário da biblioteca são:

- **fix**: Um tipo de commit de correção que resolve um problema no código-base.
- **feat**: Um tipo de commit que inclui novo recurso na base de código.
- **chore**: um tipo de commit que inclui manutenção e tarefas internas do projeto.
- **docs**: um tipo de commit que faz melhorias/atualizações na documentação.
- **style**: Um tipo de commit que melhora a formatação e estilo do código-base, sem afetar sua funcionalidade.
- **refactor**: Um tipo de commit que realiza mudanças na estrutura interna do código-base, sem mudar sua funcionalidade externa.
- **perf**: Um tipo de commit que melhora a performance do código-base, sem afetar sua funcionalidade.
- **test**: Um tipo de commit que adiciona ou melhora os testes para o código-base.

## Escopos Opcionais
Os possíveis escopos podem ser:
* **Módulos**: Tarefas relacionadas aos módulos afetados pelo envio do commit.
* **Front-end**: Tarefas relacionadas ao front-end, como o desenvolvimento de interfaces do usuário.
* **Back-end**: Tarefas relacionadas ao back-end, como o desenvolvimento de serviços e APIs.
* **Database**: Tarefas relacionadas ao banco de dados, como a criação de tabelas e scripts de migração.
* **Infraestrutura**: Tarefas que envolvem configuração, manutenção e monitoramento de componentes básicos de uma aplicação.
* **Middleware**: Camada intermediária que conecta o front-end com o back-end, gerenciando requisições e respostas.
* **Segurança**: Tarefas relacionadas à garantia da proteção de dados e sistemas.
* **Internacionalização (i18n) e localização (L10n)**: tarefas relacionadas à adaptação de software para diversos idiomas e regiões.
* **Performance**: Tarefas relacionadas a melhoria da performance, escalabilidade e disponibilidade do sistema.

## Descrição
A [Conventional Commits] especifica a descrição de um commit de maneira bem detalhada, para garantir a clareza, padronização e rastreabilidade dos commits em um projeto. A descrição de um commit deve seguir a seguinte estrutura:
```
<descrição curta>
<descrição longa opcional>
<referencias opcionais>
```
- **descrição curta** é a descrição resumida da mudança. Deve ser uma frase completa e clara, que não termine com ponto final.

- **descrição longa opcional** é uma descrição mais detalhada da mudança, caso necessário. Deve estar separada da descrição curta por uma linha em branco.

- **referencias opcionais** são referências a problemas, issues ou pull requests relacionados à mudança. Devem estar separadas da descrição longa por uma linha em branco.

## Exemplos
Commit do tipo **recurso** utilizando **escopo**:

`feat[Importador]: adiciona novo projeto ao FuturaLab`

Commit do tipo **documentação** utilizando **escopo**:

`docs[github.com/h4mn]: documenta o padrão de commit utilizado nos projetos`

## Referência
- Especificação de **Conventional Commits** v1.0.0-beta.4: [https://www.conventionalcommits.org/pt-br/v1.0.0-beta.4/#resumo](https://www.conventionalcommits.org/pt-br/v1.0.0-beta.4/#resumo)
- Semantic Versioning 2.0.0: [https://semver.org/](https://semver.org/)
- Guia de Contribuição do Angular: [https://github.com/angular/angular/blob/68a6a07/CONTRIBUTING.md#commit](https://github.com/angular/angular/blob/68a6a07/CONTRIBUTING.md#commit)

[Conventional Commits]: https://www.conventionalcommits.org/pt-br/v1.0.0-beta.4/#resumo