---
name: github-pr-thread-replies
description: Analise e responda threads de revisão de Pull Requests no GitHub com gh, propondo correções antes de publicar. Use para tratar comentários de code review em threads; não use para criar ou revisar um PR sem uma thread em escopo.
---

# GitHub PR Thread Replies

Trate as threads de revisão do PR como um ciclo de análise, proposta, correção e retorno. Antes de alterar código, fazer commit ou push, responder ou resolver threads, apresente o plano e aguarde aprovação explícita, salvo autorização já dada pela pessoa usuária. A aprovação não amplia o escopo das ações autorizadas.

Use `gh` com a autenticação existente e respeite as permissões do ambiente; não leia nem exponha credenciais. Identifique o repositório, host e número do PR sem ambiguidade; peça-os se não puder inferi-los. Em GitHub Enterprise, direcione as chamadas `gh` ao host correto. Consulte o PR e seu patch com `gh pr view` e `gh pr diff`, especificando o repositório e o número do PR.

## Analisar as threads

Use `gh api graphql` para consultar `repository(owner:, name:) { pullRequest(number:) { reviewThreads(...) } }`. Para cada thread, obtenha `id`, `isResolved`, `isOutdated`, `path`, `line`, `originalLine`, `diffSide` e `comments` com `id`, `body`, `author { login }`, `url` e `pageInfo`. Consulte todas as páginas de `reviewThreads` e, independentemente, todas as páginas de `comments` de cada thread; `--paginate` não pagina automaticamente conexões aninhadas. Confirme que não há erros GraphQL nem páginas faltantes antes de concluir a análise. A documentação de [GraphQL para pull requests](https://docs.github.com/en/graphql/reference/pulls) e o [manual de gh api](https://cli.github.com/manual/gh_api) detalham os campos e a paginação.

Concentre-se nas threads não resolvidas, salvo pedido diferente. Comentários gerais do PR são distintos de threads de revisão e não devem ser tratados como se tivessem o mesmo identificador ou estado de resolução. Examine o patch, o código e todas as respostas de cada thread; considere que uma thread desatualizada pode apontar para uma linha antiga. Verifique tecnicamente cada sugestão, sem presumir que procede. Guarde o ID GraphQL completo da thread, distinto dos IDs dos comentários.

## Plano e execução

Apresente uma linha por thread, mesmo quando uma correção atender a várias, com ID ou link, resumo, diagnóstico e proposta. Indique se pretende corrigir, responder e resolver ou justificar e manter aberta; exponha dúvidas materiais e peça esclarecimento antes de escolher comportamento incerto. Prepare as alterações e verificações que já estiverem autorizadas antes de solicitar aprovação para uma ação externa pendente. Não exija nova aprovação para uma ação já autorizada.

Implemente e valide as correções autorizadas, seguindo as convenções e instruções do projeto. Quando houver correção, faça commit e push autorizados antes de responder, e associe cada thread ao hash correspondente. Se uma etapa falhar, não afirme que ela foi concluída nem resolva a thread.

## Responder e confirmar

Use a mutação GraphQL `addPullRequestReviewThreadReply` via `gh api graphql`, passando o ID da thread e o texto como variáveis, sem interpolá-los no texto da consulta:

```bash
gh api graphql -f query='mutation($thread: ID!, $body: String!) {
  addPullRequestReviewThreadReply(input: {pullRequestReviewThreadId: $thread, body: $body}) {
    comment { id url body }
  }
}' -f thread="$thread_id" -f body="$reply_body"
```

Para uma correção enviada, mencione o hash e resuma a solução; para uma sugestão que não procede, explique o motivo técnico. Mantenha o idioma e o tom da conversa, salvo orientação contrária. Não use `gh pr comment` para responder: ele cria um comentário geral no PR.

Reconsulte a thread e confirme que a resposta foi publicada no lugar correto. Depois de confirmar correção, commit, push e resposta, resolva a thread autorizada com `resolveReviewThread`, usando o mesmo ID:

```bash
gh api graphql -f query='mutation($thread: ID!) {
  resolveReviewThread(input: {threadId: $thread}) {
    thread { id isResolved }
  }
}' -f thread="$thread_id"
```

Reconsulte o estado e confirme `isResolved`. Se uma publicação ou resolução falhar ou seu resultado for incerto, pare e verifique o estado antes de qualquer nova tentativa; não repita automaticamente uma mutação. Mantenha abertas as threads cuja correção ou resposta falhou e as que receberam apenas uma justificativa, salvo orientação explícita. Informe respostas, resoluções, hashes e threads mantidas abertas.
