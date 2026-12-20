# SAM FINANÇAS CONTROLE 2.1.1 | Liquid Glass 2.0

Atualização do código-fonte original salvo da versão 2.1, para o mesmo painel web/PWA. Não é um novo site nem um APK. O ZIP não contém cadastros fictícios: a prévia HTML de demonstração é distribuída separadamente e não deve entrar no deploy.

## Antes de publicar
1. Preserve o repositório atual e crie um backup dos dados do Firestore. Caso o exportador do painel antigo não funcione, use o backup oficial do projeto. Não importe uma base vazia. Guarde o backup em local privado.
2. Confira o código hoje em produção no GitHub **sampowergamer/sam-financeiro2.0**. O arquivo-base recuperado foi o ZIP 2.1 da Biblioteca (22/11/2026); se houver mudanças posteriores publicadas, mescle-as antes da substituição.
3. O `firebase-config.js` incluído é idêntico ao original, projeto `samfinanceiro02-5e492`. Se a configuração publicada foi alterada posteriormente, preserve as credenciais Web corretas já usadas pelo site. Nunca copie chaves privadas de contas de serviço.
4. Compare as regras atuais de Firestore com `firestore.rules` (inalterado desde a versão 2.1). Elas permitem acesso autenticado somente abaixo do UID respectivo. O histórico `audit` precisa permitir criação pelo dono para as gravações atômicas. Se necessário, mescle e publique as regras, sem abrir o banco e sem apagar regras de outros sistemas.
5. As novas imagens usam JPEG compactado dentro do documento privado existente, portanto não exigem habilitar o Storage nem contratar plano. Imagens antigas com URL HTTPS ainda são suportadas; sua disponibilidade depende da origem. Não coloque fotos com números completos, CVV, validade ou dados pessoais desnecessários.
6. Extraia o ZIP e envie o conteúdo para a raiz do repositório existente. Mantenha os arquivos do ambiente e alterações posteriores. A Netlify deve usar o mesmo site, comando de build vazio e diretório de publicação `.`.
7. Publique primeiro uma prévia de deploy, se disponível; só promova após confirmar login, dados e as regras. URL existente prevista: https://samfinanceiro.netlify.app/. Depois da publicação, recarregue sem cache e reabra a PWA.

## Teste obrigatório com a conta original
- Entre com seu e-mail existente e confira se os registros anteriores aparecem.
- O estado no topo deve confirmar sincronização. Qualquer falha de leitura mostra o módulo e código do erro, em vez de apenas esconder registros.
- Crie um cadastro fictício em cada categoria, consulte, edite e recarregue o navegador. Confira que os dados persistem. Exclua somente registros de teste que não estejam relacionados a outras movimentações.
- Cadastre uma carteira offshore USD e confira seu saldo separado do BRL. Carregue uma imagem de teste de cartão e de veículo.
- Confira os lançamentos, dívidas, pagamentos vinculados, exportações e filtros existentes.
- Verifique a versão 2.1.1 no menu. Em Configurações > Experiência visual, alterne o modo automático/econômico. Teste também em Android.
- Confirme que um segundo UID não consegue ler registros do primeiro.

## Modelo de dados preservado
`users/{uid}` e subcoleções `transactions`, `debts`, `cards`, `vehicles`, `accounts`, `entities`, `audit`. Não existe migração destrutiva, nem renomeação das coleções. Novos campos opcionais: `cpf` de entidade, `year`/ `image` de veículo e imagem compactada no campo `image` já usado pelo cartão. IDs, saldos digitais/em espécie, contas, moeda, lançamentos e pagamentos existentes continuam nas estruturas anteriores.

## Limitações
Interface e lógica foram verificadas em Chromium desktop e viewport de celular com dados sintéticos e backend em memória. Não houve acesso autenticado ao banco real nem publicação no GitHub/Netlify; confirme a versão implantada e as permissões antes de uso. Histórico atômico mantido: regra incorreta de auditoria impede a gravação, e agora o painel informa esse erro. O modo econômico desabilita movimentos e blur; não há garantia de FPS sem benchmark em aparelho real. Sem Open Finance, cotação cambial automática ou integração bancária. Os saldos de moeda estrangeira/cripto continuam separados do BRL.

Para retornar à versão anterior, reverta apenas os arquivos do deploy. Não restaure o banco sem analisar os novos registros e mudanças posteriores.
