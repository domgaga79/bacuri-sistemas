# Procedimento de sanitização histórica dos seis repositórios privados

Escopo: saldanha, sabor-da-casa, efemero, brabo-acai, acai, o-pao-caseiro.

## Antes da limpeza

- Confirmar autorização de publicação do código e dos recursos de terceiros.
- Inventariar branches, tags, forks, pull requests e releases.
- Criar clone espelho em armazenamento privado com permissões restritas e verificar com git fsck.
- Rotacionar credenciais reais de banco e SMTP em coordenação com a implantação; validar os serviços.
- Não colocar valores de segredos em tickets, commits, logs ou relatórios.

## Limpeza em cópia descartável

- Usar git-filter-repo em clone novo, com regras privadas de substituição construídas a partir da revisão das versões antigas.
- Preservar arquivos e commits não afetados sempre que possível.
- Revisar todas as refs, objetos e arquivos históricos; executar Gitleaks com redação e revisão manual independente.
- Comparar a árvore final com main original e executar testes de instalação com bancos fictícios.
- Não enviar o espelho original a um repositório público.

## Aplicação remota

Somente após aprovação explícita da operação de reescrita: registrar os SHAs esperados, coordenar colaboradores, atualizar refs com proteção contra concorrência e verificar o resultado. Avaliar refs de pull requests, caches e objetos antigos com o suporte GitHub quando necessário. Não presumir que force push apaga objetos antigos.

## Liberação

Publicar somente após rotação confirmada, revisão de dados pessoais e licenças, validação funcional e confirmação de que o histórico acessível não contém segredos. Atualizar o catálogo central.

Estado: procedimento preparado; backup, rotação, reescrita e publicação não executados.
