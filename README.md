### Olá, sou o Claus

Estudo Ciência da Computação na FIAP, em São Paulo, e gosto de aplicar IA em tarefas repetitivas que tomam o tempo.

Minha primeira automação com IA nasceu fora da faculdade, numa gráfica onde trabalhei. Todo dia eu coletava à mão os dados do sistema, e isso levava tempo demais. Com ajuda de IA, escrevi um script que já entregava esses dados tratados e organizados em planilha, o que economizou bastante o meu tempo.

### Em destaque: [Radar de Avaliações](https://github.com/ClausMoreira/radar-de-avaliacoes)

Quem vende em marketplace recebe milhares de avaliações em texto livre, e a nota em estrelas não diz qual problema está impactando e o que deve ser priorizado. O Radar lê essas avaliações, identifica o motivo de cada reclamação e mostra por onde começar.

- **Painel** com as três prioridades da loja: [abrir o app](https://radar-de-avaliacoes.streamlit.app)
- **Agente** que responde perguntas em português consultando os dados. O modelo não inventa números: cada um vem de uma consulta às ferramentas e passa por uma conferência automática
- **Automação no n8n**: cada avaliação nova é classificada e registrada. Se for crítica, vira um alerta com rascunho de resposta, que só é enviado depois de aprovação humana
- **API** com tela de teste: [experimentar](https://radar-de-avaliacoes.vercel.app)
- **Acerto medido** contra avaliações que rotulei à mão: 88,3% em validação às cegas e 76,7% só nas reclamações (o número mais honesto, porque elogio é fácil de acertar)

Os tropeços e as correções de rota estão no [APRENDIZADOS.md](https://github.com/ClausMoreira/radar-de-avaliacoes/blob/main/APRENDIZADOS.md).

**Stack:** Python · API do Gemini · Streamlit · n8n · Google Planilhas · v0 · Vercel

### Fora da tela

Nas horas vagas imprimo peças 3D e desenvolvo projetos com hardware embarcado :)

[LinkedIn](https://www.linkedin.com/in/claus-moreira-092b34429/)
