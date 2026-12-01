# App de Organização de Finanças Pessoais com Vibe Coding

## O que é Vibe Coding

**Vibe Coding** é uma forma leve e criativa de desenvolver com IA, baseada em **conversas naturais e bem estruturadas**. Você não precisa escrever código linha por linha. Em vez disso, aprende a **guiar a IA** descrevendo suas ideias de forma clara, com **intenção e contexto**. Em outras palavras:


<details>

<summary> <strong>PRD (Product Requirements Document)</strong> Refinado pelo Copilot Microsoft utilizado no Lovable</summary>

```
Crie um aplicativo moderno de Organização de Finanças Pessoais com Inteligência Artificial Conversacional chamado "Agente Financeiro".

VISÃO DO PRODUTO

O aplicativo deve permitir que o usuário controle toda sua vida financeira através de conversas naturais, sem depender de formulários complexos, planilhas ou processos manuais.

A Inteligência Artificial deve atuar como um consultor financeiro pessoal, entendendo mensagens em linguagem natural e transformando-as automaticamente em registros financeiros, metas, análises e recomendações.

O foco do produto é simplicidade, educação financeira, experiência amigável e geração de hábitos financeiros saudáveis.

PÚBLICO-ALVO

Pessoas entre 18 e 50 anos que desejam organizar suas finanças de forma simples.

Perfis principais:
- Iniciantes em educação financeira.
- Pessoas que nunca utilizaram aplicativos financeiros.
- Pessoas com dificuldade para controlar gastos.
- Trabalhadores CLT.
- Autônomos.
- Motoristas de aplicativo.
- Universitários.
- Pequenos empreendedores.

OBJETIVOS DO PRODUTO

Permitir que o usuário:
- Registre gastos e receitas apenas conversando.
- Entenda para onde seu dinheiro está indo.
- Crie metas financeiras facilmente.
- Receba recomendações para economizar.
- Acompanhe sua evolução financeira.
- Aprenda educação financeira dentro da própria plataforma.

FUNCIONALIDADES PRINCIPAIS

1. CHAT FINANCEIRO INTELIGENTE

A tela principal deve ser um chat semelhante ao WhatsApp, ChatGPT ou Copilot.

Exemplos de mensagens do usuário:

"Gastei R$ 35 com almoço."

"Recebi R$ 3.000 de salário."

"Paguei R$ 120 de internet."

"Quero juntar dinheiro para comprar um notebook."

A IA deve interpretar automaticamente:
- Valor.
- Tipo da transação.
- Categoria.
- Data.
- Objetivo citado.
- Contexto da conversa.

Após identificar a informação, a IA deve confirmar a operação ao usuário.

2. REGISTRO AUTOMÁTICO DE TRANSAÇÕES

A IA deve criar automaticamente:

Receitas:
- Salário.
- Freelance.
- Investimentos.
- Rendas extras.

Despesas:
- Alimentação.
- Transporte.
- Moradia.
- Saúde.
- Educação.
- Lazer.
- Assinaturas.
- Compras.
- Outros.

Cada transação deve conter:
- ID.
- Título.
- Categoria.
- Valor.
- Data.
- Observação.
- Tipo (receita/despesa).

3. CLASSIFICAÇÃO INTELIGENTE

A IA deve identificar automaticamente a categoria da transação.

Exemplos:

"Gastei R$ 50 no Uber"
Categoria: Transporte

"Comprei remédios por R$ 70"
Categoria: Saúde

"Assinei a Netflix"
Categoria: Assinaturas

Permitir correção manual pelo usuário.

A IA deve aprender com as correções futuras.

4. DASHBOARD FINANCEIRO

Criar um painel moderno com gráficos e indicadores.

Indicadores:

- Saldo atual.
- Total de receitas.
- Total de despesas.
- Economia acumulada.
- Taxa de economia.
- Quantidade de transações.
- Categoria com maior gasto.
- Evolução financeira mensal.

Adicionar:

- Gráfico de pizza por categoria.
- Gráfico de barras mensal.
- Tendência financeira.
- Resumo automático gerado pela IA.

5. PAINEL DE SAÚDE FINANCEIRA

Criar um score financeiro de 0 a 100.

Critérios:

- Controle de gastos.
- Frequência de registro.
- Percentual poupado.
- Cumprimento de metas.
- Nível de endividamento.

Exibir:

Verde = situação saudável.

Amarelo = atenção.

Vermelho = situação crítica.

Exibir recomendações automáticas para melhorar a pontuação.

6. METAS FINANCEIRAS

Permitir criação manual e automática.

Exemplo:

Usuário:
"Quero comprar um notebook de R$ 5.000 em 10 meses."

A IA deve criar automaticamente:

- Nome da meta.
- Valor total.
- Prazo.
- Valor mensal necessário.
- Data prevista de conclusão.

Cada meta deve possuir:

- Nome.
- Descrição.
- Valor desejado.
- Valor acumulado.
- Percentual atingido.
- Prazo.
- Status.

7. PROGRESSO VISUAL DAS METAS

Exibir:

- Barra de progresso individual.
- Barra de progresso geral.
- Percentual concluído.
- Valor faltante.
- Tempo restante.

Exemplo:

Meta Notebook
80% concluída

Meta Reserva de Emergência
45% concluída

Progresso Geral
62% concluído

O progresso deve atualizar automaticamente conforme novas receitas ou aportes forem registrados.

8. AGENTE FINANCEIRO IA

A IA deve atuar como consultor financeiro pessoal.

Analisar constantemente os dados financeiros.

Gerar alertas como:

"Você gastou 22% mais em alimentação este mês."

"Existe oportunidade de economizar R$ 180 reduzindo gastos recorrentes."

"Sua meta de reserva de emergência está atrasada."

"Seu padrão de gastos indica aumento de despesas nos finais de semana."

Criar uma seção chamada "Insights da IA".

9. RELATÓRIOS INTELIGENTES

Permitir visualização:

- Diário.
- Semanal.
- Mensal.
- Trimestral.
- Anual.

Relatórios por:

- Categoria.
- Tipo.
- Meta.
- Período.

Gerar resumos automáticos com IA.

10. CENTRAL DE EDUCAÇÃO FINANCEIRA

Criar menu específico chamado:

"Aprender"

Dentro deste menu criar:

Glossário Financeiro

Termos:
- CDI
- SELIC
- IPCA
- Reserva de Emergência
- Tesouro Direto
- Ações
- Fundos Imobiliários
- Juros Compostos
- Inflação
- Liquidez
- Diversificação

Cada termo deve conter:
- Conceito.
- Explicação simplificada.
- Exemplo prático.
- Links externos para aprofundamento.

11. E-LEARNING

Criar uma trilha de aprendizagem.

Módulo 1
Introdução à Educação Financeira

Módulo 2
Controle de Gastos

Módulo 3
Planejamento Financeiro

Módulo 4
Reserva de Emergência

Módulo 5
Investimentos para Iniciantes

Módulo 6
Liberdade Financeira

Cada módulo deve possuir:
- Conteúdo.
- Objetivos.
- Quiz.
- Progresso.
- Certificado interno.

12. BIBLIOTECA DE CONHECIMENTO

Toda vez que o usuário fizer perguntas sobre finanças, salvar automaticamente:

- Pergunta.
- Resposta fornecida pela IA.
- Data.
- Categoria.

Criar uma área chamada:

"Meu Conhecimento"

Permitir:
- Pesquisa.
- Favoritos.
- Histórico.
- Categorias.

13. LINKS DE APROFUNDAMENTO

Sempre que a IA explicar um conceito financeiro, mostrar:

- Artigos recomendados.
- Vídeos.
- Cursos.
- Leituras relacionadas.

TELAS DO SISTEMA

1. Onboarding
2. Chat Principal
3. Dashboard
4. Transações
5. Metas
6. Saúde Financeira
7. Relatórios
8. Aprender
9. Biblioteca de Conhecimento
10. Perfil

MENU DE NAVEGAÇÃO

- Início
- Chat
- Dashboard
- Transações
- Metas
- Saúde Financeira
- Relatórios
- Aprender
- Meu Conhecimento
- Perfil

REQUISITOS DE UX

- Interface extremamente simples.
- Design moderno.
- Mobile First.
- Responsiva para desktop.
- Modo claro e modo escuro.
- Linguagem amigável e educativa.
- Experiência semelhante aos aplicativos modernos de IA.

REQUISITOS TÉCNICOS

Frontend:
- Next.js
- React
- TypeScript
- Tailwind CSS
- Shadcn UI

Backend:
- Node.js
- API REST

Banco:
- PostgreSQL

Autenticação:
- Login por Google.
- Login por e-mail.

IA:
- Integração com OpenAI ou Azure OpenAI.

REQUISITOS NÃO FUNCIONAIS

- Tempo de resposta inferior a 3 segundos.
- Dados seguros.
- Compatível com LGPD.
- Criptografia de informações sensíveis.
- Sistema preparado para múltiplos usuários.

MÉTRICAS DE SUCESSO

- Quantidade de transações registradas.
- Metas criadas.
- Metas concluídas.
- Frequência de uso.
- Precisão da categorização.
- Consumo dos conteúdos educacionais.
- Evolução do score financeiro.

DIFERENCIAL PRINCIPAL

O aplicativo deve ser construído com IA como protagonista da experiência. O usuário deve conseguir controlar praticamente toda sua vida financeira através de uma conversa natural, recebendo orientação personalizada, educação financeira contínua e acompanhamento inteligente de metas e hábitos financeiros.
```

