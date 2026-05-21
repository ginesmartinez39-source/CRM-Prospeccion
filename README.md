# CRM-Prospeccion
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CRM Prospección</title>
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@300;400;500;600;700&family=DM+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0f0f13;
    --surface: #18181f;
    --surface2: #22222c;
    --border: #2e2e3a;
    --accent: #ff3d6b;
    --accent2: #00d4aa;
    --accent3: #7c6aff;
    --text: #f0f0f5;
    --text2: #8888a0;
    --text3: #55556a;
    --green: #00d4aa;
    --yellow: #ffc542;
    --red: #ff3d6b;
    --purple: #7c6aff;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    font-family: 'DM Sans', sans-serif;
    background: var(--bg);
    color: var(--text);
    min-height: 100vh;
  }

  /* HEADER */
  .header {
    padding: 24px 32px 20px;
    border-bottom: 1px solid var(--border);
    display: flex;
    align-items: center;
    justify-content: space-between;
    position: sticky;
    top: 0;
    background: var(--bg);
    z-index: 100;
    backdrop-filter: blur(10px);
  }
  .logo { display: flex; align-items: center; gap: 12px; }
  .logo-dot {
    width: 10px; height: 10px;
    border-radius: 50%;
    background: var(--accent);
    box-shadow: 0 0 12px var(--accent);
    animation: pulse 2s infinite;
  }
  @keyframes pulse {
    0%,100% { opacity:1; transform:scale(1); }
    50% { opacity:.6; transform:scale(1.3); }
  }
  .logo-text { font-size: 15px; font-weight: 700; letter-spacing: .5px; }
  .logo-sub { font-size: 11px; color: var(--text2); margin-top: 1px; }

  .header-actions { display: flex; gap: 10px; align-items: center; }

  /* STATS BAR */
  .stats-bar {
    display: grid;
    grid-template-columns: repeat(6, 1fr);
    gap: 1px;
    background: var(--border);
    border-bottom: 1px solid var(--border);
  }
  .stat-item {
    background: var(--surface);
    padding: 14px 20px;
    display: flex;
    flex-direction: column;
    gap: 4px;
  }
  .stat-value {
    font-family: 'DM Mono', monospace;
    font-size: 22px;
    font-weight: 500;
    color: var(--text);
  }
  .stat-value.accent { color: var(--accent); }
  .stat-value.green { color: var(--green); }
  .stat-value.purple { color: var(--purple); }
  .stat-value.yellow { color: var(--yellow); }
  .stat-label { font-size: 10px; color: var(--text2); text-transform: uppercase; letter-spacing: .8px; font-weight: 500; }

  /* TOOLBAR */
  .toolbar {
    padding: 16px 32px;
    display: flex;
    align-items: center;
    gap: 12px;
    border-bottom: 1px solid var(--border);
    background: var(--bg);
  }
  .btn-primary {
    background: var(--accent);
    color: white;
    border: none;
    padding: 9px 18px;
    border-radius: 8px;
    font-family: 'DM Sans', sans-serif;
    font-size: 13px;
    font-weight: 600;
    cursor: pointer;
    display: flex;
    align-items: center;
    gap: 7px;
    transition: all .2s;
  }
  .btn-primary:hover { background: #ff1f56; transform: translateY(-1px); box-shadow: 0 4px 16px rgba(255,61,107,.3); }

  .btn-ghost {
    background: transparent;
    color: var(--text2);
    border: 1px solid var(--border);
    padding: 9px 14px;
    border-radius: 8px;
    font-family: 'DM Sans', sans-serif;
    font-size: 13px;
    cursor: pointer;
    transition: all .2s;
    display: flex;
    align-items: center;
    gap: 6px;
  }
  .btn-ghost:hover { background: var(--surface); color: var(--text); border-color: var(--text3); }
  .btn-ghost.active { background: var(--surface2); color: var(--text); border-color: var(--text3); }

  .search-box {
    margin-left: auto;
    position: relative;
  }
  .search-box input {
    background: var(--surface);
    border: 1px solid var(--border);
    color: var(--text);
    padding: 9px 14px 9px 36px;
    border-radius: 8px;
    font-family: 'DM Sans', sans-serif;
    font-size: 13px;
    width: 220px;
    outline: none;
    transition: all .2s;
  }
  .search-box input:focus { border-color: var(--accent); background: var(--surface2); }
  .search-box input::placeholder { color: var(--text3); }
  .search-icon {
    position: absolute;
    left: 11px;
    top: 50%;
    transform: translateY(-50%);
    color: var(--text3);
    font-size: 14px;
  }

  /* FILTER PILLS */
  .filter-bar {
    padding: 12px 32px;
    display: flex;
    gap: 8px;
    border-bottom: 1px solid var(--border);
    background: var(--bg);
    overflow-x: auto;
  }
  .pill {
    padding: 5px 12px;
    border-radius: 20px;
    font-size: 12px;
    font-weight: 500;
    cursor: pointer;
    border: 1px solid var(--border);
    background: transparent;
    color: var(--text2);
    white-space: nowrap;
    transition: all .15s;
  }
  .pill:hover, .pill.active {
    background: var(--surface2);
    color: var(--text);
    border-color: var(--text3);
  }
  .pill.active-accent { background: rgba(255,61,107,.15); color: var(--accent); border-color: var(--accent); }

  /* TABLE */
  .table-wrap { overflow-x: auto; padding: 24px 32px; }
  table { width: 100%; border-collapse: collapse; }
  thead th {
    text-align: left;
    font-size: 10px;
    text-transform: uppercase;
    letter-spacing: .8px;
    color: var(--text3);
    padding: 0 12px 12px;
    font-weight: 600;
    white-space: nowrap;
  }
  tbody tr {
    border-top: 1px solid var(--border);
    transition: background .15s;
  }
  tbody tr:hover { background: var(--surface); }
  tbody td {
    padding: 14px 12px;
    vertical-align: middle;
    font-size: 13px;
  }

  .negocio-cell { display: flex; flex-direction: column; gap: 2px; }
  .negocio-name { font-weight: 600; color: var(--text); }
  .negocio-sector {
    font-size: 11px;
    color: var(--text3);
    background: var(--surface2);
    display: inline-block;
    padding: 2px 7px;
    border-radius: 4px;
    width: fit-content;
  }

  .contacto-cell { display: flex; flex-direction: column; gap: 3px; }
  .contacto-name { font-size: 13px; color: var(--text); }
  .contacto-tel { font-family: 'DM Mono', monospace; font-size: 12px; color: var(--text2); }

  /* CHECKBOXES CUSTOM */
  .checks { display: flex; gap: 16px; align-items: center; }
  .check-item { display: flex; flex-direction: column; align-items: center; gap: 4px; }
  .check-label-small { font-size: 9px; color: var(--text3); text-transform: uppercase; letter-spacing: .5px; }

  .custom-check {
    width: 22px; height: 22px;
    border-radius: 6px;
    border: 2px solid var(--border);
    background: var(--surface);
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: all .2s;
    position: relative;
    -webkit-appearance: none;
    appearance: none;
  }
  .custom-check:checked {
    background: var(--green);
    border-color: var(--green);
    box-shadow: 0 0 10px rgba(0,212,170,.3);
  }
  .custom-check:checked::after {
    content: '✓';
    color: white;
    font-size: 13px;
    font-weight: 700;
    position: absolute;
  }
  .custom-check.llamada:checked { background: var(--yellow); border-color: var(--yellow); box-shadow: 0 0 10px rgba(255,197,66,.3); }
  .custom-check.video:checked { background: var(--purple); border-color: var(--purple); box-shadow: 0 0 10px rgba(124,106,255,.3); }
  .custom-check.reunion:checked { background: #00aaff; border-color: #00aaff; box-shadow: 0 0 10px rgba(0,170,255,.3); }
  .custom-check.cerrado:checked { background: var(--accent); border-color: var(--accent); box-shadow: 0 0 10px rgba(255,61,107,.3); }

  /* ESTADO BADGE */
  .estado-badge {
    font-size: 11px;
    font-weight: 600;
    padding: 4px 10px;
    border-radius: 20px;
    white-space: nowrap;
    display: inline-block;
  }
  .estado-nuevo { background: rgba(136,136,160,.15); color: var(--text2); }
  .estado-llamado { background: rgba(255,197,66,.15); color: var(--yellow); }
  .estado-interesado { background: rgba(0,212,170,.15); color: var(--green); }
  .estado-video { background: rgba(124,106,255,.15); color: var(--purple); }
  .estado-reunion { background: rgba(0,170,255,.15); color: #00aaff; }
  .estado-cerrado { background: rgba(255,61,107,.15); color: var(--accent); }
  .estado-rechazado { background: rgba(255,61,107,.08); color: #ff3d6b88; }

  /* PRIORIDAD */
  .prio { font-size: 12px; font-weight: 600; }
  .prio-alta { color: var(--accent); }
  .prio-media { color: var(--yellow); }
  .prio-baja { color: var(--text3); }

  /* ACCIONES */
  .action-btn {
    background: transparent;
    border: 1px solid var(--border);
    color: var(--text2);
    width: 28px; height: 28px;
    border-radius: 6px;
    cursor: pointer;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    font-size: 13px;
    transition: all .15s;
  }
  .action-btn:hover { background: var(--surface2); color: var(--text); border-color: var(--text3); }
  .action-btn.del:hover { background: rgba(255,61,107,.15); color: var(--accent); border-color: var(--accent); }

  /* MODAL */
  .modal-overlay {
    position: fixed; inset: 0;
    background: rgba(0,0,0,.7);
    backdrop-filter: blur(4px);
    z-index: 200;
    display: flex;
    align-items: center;
    justify-content: center;
    opacity: 0;
    pointer-events: none;
    transition: opacity .25s;
  }
  .modal-overlay.open { opacity: 1; pointer-events: all; }
  .modal {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 16px;
    width: 520px;
    max-width: 95vw;
    max-height: 90vh;
    overflow-y: auto;
    transform: translateY(20px) scale(.97);
    transition: transform .25s;
  }
  .modal-overlay.open .modal { transform: translateY(0) scale(1); }
  .modal-header {
    padding: 24px 24px 0;
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 20px;
  }
  .modal-title { font-size: 17px; font-weight: 700; }
  .modal-close {
    width: 30px; height: 30px;
    border-radius: 8px;
    border: 1px solid var(--border);
    background: transparent;
    color: var(--text2);
    cursor: pointer;
    font-size: 16px;
    display: flex; align-items: center; justify-content: center;
    transition: all .15s;
  }
  .modal-close:hover { background: var(--surface2); color: var(--text); }

  .modal-body { padding: 0 24px 24px; display: flex; flex-direction: column; gap: 16px; }
  .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
  .form-group { display: flex; flex-direction: column; gap: 6px; }
  .form-group.full { grid-column: 1/-1; }
  .form-label { font-size: 11px; color: var(--text2); text-transform: uppercase; letter-spacing: .6px; font-weight: 600; }
  .form-input {
    background: var(--surface2);
    border: 1px solid var(--border);
    border-radius: 8px;
    color: var(--text);
    padding: 10px 13px;
    font-family: 'DM Sans', sans-serif;
    font-size: 13px;
    outline: none;
    transition: border-color .2s;
    width: 100%;
  }
  .form-input:focus { border-color: var(--accent); }
  .form-input::placeholder { color: var(--text3); }
  select.form-input option { background: var(--surface2); }

  .modal-footer {
    padding: 16px 24px 24px;
    display: flex;
    gap: 10px;
    justify-content: flex-end;
    border-top: 1px solid var(--border);
  }

  /* NOTAS INLINE */
  .notas-input {
    background: transparent;
    border: none;
    color: var(--text2);
    font-family: 'DM Sans', sans-serif;
    font-size: 12px;
    width: 140px;
    outline: none;
    padding: 2px 0;
    border-bottom: 1px dashed var(--border);
  }
  .notas-input:focus { border-bottom-color: var(--accent); color: var(--text); }
  .notas-input::placeholder { color: var(--text3); }

  /* EMPTY STATE */
  .empty-state {
    text-align: center;
    padding: 60px 20px;
    color: var(--text3);
  }
  .empty-state .icon { font-size: 40px; margin-bottom: 12px; }
  .empty-state p { font-size: 14px; }

  /* TOAST */
  .toast {
    position: fixed;
    bottom: 24px;
    right: 24px;
    background: var(--surface2);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 12px 18px;
    font-size: 13px;
    color: var(--text);
    z-index: 999;
    display: flex;
    align-items: center;
    gap: 8px;
    transform: translateY(20px);
    opacity: 0;
    transition: all .3s;
  }
  .toast.show { transform: translateY(0); opacity: 1; }
  .toast-dot { width: 8px; height: 8px; border-radius: 50%; background: var(--green); }

  .ciudad-tag {
    font-size: 11px;
    color: var(--text3);
    font-family: 'DM Mono', monospace;
  }

  @media(max-width: 768px) {
    .stats-bar { grid-template-columns: repeat(3,1fr); }
    .toolbar { padding: 12px 16px; flex-wrap: wrap; }
    .table-wrap { padding: 12px 16px; }
    .header { padding: 16px; }
    .filter-bar { padding: 10px 16px; }
    .search-box input { width: 160px; }
  }
</style>
</head>
<body>

<div class="header">
  <div class="logo">
    <div class="logo-dot"></div>
    <div>
      <div class="logo-text">CRM PROSPECCIÓN</div>
      <div class="logo-sub">Agencia Contenido Corto</div>
    </div>
  </div>
  <div class="header-actions">
    <button class="btn-ghost" onclick="exportCSV()">⬇ Exportar</button>
    <button class="btn-primary" onclick="openModal()">+ Añadir negocio</button>
  </div>
</div>

<div class="stats-bar">
  <div class="stat-item">
    <div class="stat-value" id="s-total">0</div>
    <div class="stat-label">Total</div>
  </div>
  <div class="stat-item">
    <div class="stat-value yellow" id="s-llamados">0</div>
    <div class="stat-label">Llamados</div>
  </div>
  <div class="stat-item">
    <div class="stat-value purple" id="s-videos">0</div>
    <div class="stat-label">Vídeo enviado</div>
  </div>
  <div class="stat-item">
    <div class="stat-value green" id="s-cerrados">0</div>
    <div class="stat-label">Cerrados</div>
  </div>
  <div class="stat-item">
    <div class="stat-value accent" id="s-pct-cierre">—</div>
    <div class="stat-label">% Cierre</div>
  </div>
  <div class="stat-item">
    <div class="stat-value purple" id="s-pct-video">—</div>
    <div class="stat-label">Conv. vídeo</div>
  </div>
</div>

<div class="toolbar">
  <button class="btn-ghost active-accent" id="btn-todos" onclick="setFilter('todos')">Todos</button>
  <button class="btn-ghost" id="btn-pendientes" onclick="setFilter('pendientes')">Sin llamar</button>
  <button class="btn-ghost" id="btn-activos" onclick="setFilter('activos')">En proceso</button>
  <button class="btn-ghost" id="btn-cerrados" onclick="setFilter('cerrados')">Cerrados ✅</button>
  <div class="search-box">
    <span class="search-icon">⌕</span>
    <input type="text" placeholder="Buscar negocio..." id="search-input" oninput="renderTable()">
  </div>
</div>

<div class="filter-bar" id="sector-pills">
  <div class="pill active" onclick="setSector('todos', this)">Todos los sectores</div>
  <div class="pill" onclick="setSector('Clínica Dental', this)">Clínica Dental</div>
  <div class="pill" onclick="setSector('Óptica', this)">Óptica</div>
  <div class="pill" onclick="setSector('Estética', this)">Estética</div>
  <div class="pill" onclick="setSector('Inmobiliaria', this)">Inmobiliaria</div>
  <div class="pill" onclick="setSector('Capilar', this)">Capilar</div>
  <div class="pill" onclick="setSector('Cafetería', this)">Cafetería</div>
  <div class="pill" onclick="setSector('Otro', this)">Otro</div>
</div>

<div class="table-wrap">
  <table>
    <thead>
      <tr>
        <th>NEGOCIO</th>
        <th>CONTACTO</th>
        <th>☎ LLAMADO</th>
        <th>🎥 VÍDEO</th>
        <th>🤝 REUNIÓN</th>
        <th>✅ CERRADO</th>
        <th>ESTADO</th>
        <th>PRIORIDAD</th>
        <th>NOTAS</th>
        <th></th>
      </tr>
    </thead>
    <tbody id="table-body"></tbody>
  </table>
  <div class="empty-state" id="empty-state" style="display:none">
    <div class="icon">📭</div>
    <p>No hay negocios aquí todavía.</p>
  </div>
</div>

<!-- MODAL -->
<div class="modal-overlay" id="modal" onclick="closeModal(event)">
  <div class="modal" id="modal-box">
    <div class="modal-header">
      <div class="modal-title" id="modal-title">Añadir negocio</div>
      <button class="modal-close" onclick="closeModal()">✕</button>
    </div>
    <div class="modal-body">
      <input type="hidden" id="edit-id">
      <div class="form-row">
        <div class="form-group">
          <label class="form-label">Nombre del negocio *</label>
          <input class="form-input" id="f-negocio" placeholder="Clínica Dental Pérez">
        </div>
        <div class="form-group">
          <label class="form-label">Sector</label>
          <select class="form-input" id="f-sector">
            <option value="Clínica Dental">Clínica Dental</option>
            <option value="Óptica">Óptica</option>
            <option value="Estética">Estética</option>
            <option value="Inmobiliaria">Inmobiliaria</option>
            <option value="Capilar">Capilar</option>
            <option value="Cafetería">Cafetería</option>
            <option value="Otro">Otro</option>
          </select>
        </div>
      </div>
      <div class="form-row">
        <div class="form-group">
          <label class="form-label">Teléfono</label>
          <input class="form-input" id="f-tel" placeholder="93 XXX XX XX">
        </div>
        <div class="form-group">
          <label class="form-label">Ciudad</label>
          <input class="form-input" id="f-ciudad" placeholder="Barcelona">
        </div>
      </div>
      <div class="form-row">
        <div class="form-group">
          <label class="form-label">Persona de contacto</label>
          <input class="form-input" id="f-contacto" placeholder="Dra. García">
        </div>
        <div class="form-group">
          <label class="form-label">Prioridad</label>
          <select class="form-input" id="f-prioridad">
            <option value="alta">🔥 Alta</option>
            <option value="media" selected>🟡 Media</option>
            <option value="baja">⬇ Baja</option>
          </select>
        </div>
      </div>
      <div class="form-group full">
        <label class="form-label">Notas</label>
        <input class="form-input" id="f-notas" placeholder="Ej: Interesada en contenido de estética facial...">
      </div>
    </div>
    <div class="modal-footer">
      <button class="btn-ghost" onclick="closeModal()">Cancelar</button>
      <button class="btn-primary" onclick="saveNegocio()">Guardar</button>
    </div>
  </div>
</div>

<div class="toast" id="toast">
  <div class="toast-dot"></div>
  <span id="toast-msg">Guardado</span>
</div>

<script>
  let negocios = JSON.parse(localStorage.getItem('crm_negocios') || '[]');
  let currentFilter = 'todos';
  let currentSector = 'todos';
  let editingId = null;

  function save() {
    localStorage.setItem('crm_negocios', JSON.stringify(negocios));
  }

  function getEstado(n) {
    if (n.cerrado) return { label: 'Cerrado ✅', cls: 'estado-cerrado' };
    if (n.reunion) return { label: 'Reunión pactada', cls: 'estado-reunion' };
    if (n.video) return { label: 'Vídeo enviado', cls: 'estado-video' };
    if (n.llamado) return { label: 'Llamada hecha', cls: 'estado-llamado' };
    return { label: 'Por llamar', cls: 'estado-nuevo' };
  }

  function renderStats() {
    const total = negocios.length;
    const llamados = negocios.filter(n => n.llamado || n.video || n.reunion || n.cerrado).length;
    const videos = negocios.filter(n => n.video || n.reunion || n.cerrado).length;
    const cerrados = negocios.filter(n => n.cerrado).length;
    const pctCierre = total > 0 ? Math.round(cerrados / total * 100) + '%' : '—';
    const pctVideo = videos > 0 ? Math.round(cerrados / videos * 100) + '%' : '—';

    document.getElementById('s-total').textContent = total;
    document.getElementById('s-llamados').textContent = llamados;
    document.getElementById('s-videos').textContent = videos;
    document.getElementById('s-cerrados').textContent = cerrados;
    document.getElementById('s-pct-cierre').textContent = pctCierre;
    document.getElementById('s-pct-video').textContent = pctVideo;
  }

  function renderTable() {
    const search = document.getElementById('search-input').value.toLowerCase();
    let filtered = negocios.filter(n => {
      const matchSearch = !search || n.negocio.toLowerCase().includes(search) || (n.contacto||'').toLowerCase().includes(search);
      const matchSector = currentSector === 'todos' || n.sector === currentSector;
      let matchFilter = true;
      if (currentFilter === 'pendientes') matchFilter = !n.llamado && !n.video && !n.reunion && !n.cerrado;
      if (currentFilter === 'activos') matchFilter = (n.llamado || n.video || n.reunion) && !n.cerrado;
      if (currentFilter === 'cerrados') matchFilter = n.cerrado;
      return matchSearch && matchSector && matchFilter;
    });

    const tbody = document.getElementById('table-body');
    document.getElementById('empty-state').style.display = filtered.length === 0 ? 'block' : 'none';

    tbody.innerHTML = filtered.map(n => {
      const estado = getEstado(n);
      const prioClass = n.prioridad === 'alta' ? 'prio-alta' : n.prioridad === 'baja' ? 'prio-baja' : 'prio-media';
      const prioLabel = n.prioridad === 'alta' ? '🔥 Alta' : n.prioridad === 'baja' ? '⬇ Baja' : '🟡 Media';
      return `<tr>
        <td>
          <div class="negocio-cell">
            <span class="negocio-name">${n.negocio}</span>
            <span class="negocio-sector">${n.sector}</span>
            ${n.ciudad ? `<span class="ciudad-tag">${n.ciudad}</span>` : ''}
          </div>
        </td>
        <td>
          <div class="contacto-cell">
            <span class="contacto-name">${n.contacto || '—'}</span>
            <span class="contacto-tel">${n.tel || '—'}</span>
          </div>
        </td>
        <td style="text-align:center">
          <div class="check-item">
            <input type="checkbox" class="custom-check llamada" ${n.llamado ? 'checked' : ''} onchange="toggleCheck('${n.id}','llamado',this.checked)" title="Llamada hecha">
          </div>
        </td>
        <td style="text-align:center">
          <div class="check-item">
            <input type="checkbox" class="custom-check video" ${n.video ? 'checked' : ''} onchange="toggleCheck('${n.id}','video',this.checked)" title="Vídeo enviado">
          </div>
        </td>
        <td style="text-align:center">
          <div class="check-item">
            <input type="checkbox" class="custom-check reunion" ${n.reunion ? 'checked' : ''} onchange="toggleCheck('${n.id}','reunion',this.checked)" title="Reunión pactada">
          </div>
        </td>
        <td style="text-align:center">
          <div class="check-item">
            <input type="checkbox" class="custom-check cerrado" ${n.cerrado ? 'checked' : ''} onchange="toggleCheck('${n.id}','cerrado',this.checked)" title="Cerrado">
          </div>
        </td>
        <td><span class="estado-badge ${estado.cls}">${estado.label}</span></td>
        <td><span class="prio ${prioClass}">${prioLabel}</span></td>
        <td>
          <input class="notas-input" value="${n.notas || ''}" placeholder="Añadir nota..." onchange="updateNotas('${n.id}', this.value)">
        </td>
        <td style="display:flex;gap:6px;padding-top:14px">
          <button class="action-btn" onclick="editNegocio('${n.id}')" title="Editar">✎</button>
          <button class="action-btn del" onclick="deleteNegocio('${n.id}')" title="Eliminar">✕</button>
        </td>
      </tr>`;
    }).join('');
  }

  function toggleCheck(id, field, value) {
    const n = negocios.find(x => x.id === id);
    if (!n) return;
    n[field] = value;
    // Progresión automática de checkboxes
    if (field === 'cerrado' && value) { n.llamado = true; n.video = true; n.reunion = true; }
    if (field === 'reunion' && value) { n.llamado = true; n.video = true; }
    if (field === 'video' && value) { n.llamado = true; }
    save();
    renderTable();
    renderStats();
    showToast(value ? '✅ Actualizado' : 'Desmarcado');
  }

  function updateNotas(id, val) {
    const n = negocios.find(x => x.id === id);
    if (n) { n.notas = val; save(); }
  }

  function openModal(id) {
    editingId = id || null;
    document.getElementById('modal-title').textContent = id ? 'Editar negocio' : 'Añadir negocio';
    if (id) {
      const n = negocios.find(x => x.id === id);
      document.getElementById('f-negocio').value = n.negocio;
      document.getElementById('f-sector').value = n.sector;
      document.getElementById('f-tel').value = n.tel || '';
      document.getElementById('f-ciudad').value = n.ciudad || '';
      document.getElementById('f-contacto').value = n.contacto || '';
      document.getElementById('f-prioridad').value = n.prioridad || 'media';
      document.getElementById('f-notas').value = n.notas || '';
    } else {
      document.getElementById('f-negocio').value = '';
      document.getElementById('f-tel').value = '';
      document.getElementById('f-ciudad').value = 'Barcelona';
      document.getElementById('f-contacto').value = '';
      document.getElementById('f-notas').value = '';
    }
    document.getElementById('modal').classList.add('open');
    setTimeout(() => document.getElementById('f-negocio').focus(), 200);
  }

  function closeModal(e) {
    if (e && e.target !== document.getElementById('modal')) return;
    document.getElementById('modal').classList.remove('open');
    editingId = null;
  }

  function saveNegocio() {
    const negocio = document.getElementById('f-negocio').value.trim();
    if (!negocio) { document.getElementById('f-negocio').focus(); return; }
    if (editingId) {
      const n = negocios.find(x => x.id === editingId);
      n.negocio = negocio;
      n.sector = document.getElementById('f-sector').value;
      n.tel = document.getElementById('f-tel').value;
      n.ciudad = document.getElementById('f-ciudad').value;
      n.contacto = document.getElementById('f-contacto').value;
      n.prioridad = document.getElementById('f-prioridad').value;
      n.notas = document.getElementById('f-notas').value;
    } else {
      negocios.push({
        id: Date.now().toString(),
        negocio,
        sector: document.getElementById('f-sector').value,
        tel: document.getElementById('f-tel').value,
        ciudad: document.getElementById('f-ciudad').value,
        contacto: document.getElementById('f-contacto').value,
        prioridad: document.getElementById('f-prioridad').value,
        notas: document.getElementById('f-notas').value,
        llamado: false, video: false, reunion: false, cerrado: false
      });
    }
    save();
    renderTable();
    renderStats();
    closeModal();
    showToast('💾 Guardado correctamente');
  }

  function editNegocio(id) { openModal(id); }

  function deleteNegocio(id) {
    if (!confirm('¿Eliminar este negocio?')) return;
    negocios = negocios.filter(x => x.id !== id);
    save();
    renderTable();
    renderStats();
    showToast('🗑 Eliminado');
  }

  function setFilter(f) {
    currentFilter = f;
    ['todos','pendientes','activos','cerrados'].forEach(x => {
      document.getElementById('btn-' + x)?.classList.remove('active-accent');
    });
    document.getElementById('btn-' + f)?.classList.add('active-accent');
    renderTable();
  }

  function setSector(s, el) {
    currentSector = s;
    document.querySelectorAll('.pill').forEach(p => p.classList.remove('active'));
    el.classList.add('active');
    renderTable();
  }

  function showToast(msg) {
    const t = document.getElementById('toast');
    document.getElementById('toast-msg').textContent = msg;
    t.classList.add('show');
    setTimeout(() => t.classList.remove('show'), 2200);
  }

  function exportCSV() {
    const rows = [['Negocio','Sector','Ciudad','Teléfono','Contacto','Prioridad','Llamado','Vídeo','Reunión','Cerrado','Estado','Notas']];
    negocios.forEach(n => {
      rows.push([n.negocio, n.sector, n.ciudad||'', n.tel||'', n.contacto||'', n.prioridad,
        n.llamado?'Sí':'No', n.video?'Sí':'No', n.reunion?'Sí':'No', n.cerrado?'Sí':'No',
        getEstado(n).label, n.notas||'']);
    });
    const csv = rows.map(r => r.map(v => `"${v}"`).join(',')).join('\n');
    const a = document.createElement('a');
    a.href = 'data:text/csv;charset=utf-8,\uFEFF' + encodeURIComponent(csv);
    a.download = 'crm_prospeccion.csv';
    a.click();
    showToast('⬇ CSV exportado');
  }

  // Keyboard shortcut
  document.addEventListener('keydown', e => {
    if (e.key === 'Escape') closeModal();
    if (e.key === 'n' && !['INPUT','TEXTAREA','SELECT'].includes(e.target.tagName)) openModal();
  });

  renderTable();
  renderStats();
</script>
</body>
</html>
