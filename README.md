# Fintech Aliança: tela de extrato

Tela de extrato da Fintech Aliança, feita com HTML e Tailwind CSS a partir do protótipo no Figma. Atividade da Fase 4 do curso de Análise e Desenvolvimento de Sistemas da FIAP.

## Como abrir

Abra o `index.html` com clique duplo. Não precisa de internet, servidor nem instalação: o CSS já está gerado em `css/styles.css` e as fontes estão em `fonts/`.

## Tecnologias

- HTML semântico
- Tailwind CSS v4 (pelo CLI)
- Fontes Montserrat e Iosevka Charon Mono, sob a licença SIL Open Font License (arquivos `OFL-*.txt` em `fonts/`)

## Estrutura

```
index.html       tela de extrato
src/input.css    entrada do Tailwind: fontes e paleta da Aliança
css/styles.css   CSS gerado pelo Tailwind (não editar à mão)
fonts/           fontes locais e licenças
images/          ícones em SVG
```

## Como gerar o CSS

Só é necessário para alterar o estilo. Requer Node.js.

```
npm install
npm run build
```

O comando fica observando os arquivos e gera o `css/styles.css` de novo a cada alteração.

## Responsividade

A tela se adapta ao celular, ao tablet e ao computador. No celular, o menu lateral vira uma barra no topo e a tabela rola para o lado.