</details>


<details>
  
<summary><strong> Perguntas durante processo de criação do Lovable</strong></summary>
<p>
<img width="793" height="321" alt="image" src="https://github.com/user-attachments/assets/ba2dc1e5-6108-43ee-8d4f-cd744fc2e028" />
</p>

<p>
<img width="771" height="348" alt="image" src="https://github.com/user-attachments/assets/f6b8924e-da67-4341-8ce4-f1c9c4a49326" />
</p>

</details>


<details>
<summary><strong> Resultado Lovable - App</strong></summary>

<p>
<strong>Modo Escuro</strong>
</p>

<p>
<img width="843" height="920" alt="image" src="https://github.com/user-attachments/assets/2cfb7267-2e63-4f80-b732-44c0d9073e3f" />
</p>

<p>
<strong> Modo Claro</strong>
</p>

<p>
<img width="817" height="917" alt="image" src="https://github.com/user-attachments/assets/cd69d4a3-2a65-4723-9f6c-ba32d1a12b72" />
</p>

</details>


<details>

<summary><strong> Glossário</strong></summary>

<p>
<img width="813" height="915" alt="image" src="https://github.com/user-attachments/assets/5724f0e4-bc83-4ba4-b362-b05a2beb5c2b" />
</p>

<p>
<img width="609" height="620" alt="image" src="https://github.com/user-attachments/assets/b62686f0-45dd-4b51-a8a7-5c3135e0f579" />
</p>

</details>


<details>

<summary><strong> Observações</strong></summary>

<p>
O Copilot ampliou bem o PRD (Product Requirements Document) e o Lovable possuí uma limitação gratuita de crédito muito enxuta.
</p>

<p>
Quanto mais detalhado o contexto melhor, mas tem de se atentar com os limites de créditos disponíveis ao utilizar as IAs.
</p>

<p>
<img width="778" height="308" alt="image" src="https://github.com/user-attachments/assets/f21e072e-2568-42b2-975d-b931a3c973d1" />
</p>

</details>
