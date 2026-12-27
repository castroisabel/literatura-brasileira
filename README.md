# Clube de Literatura Brasileira

Cronograma de leitura do nosso clube: 43 livros da literatura brasileira, do Romantismo ao Pós-Modernismo, de outubro de 2026 a março de 2030.

**🔗 Acesse:** https://castroisabel.github.io/literatura-brasileira/

## O que tem na página

- **Lista de livros** organizada por movimento literário. Para cada livro, ela mostra o período de leitura e a data do encontro.
- **Sinopse e número aproximado de páginas**, que aparecem ao clicar no título. As sinopses não têm spoilers.
- **Calendário** com o período de leitura de cada livro e os dias de encontro. Clicar num dia abre o livro correspondente.
- **Outras leituras**: uma aba com recomendações fora do cronograma, sem data de encontro.
- **Progresso do clube**: os livros já lidos aparecem riscados com ✕.

## Como os prazos são calculados

O prazo de cada livro depende do número de páginas:

| Páginas | Prazo |
|---|---|
| até 200 | 3 semanas |
| até 400 | 1 mês |
| até 600 | 6 semanas |
| mais de 600 | 2 meses |

Os encontros costumam ser aos **sábados**: a data final vai para o sábado mais próximo do prazo, até 3 dias antes ou depois. Cada livro começa no dia do encontro do livro anterior, e as datas se recalculam sozinhas. Elas são aproximadas, porque o número de páginas varia conforme a edição.

## Como atualizar

Tudo fica na lista `BOOKS`, dentro de [`index.html`](index.html). Cada livro é uma linha como esta:

```js
{ mov: "Romantismo", title: "Iracema", author: "José de Alencar", year: 1865, pages: 130, ... }
```

| Para… | Faça |
|---|---|
| Marcar um livro como lido | Acrescente `read: true` |
| Fixar a data de um encontro | Acrescente `meet: "AAAA-MM-DD"`, por exemplo `meet: "2026-12-19"` |
| Mudar a ordem de leitura | Mova a linha do livro dentro da lista |
| Recomendar um livro fora do cronograma | Acrescente o livro na lista `EXTRAS` |
| Corrigir o número de páginas | Altere `pages`. O prazo e as datas seguintes se ajustam sozinhos |

Para os livros já lidos, as datas reais ficam em `READ_PERIODS`, no começo do script. Depois de salvar e enviar a alteração para o GitHub, o site se atualiza em um ou dois minutos.

## Arquivos

- `index.html`: a página inteira, com o HTML, o estilo e os dados dos livros
- `cover.jpg`: a capa do clube, um retrato de Machado de Assis

---

Feito por Isabel Castro.
