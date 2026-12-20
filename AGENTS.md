# Diretrizes do novo projeto

- Nome oficial do projeto: MinhaEBD.
- Base pública planejada: `/minhaebd/`.

- Não reutilizar código legado sem revisão arquitetural.
- Adicionar funcionalidades somente com testes relevantes.
- Não versionar secrets, dados pessoais ou bancos locais.
- Toda mutação multitenant deve validar o escopo da igreja.
- Definir arquitetura, linguagem e estrutura antes da primeira implementação.
- Deploy só será permitido após configuração explícita do novo ambiente.
