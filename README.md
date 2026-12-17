<p align="center"><picture><source media="(max-width: 600px)" srcset="assets/banner-celular.svg" /><img src="assets/banner.svg" width="960" alt="Oi, eu sou o Claus! Espaço em pixel art, com uma nebulosa suave, lua, planetas e o Broto flutuando num capacete de astronauta ao lado do notebook." /></picture></p>

<p align="center">
<a href="#projetos-em-destaque"><img src="assets/botoes/projeto.svg" width="123" height="44" alt="Projetos em destaque" /></a>
<a href="#tecnologia-e-ferramentas"><img src="assets/botoes/tecnologias.svg" width="149" height="44" alt="Tecnologia e Ferramentas" /></a>
<a href="#fora-da-tela"><img src="assets/botoes/fora-da-tela.svg" width="151" height="44" alt="Fora da tela" /></a>
<a href="#contato"><img src="assets/botoes/contato.svg" width="120" height="44" alt="Contato" /></a>
</p>

**Estudante de Ciência da Computação na FIAP · Desenvolvedor em formação**

Crio aplicações web, ferramentas de análise e automações criativas com IA.

Defino o conceito, a direção e as prioridades dos projetos, usando IA como apoio à implementação e à revisão, tendo como foco transformar ideias em experiências funcionais.

## Projetos em destaque

<p align="center"><a href="https://github.com/ClausMoreira/radar-de-avaliacoes"><picture><source media="(max-width: 600px)" srcset="assets/projetos/radar-celular.svg" /><img src="assets/projetos/radar.svg" width="960" alt="Radar de Avaliações: o que a loja deve resolver primeiro?" /></picture></a></p>

Quem vende em marketplace recebe milhares de avaliações em texto livre, e a nota em estrelas não diz qual problema está impactando e o que deve ser priorizado. O Radar lê essas avaliações, identifica o motivo de cada reclamação e mostra por onde começar.

