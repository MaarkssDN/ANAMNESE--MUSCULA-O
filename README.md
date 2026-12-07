# Anamnese de Musculação — Formulário passo a passo

Formulário em uma única página HTML, sem servidor e sem custo.

## Como usar

Abra o site publicado no GitHub Pages e preencha passo a passo:

1. Dados pessoais
2. Objetivos
3. Saúde (PAR-Q, doenças, medicamentos, lesões e dor)
4. Hábitos de vida
5. Medidas (com IMC automático)
6. Experiência com musculação
7. Frequência e rotina (dias, horário, duração, divisão)
8. Último treino completo — Pernas
9. Último treino completo — Superiores
10. Core + resumo do treino
11. Preferências e consentimento
12. Revisão e envio

## Como o profissional visualiza as respostas

O site é estático (GitHub Pages), sem banco de dados. Por isso o envio é feito pela própria pessoa que preenche, de 3 jeitos — todos dentro da página final:

1. **Link compartilhável (recomendado)** — gera um link com todas as respostas codificadas na URL (`#a=...`). Quem abrir o link vê a anamnese completa em modo somente leitura, pronta para imprimir.
2. **WhatsApp** — envia um resumo direto no WhatsApp do profissional (se o número for informado na última tela, vai direto para ele).
3. **Arquivo .JSON** — baixa as respostas completas para guardar ou mandar por e-mail.

Também há o **painel neste aparelho**: as anamneses salvas ficam no `localStorage` do navegador de quem preencheu, com link de visualização para cada uma.

## Arquivos

- `index.html` — o formulário completo (único arquivo, funciona offline depois de aberto)
- `README.md` — este arquivo

## Privacidade

Nenhum dado é enviado para um servidor. Os dados ficam no aparelho de quem preenche até a pessoa decidir compartilhar o link, o resumo ou o arquivo.
