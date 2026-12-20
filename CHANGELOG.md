# SAM FINANÇAS CONTROLE 2.1.1 — Liquid Glass 2.0
**18/12/2026**

## Correção crítica da versão 2.1
- O renderizador chamava `renderAccounts()` sem que a função estivesse definida. A exceção interrompia a renderização antes de entidades, cartões, veículos e histórico. A função foi implementada; agora cada módulo tem tratamento de erro independente.
- Leitura em tempo real independente por coleção e configurações, com indicação de cache, sincronização, permissão negada e botão de reconexão. Uma falha de leitura não bloqueia os outros módulos.
- Identificação do documento Firestore usa seu ID real; a gravação e auditoria continuam em lote atômico. O banco não recebe nenhuma migração automática nem exclusão durante a atualização.

## Interface
- Identidade azul-escuro e turquesa mantida. Menu com seletor de vidro deslizante, reflexos, profundidade, transição de telas, gráficos animados e resposta ao atualizar valores.
- Layout responsivo: menu móvel, cards individuais, informações de cadastro, botões de edição e exclusão.
- Atalhos de cartões, veículos e entidades na visão geral; contas por moeda, carteiras offshore e cripto visíveis, com cadastro direto por categoria.
- Entidades Pessoa Física com campo CPF (opcional, mascarado na lista), CNPJ, holding e offshore, país e contas relacionadas.
- Cartões com arte selecionada, últimos quatro dígitos, limite, vencimento, entidade e dívidas vinculadas; não apresenta limite como saldo em dinheiro.
- Veículos com foto, ano, placa, consumo, preço de combustível e custos cadastrados no mês selecionado.
- Imagens novas são compactadas no próprio registro (JPEG menor que 190 KB de texto base64), sem nova dependência de Storage. URLs HTTPS anteriores e imagens já cadastradas são preservadas. Use somente arte pública para cartões, sem número completo/CVV/validade.
- Preferência local inteligente/econômica e respeito à redução de movimento do sistema operacional.

## Verificação
- Sintaxe JavaScript validada; testes Chromium com backend simulado, não conectado ao Firebase real.
- Testes de cadastro/edição de entidades, offshore, cartões (seleção, persistência no backend de testes e remoção de imagem), veículos, navegação em desktop e mobile, carregamento, aviso de erro de permissão e reconexão.
- Produção: ainda exige comparar o código atualmente publicado, verificar regras e realizar teste autenticado depois do deploy.
