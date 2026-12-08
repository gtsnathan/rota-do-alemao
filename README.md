# Rota do Alemão

App para aprender alemão do zero ao B1 em 20 semanas (cerca de 25 minutos por dia).

- **Iniciante (A1)**, **Intermediário (A2)** e **Avançado (B1)**: 18 lições com quase 250 palavras e frases, gramática explicada em português
- **Cartões** com revisão espaçada (o app decide quando cada palavra volta)
- **Treino** com múltipla escolha, áudio e escrita
- **Falar**: o Chrome reconhece sua voz em alemão e dá uma nota de pronúncia
- Áudio em alemão pela voz do próprio celular/PC
- O progresso fica salvo no navegador

## Como publicar (GitHub + Cloudflare)

1. No GitHub, crie um repositório novo chamado `rota-do-alemao`.
2. Envie estes arquivos mantendo as pastas:
   ```
   rota-do-alemao/
   ├── public/index.html
   ├── wrangler.jsonc
   └── README.md
   ```
3. No painel do Cloudflare: **Workers & Pages → Create → Import a repository**, escolha `rota-do-alemao`.
4. Deixe o comando de build vazio e o comando de deploy como `npx wrangler deploy`. Clique em **Deploy**.
5. O site vai ficar em `https://rota-do-alemao.SEU-USUARIO.workers.dev`.

Toda vez que você alterar algo no GitHub, o Cloudflare publica de novo sozinho.

## Dica

Para a fala funcionar, abra o site no **Chrome** e permita o microfone. Para ter uma voz alemã melhor no Android, instale o idioma alemão em Configurações → Sistema → Idiomas → Saída de texto para fala.
