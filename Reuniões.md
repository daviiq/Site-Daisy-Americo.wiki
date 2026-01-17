<html>
  <body>
    <!--StartFragment-->
    <html>
      <head></head>
      <body>
        <h1>Reuniões e Atas usando GitHub Issues</h1>
        <hr />
        <p>
          Esta página define o <strong>padrão oficial do projeto</strong> para
          criação, condução e encerramento de reuniões utilizando
          <strong>GitHub Issues</strong> como registro formal (convite, pauta,
          ata e decisões).
        </p>
        <p>O objetivo é garantir:</p>
        <ul>
          <li><p>Histórico centralizado</p></li>
          <li><p>Decisões rastreáveis</p></li>
          <li><p>Ações vinculadas a issues reais</p></li>
          <li><p>Nenhuma informação perdida fora do repositório</p></li>
        </ul>
        <hr />
        <h2>Conceito</h2>
        <p>
          No projeto, <strong>uma reunião é representada por uma Issue</strong>.
        </p>
        <p>Essa Issue:</p>
        <ul>
          <li><p>Nasce como convite + pauta</p></li>
          <li><p>É usada durante a reunião</p></li>
          <li><p>Recebe a ata como comentário</p></li>
          <li><p>É fechada após o encerramento</p></li>
        </ul>
        <blockquote>
          <p>Regra de ouro: utilize nomes sempre</p>
        </blockquote>
        <hr />
        <h2>Criando uma Reunião (Issue)</h2>
        <h3>Título da Issue</h3>
        <p>Use sempre o padrão:</p>
        <pre><code>📅 Reunião – &lt;assunto da reunião&gt;
</code></pre>
        <p><strong>Exemplo:</strong></p>
        <pre><code>📅 Reunião – Planejamento Sprint 01
</code></pre>
        <hr />
        <h3>Descrição da Issue (copypasta)</h3>
        <p>Copie e cole o modelo abaixo ao criar a Issue:</p>
        <pre><code class="language-md">🗓 Data: DD/MM/AAAA  
⏰ Horário: HH:MM  
📍 Local: (Google Meet / Presencial / Discord)  
👤 Responsável pela ata: @usuario

🎯 Objetivo:
- Descrever o objetivo principal da reunião

📌 Pauta:
- [ ] Item 1
- [ ] Item 2
- [ ] Issue #XX

📎 Links úteis:
- Documentação relacionada
- PRs ou Issues relevantes
</code></pre>
        <hr />
        <h3>Configurações obrigatórias da Issue</h3>
        <p>Ao criar a reunião:</p>
        <ul>
          <li><p>Atribuir os participantes (Assignees)</p></li>
          <li>
            <p>Adicionar a label <code inline="">Alinhamento</code></p>
          </li>
        </ul>
        <hr />
        <h2>Durante a Reunião</h2>
        <p>Durante a call:</p>
        <ul>
          <li><p>Use a Issue como referência principal</p></li>
          <li><p>Marque itens da pauta conforme discutidos</p></li>
          <li><p>Registre decisões importantes em comentários</p></li>
        </ul>
        <h3>Exemplo de comentário de decisão</h3>
        <pre><code class="language-md">Decisão: utilizar Pico.css como framework base do frontend.
Relacionado à Issue #34.
</code></pre>
        <hr />
        <h2>Registrando a Ata</h2>
        <p>
          Ao final da reunião, o responsável pela ata
          <strong>deve comentar</strong> na Issue usando o modelo abaixo.
        </p>
        <h3>Modelo de Ata (copypasta)</h3>
        <pre><code class="language-md">📝 ATA – Reunião DD/MM/AAAA

👥 Participantes:
- @usuario1
- @usuario2
- @usuario3

📌 Pauta discutida:
- Item 1
- Item 2

✅ Decisões tomadas:
- Decisão 1
- Decisão 2

📋 Ações definidas:
- [ ] @usuario1 – Descrição da ação (Issue #XX)
- [ ] @usuario2 – Descrição da ação (Issue #YY)

⏱ Início: HH:MM  
⏱ Encerramento: HH:MM
</code></pre>
        <hr />
        <h2>Encerrando a Reunião</h2>
        <p>Após a ata ser publicada:</p>
        <ul>
          <li><p>Verifique se todas as decisões estão registradas</p></li>
          <li><p>Confirme que as ações viraram Issues</p></li>
          <li><p>Feche a Issue da reunião</p></li>
        </ul>
        <h3>O que significa fechar a Issue</h3>
        <p>Issue fechada indica:</p>
        <ul>
          <li><p>Reunião encerrada oficialmente</p></li>
          <li><p>Ata registrada</p></li>
          <li><p>Decisões documentadas</p></li>
          <li><p>Histórico preservado</p></li>
        </ul>
        <hr />
        <h2>Boas práticas</h2>
        <ul>
          <li><p>Uma reunião = uma Issue</p></li>
          <li><p>Não editar a ata após fechar a Issue</p></li>
          <li><p>Sempre linkar Issues e PRs relacionados</p></li>
          <li><p>Evitar decisões apenas verbais</p></li>
        </ul>
        <hr />
        <h2>Benefícios</h2>
        <ul>
          <li><p>Transparência total</p></li>
          <li><p>Histórico auditável</p></li>
          <li><p>Facilidade para onboarding</p></li>
          <li><p>Organização profissional do projeto</p></li>
        </ul>
        <hr />
        <p>
          📌
          <strong
            >Este padrão é obrigatório para todas as reuniões do
            projeto.</strong
          >
        </p>
      </body>
    </html>
    <!--EndFragment-->
  </body>
</html>
