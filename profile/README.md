## IA para Pesquisa

Letramento sobre o uso de inteligência artificial no contexto acadêmico.

A pergunta que organiza tudo aqui não é se um modelo de linguagem ajuda na
pesquisa — ajuda. É **o que, exatamente, você ainda precisa conferir depois que
ele responde**, e qual o tamanho do erro quando ninguém confere. Cada coisa
publicada nesta organização responde a alguma parte disso, com dado de bancada
e número medido, não com lista de prompts.

### Ferramentas gratuitas

| | |
| --- | --- |
| **[Gerador de declaração de uso de IA](https://ia-para-pesquisa-academica.github.io/Gerador-de-declaracao-de-uso-de-IA/declaracao-ia/)** | Monta a declaração exigida pela Portaria CNPq nº 3.004/2026 (art. 4º) e pela Portaria CAPES nº 494/2026 (arts. 14 e 32), com cada atestado ancorado no dispositivo que o exige. Saída em texto, Markdown ou Word. |
| **[Livro — edição Starter](https://ia-para-pesquisa-academica.github.io/Ebook-Introducao-a-Pesquisa-Cientifica-Assistida-por-IA-Starter/)** | Quatro capítulos completos de *Introdução à Pesquisa Científica Assistida por IA*, de graça, em HTML. Capítulos inteiros, não resumos. |

### O gerador não envia nada a lugar nenhum

A ferramenta roda inteira no navegador. Sem servidor, sem cadastro, sem
analytics: o texto é montado na máquina de quem preenche e o arquivo é gerado
ali.

Isso é regra conferida por código, não promessa de página. Título do projeto,
orientação, agência e número de processo são conteúdo sob sigilo pelo art. 7º
da Portaria CNPq nº 3.004/2026 — então os arquivos do gerador não podem conter
`fetch`, `XMLHttpRequest`, `sendBeacon` nem `WebSocket`, nem para a própria
origem, e a publicação é bloqueada se algum aparecer.

### O livro

**Introdução à Pesquisa Científica Assistida por IA** — quatorze capítulos e
dois apêndices sobre o uso auditável de modelos de linguagem na pesquisa, da
busca bibliográfica à submissão de projeto, passando por bioestatística,
figuras, detecção de fraude e agentes de código.

Todo número impresso no livro é calculado em tempo de compilação, em R, a
partir dos dados que o texto discute: não há valor digitado à mão em nenhuma
tabela. Os quatro capítulos da Starter mostram, cada um, um erro que passa
despercebido — a concordância que parece análise, o ΔΔC_t que roda certo e dá o
número errado, e o eixo truncado que transforma 2,3× em 8×.

### Onde mais

- Instagram: [@ia_para_pesquisa](https://www.instagram.com/ia_para_pesquisa/)
- Mantido por [Frederico Schmitt Kremer](http://lattes.cnpq.br/6065261074656602),
  professor adjunto na UFPel, onde coordena o Programa de Pós-Graduação em
  Biotecnologia e é coordenador adjunto do Hub de Inovação em IA.
