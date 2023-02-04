## Convenção de Commits

"[Conventional Commits]" é uma convenção para escrever mensagens de commit de forma padronizada, tornando-as claras, concisas e fáceis de entender para todos os membros da equipe.

A convenção define uma estrutura específica para as mensagens, incluindo informações sobre o tipo de alteração, um título claro e descritivo e, opcionalmente, uma descrição detalhada. Além disso, existem regras para uso de letra maiúscula, minúscula, emojis e outros elementos.

O objetivo é garantir mensagens de commit claras e fáceis de compreender, manter o histórico do projeto organizado e facilitar o rastreamento de alterações no código ao longo do tempo.

A estruturação da mensagem de commit deve seguir este padrão:

```
<tipo>[escopo opcional]: <descrição>

[corpo opcional]

[rodapé opcional]
```

Os tipos para comunicar a intenção ao usuário da biblioteca são:

- fix: Um tipo de commit de correção que resolve um problema no código-base.
- feat: Um tipo de commit que inclui novo recurso na base de código.
- chore: um tipo de commit que inclui manutenção e tarefas internas do projeto.
- docs: um tipo de commit que faz melhorias/atualizações na documentação.
- style: Um tipo de commit que melhora a formatação e estilo do código-base, sem afetar sua funcionalidade.
- refactor: Um tipo de commit que realiza mudanças na estrutura interna do código-base, sem mudar sua funcionalidade externa.
- perf: Um tipo de commit que melhora a performance do código-base, sem afetar sua funcionalidade.
- test: Um tipo de commit que adiciona ou melhora os testes para o código-base.

Os possíveis escopos podem ser:

* Front-end: Tarefas relacionadas ao front-end, como o desenvolvimento de interfaces do usuário.
* Back-end: Tarefas relacionadas ao back-end, como o desenvolvimento de serviços e APIs.
* Database: Tarefas relacionadas ao banco de dados, como a criação de tabelas e scripts de migração.
* Infraestrutura: Tarefas que envolvem configuração, manutenção e monitoramento de componentes básicos de uma aplicação.
* UI: Não especificado.
* Middleware: Não especificado.
* Segurança: Não especificado.
* Rede: Não especificado.
* Integração com outras APIs: Não especificado.
* Autenticação e autorização: Não especificado.
* Gerenciamento de estado: Não especificado.
* Testes unitários e de integração: Não especificado.
* Documentação e guias de usuário: Não especificado.
* Recursos de acessibilidade: Não especificado.
* Internacionalização (i18n) e localização (L10n): Não especificado.
* Recursos de performance, escalabilidade e disponibilidade: Não especificado.

## Referência
- Especificação de **Conventional Commits** v1.0.0-beta.4: [https://www.conventionalcommits.org/pt-br/v1.0.0-beta.4/#resumo](https://www.conventionalcommits.org/pt-br/v1.0.0-beta.4/#resumo)

[Conventional Commits]: https://www.conventionalcommits.org/pt-br/v1.0.0-beta.4/#resumo