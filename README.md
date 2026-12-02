# MJ Educação — pré-inscrição nos cursos

Página pública do QR do panfleto da formatura:

**https://avivozes-web.github.io/mj-educacao-cursos/**

Cada botão abre o grupo de WhatsApp de pré-inscritos do curso escolhido (Teologia, Missões Avançadas ou FIMC). Sem mensagem pronta: o convite abre direto no grupo.

## Como atualizar os links dos grupos

1. Abra o arquivo `index.html`.
2. Localize o bloco `const LINKS` (perto do final do arquivo).
3. Cole o link de convite de cada grupo entre as aspas:

```js
const LINKS = {
  teologia: 'https://chat.whatsapp.com/...',
  missiologia: 'https://chat.whatsapp.com/...',
  fimc: 'https://chat.whatsapp.com/...'
};
```

4. Salve, faça o commit e o push para a branch `main`.

O endereço da página não muda. O QR impresso no panfleto continua válido. Se um campo ficar vazio, o botão aparece como **Em breve**.

GitHub Pages publica a pasta raiz da branch `main`.
