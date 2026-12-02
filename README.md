# Placar da Matrix

Site de votação entre amigos, publicado no Codex Sites. O placar soma um ponto por voto e mostra a evolução até 1º de dezembro de 2027.

## Como funciona

- O voto exige login com ChatGPT e é limitado a um por conta por dia.
- Cada voto novo pede um motivo. Os motivos, a pessoa votada e a data são públicos.
- O nome e o e-mail do votante ficam disponíveis somente na rota `/admin`, protegida pelo login da conta administradora. Eles não são enviados pela API pública.
- Os votos anteriores à identificação permanecem no placar. Alguns não têm nome ou e-mail salvos.
- Em 1º de dezembro de 2026, a pontuação de Pedro recebeu um ajuste de −2 pontos para voltar a 15, sem excluir os dois votos registrados. O ajuste está em `score_adjustments`.
- Em 2 de dezembro de 2026, houve outro ajuste de −1 ponto no Pedro para voltar a 15. O motivo do voto correspondente foi apagado, mas o registro do voto foi mantido para preservar o limite diário.

## Código

`worker.js` é o Cloudflare Worker que serve as páginas e a API. A configuração do Sites está em `.openai/hosting.json`. O banco usa o binding D1 `DB`. A variável de ambiente secreta `ADMIN_EMAIL` define qual conta pode acessar `/admin`; configure-a no Sites antes de publicar.

A origem usada pelo Sites é separada deste repositório público. Para gerar o pacote de implantação, copie `worker.js` para `dist/server/index.js` e inclua esse arquivo e `.openai/hosting.json` no arquivo tar enviado ao Sites.