- **Painel** com as três prioridades da loja.
- **Agente** que responde perguntas em português consultando os dados. O modelo não inventa números: cada um vem de uma consulta às ferramentas e passa por uma conferência automática.
- **Automação no n8n:** cada avaliação nova é classificada e registrada. Se for crítica, vira um alerta com rascunho de resposta, que só é enviado depois de aprovação humana.
- **API** com [tela de teste](https://radar-de-avaliacoes.vercel.app).
- **Acerto medido** contra avaliações que rotulei à mão: 88,3% em validação às cegas e 76,7% só nas reclamações (o número mais honesto, porque elogio é fácil de acertar).

<p>
<a href="https://radar-de-avaliacoes.streamlit.app"><img src="assets/botoes/abrir-app.svg" width="145" height="44" alt="Abrir o app do Radar" /></a>
<a href="https://github.com/ClausMoreira/radar-de-avaliacoes"><img src="assets/botoes/ver-codigo.svg" width="155" height="44" alt="Ver o código do Radar" /></a>
<a href="https://github.com/ClausMoreira/radar-de-avaliacoes/blob/main/APRENDIZADOS.md"><img src="assets/botoes/aprendizados.svg" width="164" height="44" alt="Tropeços e correções de rota do Radar" /></a>
</p>

<details>
<summary>Ver o painel por dentro</summary>

![Primeira tela do Radar, com as três reclamações mais citadas pelos clientes: não recebido, defeito ou qualidade e entrega incompleta](assets/projetos/radar-painel.png)

</details>

<p align="center"><a href="https://github.com/ClausMoreira/IncluiLei-rag"><picture><source media="(max-width: 600px)" srcset="assets/projetos/incluilei-celular.svg" /><img src="assets/projetos/incluilei.svg" width="960" alt="IncluiLei, em desenvolvimento: qual é o meu direito, e em qual lei?" /></picture></a></p>

As regras sobre BPC, passe livre, isenção de impostos e cotas estão espalhadas em várias normas federais, e elas mudam. O IncluiLei vai explicar os direitos da pessoa com deficiência e da pessoa com autismo em linguagem simples, citando a lei, o artigo e a data da última conferência.

**Em desenvolvimento:** a base de normas já está montada, mas o assistente ainda não responde perguntas.

- **Coleta:** 31 normas federais reunidas de fontes oficiais, com registro de origem e aviso quando um texto muda.
- **Organização:** cada norma é separada por artigo, sem os trechos revogados e com as decisões do STF sinalizadas. A revisão humana de cada texto está em andamento.
- **Fichas por assunto:** 12 fichas, uma para cada dúvida comum. Cada regra vem com o trecho literal da lei, e todas já passaram por revisão humana.
- **Modelo local:** perguntas sobre direitos podem trazer dados de saúde, então as respostas virão de um modelo local, e não de um serviço externo. Ativar a placa de vídeo integrada do meu notebook reduziu o tempo estimado por resposta de 158 para 43 segundos.
- **Próximos passos:** busca, respostas com citação, avaliação com perguntas de teste e uma página web acessível.

<p>
<a href="https://github.com/ClausMoreira/IncluiLei-rag"><img src="assets/botoes/ver-codigo.svg" width="155" height="44" alt="Ver o código do IncluiLei" /></a>
<a href="https://github.com/ClausMoreira/IncluiLei-rag/blob/main/docs/aprendizados.md"><img src="assets/botoes/aprendizados.svg" width="164" height="44" alt="Tropeços e aprendizados do IncluiLei" /></a>
</p>

## Tecnologia e Ferramentas

### Desenvolvimento

<p>
<img src="assets/tecnologias/python.svg" width="156" height="60" alt="Python" />
<img src="assets/tecnologias/java.svg" width="156" height="60" alt="Java" />
<img src="assets/tecnologias/pytest.svg" width="156" height="60" alt="pytest" />
</p>

Python é a minha linguagem principal, que uso em scripts, análises e aplicações. Escrevo testes com pytest para garantir que tudo continua funcionando, e o Java vem das disciplinas da faculdade.

### Dados e análise

<p>
<img src="assets/tecnologias/pandas.svg" width="156" height="60" alt="pandas" />
<img src="assets/tecnologias/sql.svg" width="156" height="60" alt="SQL" />
<img src="assets/tecnologias/streamlit.svg" width="156" height="60" alt="Streamlit" />
<img src="assets/tecnologias/planilhas.svg" width="156" height="60" alt="Google Planilhas" />
</p>

Uso o pandas para limpar, cruzar e analisar dados, e o Streamlit para transformar essas análises em painéis interativos. As planilhas entram quando o resultado precisa chegar a quem não programa.

### IA e automação

<p>
<img src="assets/tecnologias/claude.svg" width="156" height="60" alt="Claude" />
<img src="assets/tecnologias/chatgpt.svg" width="156" height="60" alt="ChatGPT" />
<img src="assets/tecnologias/gemini.svg" width="156" height="60" alt="Gemini" />
<img src="assets/tecnologias/n8n.svg" width="156" height="60" alt="n8n" />
</p>

Uso Claude e Gemini como apoio na prototipação, na implementação e na revisão, e também integro esses modelos às minhas aplicações. Com o n8n, automatizo tarefas repetitivas e conecto serviços, mantendo uma etapa de aprovação humana quando a decisão é sensível.

### Web e publicação

<p>
<img src="assets/tecnologias/v0.svg" width="156" height="60" alt="v0" />
<img src="assets/tecnologias/vercel.svg" width="156" height="60" alt="Vercel" />
</p>

Uso o v0 para tirar ideias de interface do papel rapidamente e a Vercel para colocar projetos web no ar.

### Ferramentas

<p>
<img src="assets/tecnologias/vscode.svg" width="156" height="60" alt="VS Code" />
<img src="assets/tecnologias/git.svg" width="156" height="60" alt="Git" />
<img src="assets/tecnologias/github.svg" width="156" height="60" alt="GitHub" />
</p>

Programo no VS Code e versiono tudo com Git e GitHub, onde ficam o código e a documentação dos meus projetos.

## Fora da tela

```text
claus@infinity:~$ ls fora-da-tela/
impressao-3d/   hardware-embarcado/
jogos/          series/
livros/         natureza/
esportes/       geopolitica/
```

Nas horas vagas imprimo peças 3D e desenvolvo projetos com hardware embarcado :)

## Contato

<p>
<a href="https://www.linkedin.com/in/claus-moreira-092b34429/"><img src="assets/botoes/linkedin.svg" width="125" height="44" alt="LinkedIn de Claus Moreira" /></a>
<a href="https://github.com/ClausMoreira?tab=repositories"><img src="assets/botoes/github.svg" width="113" height="44" alt="Repositórios no GitHub" /></a>
</p>

<p align="center"><picture><source media="(max-width: 600px)" srcset="assets/rodape-celular.svg" /><img src="assets/rodape.svg" width="960" alt="Valeu pela visita! A fogueira fica acesa para quem quiser voltar." /></picture></p>

<sub>Banner, mascote e botões foram desenhados para este perfil com ajuda de IA. Os ícones das tecnologias vêm do [Devicon](https://github.com/devicons/devicon) e do [Simple Icons](https://github.com/simple-icons/simple-icons), exceto os de SQL e ChatGPT, desenhados para este perfil.</sub>
