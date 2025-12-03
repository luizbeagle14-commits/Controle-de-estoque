<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Atividade - Controle de Estoque (FIFO / LIFO / FEFO)</title>
  <style>
    :root{font-family:Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;}
    body{margin:0;padding:18px;background:#f5f7fb;color:#0b1220;}
    header{display:flex;align-items:center;gap:12px;background:#fff;padding:14px;border-radius:10px;box-shadow:0 6px 18px rgba(7,12,20,0.06);}
    header img{height:56px}
    h1{font-size:20px;margin:0}
    .meta{font-size:13px;color:#475569}
    main{margin-top:16px;display:grid;grid-template-columns:1fr 420px;gap:16px}
    .card{background:#fff;padding:14px;border-radius:10px;box-shadow:0 6px 18px rgba(7,12,20,0.04)}
    label{display:block;font-size:13px;margin-top:8px}
    input,select,button{width:100%;padding:8px;border:1px solid #d1d5db;border-radius:8px;font-size:14px}
    .row{display:flex;gap:8px}
    .row > *{flex:1}
    table{width:100%;border-collapse:collapse;margin-top:10px}
    th,td{padding:8px;border-bottom:1px solid #eef2f7;text-align:left;font-size:13px}
    .small{font-size:12px;color:#6b7280}
    .actions{display:flex;gap:8px;margin-top:8px}
    .green{background:#10b981;color:white;border:none}
    .blue{background:#3b82f6;color:white;border:none}
    .red{background:#ef4444;color:white;border:none}
    .log{height:220px;overflow:auto;background:#0b1220;color:#e6eef8;padding:8px;border-radius:6px;font-size:13px;white-space:pre-wrap}
    footer{margin-top:14px;font-size:13px;color:#6b7280}
    .quiz-option{margin:6px 0}
    .correct{color:green;font-weight:600}
    .wrong{color:red;font-weight:600}
    @media (max-width:900px){main{grid-template-columns:1fr}}
  </style>
</head>
<body>
  <header>
    <img src="https://www.senairs.org.br/sites/default/files/styles/scale_sm/public/logos/avatares_sistema_fiergs_senai_cor.png?itok=fuuHGGm3" alt="Logo SENAI" />
    <div>
      <h1>Atividade Interativa — Controle de Estoque (LIFO, FIFO, FEFO)</h1>
      <div class="meta">Professor: Luiz Eduardo Peixoto · Curso: Assistente de Operações em Logística (EAD)</div>
      <div class="small" style="margin-top:6px">Referências: material do curso (4º logística distribuição).</div>
    </div>
  </header>

  <main>
    <section class="card" id="left">
      <div style="display:flex;gap:8px;align-items:center;">
        <div style="flex:1">
          <label for="aluno">Nome do aluno</label>
          <input id="aluno" placeholder="Digite seu nome..." />
        </div>
        <div style="width:120px">
          <label for="turma">Turma</label>
          <input id="turma" placeholder="Ex: 1A" />
        </div>
      </div>

      <hr style="margin:12px 0;border:none;border-top:1px dashed #e6eef8">

      <h3>Adicionar entrada (lote)</h3>
      <div class="row">
        <div>
          <label>Lote / Código</label>
          <input id="lote" placeholder="Ex: L001" />
        </div>
        <div>
          <label>Quantidade</label>
          <input id="qtd" type="number" min="1" value="10" />
        </div>
      </div>
      <div class="row" style="margin-top:8px">
        <div>
          <label>Custo unitário (R$)</label>
          <input id="custo" type="number" step="0.01" min="0" value="5.00" />
        </div>
        <div>
          <label>Data de entrada</label>
          <input id="data_entrada" type="date" />
        </div>
      </div>
      <label>Data de validade (opcional)</label>
      <input id="data_validade" type="date" />

      <div class="actions" style="margin-top:10px">
        <button class="blue" id="addEntry">Adicionar ao estoque</button>
        <button id="limparEntradas" style="background:#f3f4f6">Limpar campos</button>
      </div>

      <h3 style="margin-top:14px">Estoque (lotes gravados)</h3>
      <div class="small">Clique em um lote para ver detalhes. Ordenação por data de entrada exibida.</div>
      <table id="tbEstoque">
        <thead><tr><th>Lote</th><th>Qtd</th><th>Custo</th><th>Entrada</th><th>Validade</th></tr></thead>
        <tbody></tbody>
      </table>

      <hr style="margin:12px 0;border:none;border-top:1px dashed #e6eef8">

      <h3>Retirada (simular saída)</h3>
      <div class="row">
        <div>
          <label>Quantidade a retirar</label>
          <input id="qtd_saida" type="number" min="1" value="3" />
        </div>
        <div>
          <label>Método</label>
          <select id="metodo">
            <option value="FIFO">FIFO (Primeiro a entrar, primeiro a sair)</option>
            <option value="LIFO">LIFO (Último a entrar, primeiro a sair)</option>
            <option value="FEFO">FEFO (Primeiro a vencer, primeiro a sair)</option>
          </select>
        </div>
      </div>

      <div class="actions">
        <button class="green" id="retirar">Simular Retirada</button>
        <button class="red" id="resetEstoque">Resetar Estoque</button>
      </div>

      <h4 style="margin-top:12px">Registro da atividade</h4>
      <div class="log" id="registro">Nenhuma ação registrada ainda.</div>
    </section>

    <aside class="card" id="right">
      <h3>Resumo e correção</h3>
      <div class="small">Ao simular uma retirada, o sistema indica quais lotes foram utilizados e atualiza o estoque. Use o registro para anexar/comprovar sua atividade antes de exportar.</div>

      <div style="margin-top:12px">
        <label>Resumo atual</label>
        <div id="resumo" style="padding:10px;border-radius:8px;background:#f8fafc;margin-top:8px;min-height:150px">
          <strong>Estoque total:</strong> <span id="totalEstoque">0</span> unidades<br>
          <strong>Valor total do estoque:</strong> R$ <span id="valorEstoque">0.00</span>
          <div style="margin-top:8px"><em class="small">Observação: FEFO considera data de validade; se ausência de validade, ordem por entrada.</em></div>
        </div>
      </div>

      <div style="margin-top:12px">
        <label>Feedback rápido</label>
        <div style="padding:10px;border-radius:8px;background:#f1f5f9" id="feedback">
          Após cada retirada, você verá uma explicação do porquê desses lotes terem sido escolhidos.
        </div>
      </div>

      <div style="margin-top:12px" class="actions">
        <button id="exportPdf" class="blue">Exportar resultado para PDF (com registro & quiz)</button>
        <button id="baixarCSV" style="background:#f59e0b;color:white">Exportar log (.csv)</button>
      </div>

      <h4 style="margin-top:14px">Quiz — 5 perguntas rápidas</h4>
      <div id="quizArea" style="margin-top:8px">
        <!-- Quiz será inserido por JS -->
      </div>

      <div class="actions" style="margin-top:8px">
        <button id="corrigirQuiz" class="green">Corrigir quiz</button>
        <button id="limparQuiz" style="background:#f3f4f6">Limpar respostas</button>
      </div>

      <div id="resultadoQuiz" style="margin-top:10px;padding:8px;border-radius:8px;background:#ffffff;min-height:80px"></div>

      <h4 style="margin-top:14px">Dicas rápidas</h4>
      <ul class="small">
        <li><strong>FIFO</strong>: recomendado para perecíveis; evita obsolescência.</li>
        <li><strong>LIFO</strong>: útil em certas estratégias contábeis/distribuição — atenção à arrumação física.</li>
        <li><strong>FEFO</strong>: essencial quando validade é crítica (alimentos/fármacos).</li>
      </ul>
    </aside>
  </main>

  <footer>
    <div class="small">Instruções: crie pelo menos 3 lotes com datas/validades diferentes, experimente retirar quantidades usando os três métodos e responda ao quiz. Em seguida, exporte o PDF com seu nome.</div>
  </footer>

  <!-- bibliotecas (CDN) -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/dayjs/1.11.9/dayjs.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js"></script>

  <script>
    // ---------- Estado ----------
    const estoque = []; // {id, lote, qtd, custo, entrada, validade}
    let registro = [];
    const el = id => document.getElementById(id);
    const tbody = document.querySelector('#tbEstoque tbody');
    const registroEl = el('registro');

    // ---------- Quiz (5 perguntas) ----------
    const quizQuestions = [
      {
        q: '1) Qual método prioriza o lote com data de validade mais próxima?',
        options: ['FIFO', 'LIFO', 'FEFO', 'PEPSO'],
        correct: 2,
        explanation: 'FEFO (First Expired, First Out) prioriza data de validade.'
      },
      {
        q: '2) Em qual método o primeiro lote que entrou é o primeiro a sair?',
        options: ['LIFO', 'FIFO', 'FEFO', 'JIT'],
        correct: 1,
        explanation: 'FIFO = First In, First Out.'
      },
      {
        q: '3) LIFO significa:',
        options: ['Last In, First Out', 'Lowest Inventory, First Out', 'Last Input First Output', 'First In First Out'],
        correct: 0,
        explanation: 'LIFO = Last In, First Out (último a entrar, primeiro a sair).'
      },
      {
        q: '4) Para produtos com validade curta (como alimentos), qual a melhor prática?',
        options: ['LIFO', 'FIFO', 'FEFO', 'Random Picking'],
        correct: 2,
        explanation: 'FEFO é a melhor prática quando validade é crítica.'
      },
      {
        q: '5) Se não houver data de validade registrada, o FEFO normalmente recorre a:',
        options: ['Custo', 'Data de entrada', 'Quantidade', 'Lote com maior custo'],
        correct: 1,
        explanation: 'Se ausência de validade, ordena por data de entrada (FIFO).'
      }
    ];

    function renderQuiz(){
      const container = el('quizArea');
      container.innerHTML = '';
      quizQuestions.forEach((qq, idx)=>{
        const box = document.createElement('div');
        box.style.padding = '8px';
        box.style.borderRadius = '6px';
        box.style.marginBottom = '8px';
        box.style.background = '#f8fafc';
        let html = `<div style="font-weight:600">${qq.q}</div>`;
        qq.options.forEach((opt,i)=>{
          const id = `q${idx}_opt${i}`;
          html += `<div class="quiz-option"><label><input type="radio" name="q${idx}" id="${id}" value="${i}"> ${opt}</label></div>`;
        });
        box.innerHTML = html;
        container.appendChild(box);
      });
    }

    // ---------- Estoque / UI ----------
    function atualizarTabela(){
      tbody.innerHTML = '';
      estoque.sort((a,b)=> new Date(a.entrada) - new Date(b.entrada));
      estoque.forEach(item=>{
        const tr = document.createElement('tr');
        tr.innerHTML = `<td>${item.lote}</td><td>${item.qtd}</td><td>R$ ${Number(item.custo).toFixed(2)}</td><td>${item.entrada}</td><td>${item.validade || '-'}</td>`;
        tbody.appendChild(tr);
      });
      atualizarResumo();
    }

    function atualizarResumo(){
      const total = estoque.reduce((s,i)=> s + Number(i.qtd), 0);
      const valor = estoque.reduce((s,i)=> s + (i.qtd * Number(i.custo)), 0);
      el('totalEstoque').innerText = total;
      el('valorEstoque').innerText = valor.toFixed(2);
    }

    function pushRegistro(text){
      const now = new Date().toLocaleString();
      registro.push(`[${now}] ${text}`);
      registroEl.innerText = registro.join('\\n');
    }

    document.getElementById('addEntry').addEventListener('click', ()=>{
      const lote = el('lote').value.trim() || `L${String(Math.random()).slice(2,6)}`;
      const qtd = Number(el('qtd').value) || 0;
      const custo = Number(el('custo').value) || 0;
      const entrada = el('data_entrada').value || new Date().toISOString().slice(0,10);
      const validade = el('data_validade').value || null;
      if(qtd <= 0){ alert('Quantidade deve ser maior que zero'); return; }
      const id = Date.now() + '-' + Math.floor(Math.random()*999);
      estoque.push({id,lote,qtd,custo,entrada,validade});
      pushRegistro(`Adicionado lote ${lote}: qtd ${qtd}, custo R$${custo.toFixed(2)}, entrada ${entrada}${validade? ', validade '+validade : ''}`);
      atualizarTabela();
      el('lote').value=''; el('qtd').value=1; el('custo').value='0.00'; el('data_validade').value='';
    });

    el('limparEntradas').addEventListener('click', ()=>{
      el('lote').value=''; el('qtd').value=1; el('custo').value='0.00'; el('data_entrada').value=''; el('data_validade').value='';
    });

    el('resetEstoque').addEventListener('click', ()=>{
      if(!confirm('Resetar todo o estoque e registro?')) return;
      estoque.splice(0,estoque.length);
      registro = [];
      registroEl.innerText = 'Nenhuma ação registrada ainda.';
      atualizarTabela();
      el('resultadoQuiz').innerHTML = '';
    });

    function aplicarRetirada(qtdRetirar, metodo){
      let restante = Number(qtdRetirar);
      if(restante <= 0){ alert('Quantidade inválida'); return; }
      const original = JSON.parse(JSON.stringify(estoque));
      let ordem = [];
      if(metodo === 'FIFO'){
        ordem = [...estoque].sort((a,b)=> new Date(a.entrada) - new Date(b.entrada));
      } else if(metodo === 'LIFO'){
        ordem = [...estoque].sort((a,b)=> new Date(b.entrada) - new Date(a.entrada));
      } else if(metodo === 'FEFO'){
        ordem = [...estoque].sort((a,b)=>{
          if(a.validade && b.validade){
            return new Date(a.validade) - new Date(b.validade);
          } else if(a.validade && !b.validade) return -1;
          else if(!a.validade && b.validade) return 1;
          else return new Date(a.entrada) - new Date(b.entrada);
        });
      }
      const usados = [];
      for(const lote of ordem){
        if(restante <= 0) break;
        if(lote.qtd <= 0) continue;
        const usar = Math.min(lote.qtd, restante);
        usados.push({lote:lote.lote, usar, custo:lote.custo, validade:lote.validade});
        const idx = estoque.findIndex(x=> x.id === lote.id);
        if(idx >= 0){
          estoque[idx].qtd -= usar;
        }
        restante -= usar;
      }
      if(restante > 0){
        estoque.splice(0,estoque.length,...original);
        alert('Quantidade solicitada maior que o estoque disponível. Retirada cancelada.');
        return null;
      }
      for(let i=estoque.length-1;i>=0;i--){
        if(estoque[i].qtd <= 0) estoque.splice(i,1);
      }
      return usados;
    }

    el('retirar').addEventListener('click', ()=>{
      const qtd = Number(el('qtd_saida').value) || 0;
      const metodo = el('metodo').value;
      if(qtd <= 0){ alert('Informe uma quantidade válida'); return; }
      const usados = aplicarRetirada(qtd, metodo);
      if(!usados) return;
      let texto = `Retirada de ${qtd} unidades pelo método ${metodo}:\\n`;
      let valorTotal = 0;
      usados.forEach(u=>{
        texto += ` - Lote ${u.lote}: ${u.usar} unidades (custo R$ ${Number(u.custo).toFixed(2)})${u.validade? ' - validade '+u.validade : ''}\\n`;
        valorTotal += u.usar * Number(u.custo);
      });
      texto += `Valor total da retirada (custo): R$ ${valorTotal.toFixed(2)}\\n`;
      pushRegistro(texto);
      el('feedback').innerText = texto;
      atualizarTabela();
    });

    // ---------- Quiz correção ----------
    el('corrigirQuiz').addEventListener('click', ()=>{
      const respostas = [];
      for(let i=0;i<quizQuestions.length;i++){
        const radios = document.getElementsByName('q'+i);
        let chosen = null;
        for(const r of radios){ if(r.checked){ chosen = Number(r.value); break; } }
        respostas.push(chosen);
      }
      let acertos = 0;
      let detal = '';
      quizQuestions.forEach((qq, idx)=>{
        const chosen = respostas[idx];
        const correto = qq.correct;
        const corretoTexto = qq.options[correto];
        const escolhidoTexto = chosen===null ? '<em>sem resposta</em>' : qq.options[chosen];
        const ok = chosen === correto;
        if(ok) acertos++;
        detal += `<div style="margin-bottom:8px;padding:8px;border-radius:6px;background:#fff">
          <div style="font-weight:600">${qq.q}</div>
          <div>Sua resposta: ${escolhidoTexto} ${ok? '<span class="correct">✔</span>' : '<span class="wrong">✖</span>'}</div>
          <div>Resposta correta: <strong>${corretoTexto}</strong></div>
          <div style="font-size:13px;color:#374151">Explicação: ${qq.explanation}</div>
        </div>`;
      });
      const pontuacao = Math.round((acertos / quizQuestions.length) * 100);
      const resumo = `<div style="font-weight:700">Pontuação: ${acertos} / ${quizQuestions.length} — ${pontuacao}%</div>${detal}`;
      el('resultadoQuiz').innerHTML = resumo;
      pushRegistro(`Quiz corrigido: ${acertos}/${quizQuestions.length} acertos (${pontuacao}%).`);
    });

    el('limparQuiz').addEventListener('click', ()=>{
      for(let i=0;i<quizQuestions.length;i++){
        const radios = document.getElementsByName('q'+i);
        for(const r of radios) r.checked = false;
      }
      el('resultadoQuiz').innerHTML = '';
    });

    // ---------- Export para PDF (corrigido) ----------
    el('exportPdf').addEventListener('click', async ()=>{
      const nome = el('aluno').value.trim() || 'Aluno_sem_nome';
      // montar conteúdo exportável com estilos inline para garantir fidelidade
      const styleInline = `
        body{font-family:Arial,Helvetica,sans-serif;color:#0b1220}
        h2{font-size:18px;margin:6px 0}
        table{width:100%;border-collapse:collapse}
        th,td{padding:6px;border:1px solid #ddd;font-size:12px}
        .small{font-size:12px;color:#555}
        pre{white-space:pre-wrap;font-size:12px}
      `;
      // montar tabela de lotes remanescentes
      const lotesHtml = estoque.length ? `
        <table>
          <thead><tr><th>Lote</th><th>Qtd</th><th>Custo</th><th>Entrada</th><th>Validade</th></tr></thead>
          <tbody>
            ${estoque.map(i=>`<tr><td>${i.lote}</td><td>${i.qtd}</td><td>R$ ${Number(i.custo).toFixed(2)}</td><td>${i.entrada}</td><td>${i.validade || '-'}</td></tr>`).join('')}
          </tbody>
        </table>` : '<p>Nenhum lote remanescente.</p>';

      // incluir resultado do quiz (HTML)
      const resultadoQuizHtml = el('resultadoQuiz').innerHTML || '<p>Quiz não corrigido ainda.</p>';

      // criamos container com tudo
      const exportContainer = document.createElement('div');
      exportContainer.style.padding = '18px';
      exportContainer.innerHTML = `
        <style>${styleInline}</style>
        <div style="display:flex;align-items:center;gap:12px">
          <img src="https://www.senairs.org.br/sites/default/files/styles/scale_sm/public/logos/avatares_sistema_fiergs_senai_cor.png?itok=fuuHGGm3" style="height:56px;margin-right:12px" />
          <div>
            <h2>Atividade: Controle de Estoque — ${nome}</h2>
            <div class="small">Professor: Luiz Eduardo Peixoto · Curso: Assistente de Operações em Logística (EAD)</div>
            <div class="small">Data: ${new Date().toLocaleString()}</div>
          </div>
        </div>
        <hr/>
        <h3>Resumo do Estoque</h3>
        <p class="small"><strong>Total de unidades:</strong> ${el('totalEstoque').innerText} — <strong>Valor total:</strong> R$ ${el('valorEstoque').innerText}</p>
        <h3>Lotes remanescentes</h3>
        ${lotesHtml}
        <h3>Registro de Ações</h3>
        <pre>${registro.join('\\n')}</pre>
        <h3>Resultado do Quiz</h3>
        ${resultadoQuizHtml}
      `;

      const opt = {
        margin:       12,
        filename:     `${nome}_atividade_estoque.pdf`,
        image:        { type: 'jpeg', quality: 0.98 },
        html2canvas:  { scale: 2, useCORS: true, logging: false },
        jsPDF:        { unit: 'mm', format: 'a4', orientation: 'portrait' }
      };

      // gerar PDF
      try{
        await html2pdf().from(exportContainer).set(opt).save();
      }catch(e){
        alert('Erro ao gerar PDF: ' + e.message);
      }
    });

    // ---------- CSV do registro ----------
    el('baixarCSV').addEventListener('click', ()=>{
      const csv = ['timestamp;acao'].concat(registro.map(r => `"${r.replace(/"/g,'""')}"`)).join('\\n');
      const blob = new Blob([csv], {type:'text/csv;charset=utf-8;'});
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a'); a.href = url; a.download = (el('aluno').value.trim() || 'aluno') + '_registro.csv';
      document.body.appendChild(a); a.click(); a.remove();
      URL.revokeObjectURL(url);
    });

    // ---------- seed inicial ----------
    (function seed(){
      const hoje = new Date();
      function fmt(d){ return new Date(d).toISOString().slice(0,10); }
      const a = {id:1,lote:'L100',qtd:12,custo:4.50,entrada:fmt(new Date(hoje.getTime() - 1000*60*60*24*12)),validade:fmt(new Date(hoje.getTime() + 1000*60*60*24*20))};
      const b = {id:2,lote:'L101',qtd:8,custo:5.00,entrada:fmt(new Date(hoje.getTime() - 1000*60*60*24*8)),validade:fmt(new Date(hoje.getTime() + 1000*60*60*24*5))};
      const c = {id:3,lote:'L102',qtd:20,custo:3.75,entrada:fmt(new Date(hoje.getTime() - 1000*60*60*24*3)),validade:null};
      estoque.push(a,b,c);
      pushRegistro('Estoque inicial carregado com 3 lotes de exemplo.');
      atualizarTabela();
      renderQuiz();
    })();
  </script>
</body>
</html>

