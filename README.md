<!DOCTYPE html>
<html lang="pt-BR" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Controle de Termo de Responsabilidade | Almoxarifado & Campo</title>
  
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  
  <!-- Google Fonts: Inter & JetBrains Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">
  
  <!-- FontAwesome for crisp operational icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />

  <!-- SheetJS (XLSX) for native Excel (.xlsx) import/export -->
  <script src="https://cdn.jsdelivr.net/npm/xlsx@0.18.5/dist/xlsx.full.min.js"></script>

  <script>
// ... existing code ... -->
        <!-- Logged Operator Badge & Quick Actions -->
        <div class="flex items-center gap-2 sm:gap-3">
          <!-- Cloud / Sheet Sync Status Indicator -->
          <button onclick="switchTab('integrations')" title="Integração Planilha Automática & E-mail" class="flex items-center gap-1.5 px-2.5 py-1.5 rounded-xl bg-slate-800/80 hover:bg-slate-800 border border-slate-700/80 text-xs text-slate-300 transition">
            <span id="syncDot" class="w-2 h-2 rounded-full bg-emerald-400"></span>
            <span class="hidden md:inline" id="syncLabel">Planilha Local</span>
            <i class="fa-solid fa-table text-emerald-400 ml-0.5"></i>
          </button>

          <!-- Operator Info Pill -->
// ... existing code ... -->
        <button onclick="switchTab('employees')" id="tab-employees" class="tab-btn flex items-center gap-2 px-4 py-2 rounded-xl text-sm font-medium text-slate-300 hover:text-white hover:bg-slate-800/70 transition whitespace-nowrap">
          <i class="fa-solid fa-users text-indigo-400"></i>
          <span>Colaboradores</span>
          <span id="badgeEmpCount" class="ml-1 px-1.5 py-0.5 text-[11px] rounded-full bg-slate-800 text-slate-300 font-mono">0</span>
        </button>

        <button onclick="switchTab('integrations')" id="tab-integrations" class="tab-btn flex items-center gap-2 px-4 py-2 rounded-xl text-sm font-medium text-slate-300 hover:text-white hover:bg-slate-800/70 transition whitespace-nowrap">
          <i class="fa-solid fa-file-excel text-emerald-400"></i>
          <span>Planilha & E-mail Auto</span>
          <span id="badgePendingSync" class="hidden ml-1 px-1.5 py-0.5 text-[11px] rounded-full bg-amber-500/20 text-amber-300 border border-amber-500/30 font-mono">0</span>
        </button>
      </nav>
    </div>
  </header>

  <!-- Main Content Container -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6">

    <!-- ========================================================= -->
    <!-- VIEW 1: DASHBOARD & MONITORAMENTO DE PRAZOS (7 DIAS)      -->
    <!-- ========================================================= -->
    <section id="view-dashboard" class="space-y-6">
      
      <!-- KPI Summary Cards -->
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4">
        <!-- Card 1: Termos Ativos -->
        <div class="bg-slate-900 border border-slate-800 rounded-2xl p-4 sm:p-5 shadow-sm relative overflow-hidden">
          <div class="flex items-center justify-between">
            <span class="text-xs font-medium text-slate-400 uppercase tracking-wider">Termos Ativos</span>
            <div class="w-8 h-8 rounded-xl bg-indigo-500/10 text-indigo-400 flex items-center justify-center">
              <i class="fa-solid fa-clipboard-check"></i>
            </div>
          </div>
          <div class="mt-3 flex items-baseline gap-2">
            <span id="kpiActive" class="text-2xl sm:text-3xl font-bold text-white font-mono">0</span>
            <span class="text-xs text-slate-400">em campo</span>
          </div>
          <div class="mt-1 text-[11px] text-slate-500">Prazo padrão: 7 dias corridos</div>
        </div>

        <!-- Card 2: Vencendo Hoje / Próximos (<= 2 dias) -->
        <div class="bg-slate-900 border border-amber-500/20 rounded-2xl p-4 sm:p-5 shadow-sm relative overflow-hidden">
          <div class="flex items-center justify-between">
            <span class="text-xs font-medium text-amber-400/90 uppercase tracking-wider">Alerta Prazo</span>
            <div class="w-8 h-8 rounded-xl bg-amber-500/10 text-amber-400 flex items-center justify-center">
              <i class="fa-solid fa-clock"></i>
            </div>
          </div>
          <div class="mt-3 flex items-baseline gap-2">
            <span id="kpiWarning" class="text-2xl sm:text-3xl font-bold text-amber-400 font-mono">0</span>
            <span class="text-xs text-amber-300/70">vencem em ≤ 2d</span>
          </div>
          <div class="mt-1 text-[11px] text-slate-500">Cobrar devolução preventiva</div>
        </div>

        <!-- Card 3: Atrasados (> 7 dias) -->
        <div class="bg-slate-900 border border-rose-500/20 rounded-2xl p-4 sm:p-5 shadow-sm relative overflow-hidden">
          <div class="flex items-center justify-between">
            <span class="text-xs font-medium text-rose-400/90 uppercase tracking-wider">Atrasados</span>
            <div class="w-8 h-8 rounded-xl bg-rose-500/10 text-rose-400 flex items-center justify-center">
              <i class="fa-solid fa-triangle-exclamation"></i>
            </div>
          </div>
          <div class="mt-3 flex items-baseline gap-2">
            <span id="kpiOverdue" class="text-2xl sm:text-3xl font-bold text-rose-400 font-mono">0</span>
            <span class="text-xs text-rose-300/70">&gt; 7 dias</span>
          </div>
          <div class="mt-1 text-[11px] text-slate-500">Pendência crítica de campo</div>
        </div>

        <!-- Card 4: Valor Total em Campo -->
        <div class="bg-slate-900 border border-emerald-500/20 rounded-2xl p-4 sm:p-5 shadow-sm relative overflow-hidden">
          <div class="flex items-center justify-between">
            <span class="text-xs font-medium text-emerald-400/90 uppercase tracking-wider">Valor em Campo</span>
            <div class="w-8 h-8 rounded-xl bg-emerald-500/10 text-emerald-400 flex items-center justify-center">
              <i class="fa-solid fa-brazilian-real-sign"></i>
            </div>
          </div>
          <div class="mt-3">
            <span id="kpiTotalValue" class="text-xl sm:text-2xl font-bold text-emerald-400 font-mono block truncate">R$ 0,00</span>
          </div>
          <div class="mt-1 text-[11px] text-slate-500">Soma das reservas ativas</div>
        </div>
      </div>

      <!-- Filter Bar & Actions -->
      <div class="bg-slate-900 border border-slate-800 rounded-2xl p-4 flex flex-col lg:flex-row gap-3 justify-between items-stretch lg:items-center">
        <!-- Search Input -->
        <div class="relative flex-1">
          <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400 text-sm"></i>
          <input 
            type="text" 
            id="dashboardSearch" 
            oninput="renderDashboard()"
            placeholder="Buscar por colaborador, matrícula, nº reserva ou item..." 
            class="w-full bg-slate-950 border border-slate-800 focus:border-indigo-500 focus:ring-1 focus:ring-indigo-500 rounded-xl pl-10 pr-4 py-2.5 text-sm text-white placeholder-slate-500 outline-none transition"
          />
        </div>

        <!-- Status Filter Pills & Export -->
        <div class="flex flex-wrap items-center gap-2">
          <select id="statusFilter" onchange="renderDashboard()" class="bg-slate-950 border border-slate-800 focus:border-indigo-500 rounded-xl px-3.5 py-2.5 text-sm text-slate-200 outline-none">
            <option value="ALL">Todos os Status</option>
            <option value="ACTIVE">Todos em Campo (Ativos)</option>
            <option value="ON_TIME">No Prazo</option>
            <option value="WARNING">Vence Hoje / Em Breve</option>
            <option value="OVERDUE">Atrasados (&gt; 7 dias)</option>
            <option value="RETURNED">Devolvidos / Baixados</option>
          </select>

          <button onclick="exportExcelXLSX()" class="flex items-center gap-2 bg-emerald-600/20 hover:bg-emerald-600/30 text-emerald-300 border border-emerald-500/30 px-3.5 py-2.5 rounded-xl text-sm font-medium transition" title="Exportar Planilha Excel (.xlsx) estruturada para PROCV/PROCX">
            <i class="fa-solid fa-file-excel text-emerald-400"></i>
            <span class="hidden sm:inline">Excel (.XLSX)</span>
          </button>

          <button onclick="openEmailReportQuick()" class="flex items-center gap-2 bg-sky-600/20 hover:bg-sky-600/30 text-sky-300 border border-sky-500/30 px-3.5 py-2.5 rounded-xl text-sm font-medium transition" title="Gerar E-mail com Nomes e Datas">
            <i class="fa-solid fa-envelope-open-text text-sky-400"></i>
            <span class="hidden sm:inline">Gerar E-mail</span>
          </button>

          <button onclick="switchTab('newTerm')" class="flex items-center gap-2 bg-indigo-600 hover:bg-indigo-500 text-white px-4 py-2.5 rounded-xl text-sm font-semibold shadow-lg shadow-indigo-600/20 transition">
            <i class="fa-solid fa-plus"></i>
            <span>Novo Termo</span>
          </button>
        </div>
      </div>

      <!-- Terms List / Table -->
      <div id="termsListContainer" class="space-y-3">
        <!-- Populated dynamically via JS -->
      </div>
    </section>

    <!-- ========================================================= -->
    <!-- VIEW 2: NOVO TERMO DE RESPONSABILIDADE ELETRÔNICO         -->
    <!-- ========================================================= -->
    <section id="view-newTerm" class="hidden max-w-4xl mx-auto space-y-6">
      
      <div class="flex items-center justify-between">
        <div>
          <h2 class="text-xl font-bold text-white flex items-center gap-2">
            <i class="fa-solid fa-file-signature text-indigo-400"></i>
            Emissão de Termo de Responsabilidade
          </h2>
          <p class="text-sm text-slate-400">Substituição eletrônica da ficha de retirada. Prazo automático de <strong class="text-emerald-400">7 dias corridos</strong>.</p>
        </div>
        <button onclick="resetTermForm()" class="text-xs text-slate-400 hover:text-white bg-slate-800 px-3 py-2 rounded-xl border border-slate-700 transition">
          <i class="fa-solid fa-rotate-left mr-1"></i> Limpar Formulário
        </button>
      </div>

      <form id="newTermForm" onsubmit="submitNewTerm(event)" class="space-y-6">
        
        <!-- Step 1: Identificação do Colaborador -->
        <div class="bg-slate-900 border border-slate-800 rounded-2xl p-5 space-y-4">
          <div class="flex items-center justify-between border-b border-slate-800 pb-3">
            <h3 class="text-sm font-bold uppercase tracking-wider text-indigo-400 flex items-center gap-2">
              <span class="w-6 h-6 rounded-full bg-indigo-500/20 text-indigo-400 flex items-center justify-center text-xs">1</span>
              Dados do Colaborador (Retirada)
            </h3>
            <button type="button" onclick="openModal('quickEmployeeModal')" class="text-xs font-medium text-emerald-400 hover:text-emerald-300 flex items-center gap-1 bg-emerald-500/10 px-2.5 py-1.5 rounded-lg border border-emerald-500/20 transition">
              <i class="fa-solid fa-user-plus"></i> Cadastrar Novo
            </button>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-12 gap-4">
            <!-- Busca / Matrícula -->
            <div class="md:col-span-4 relative">
              <label class="block text-xs font-medium text-slate-300 mb-1.5">Matrícula (Puxa automático) *</label>
              <div class="relative">
                <input 
                  type="text" 
                  id="termMat" 
                  required
                  autocomplete="off"
                  oninput="handleEmployeeLookup(this.value, 'mat')"
                  placeholder="Ex: 38894" 
                  class="w-full bg-slate-950 border border-slate-700 focus:border-indigo-500 rounded-xl px-3.5 py-2.5 text-sm font-mono text-white placeholder-slate-500 outline-none"
                />
                <i class="fa-solid fa-id-badge absolute right-3.5 top-1/2 -translate-y-1/2 text-slate-500"></i>
              </div>
              <!-- Autocomplete dropdown -->
              <div id="empSuggestions" class="hidden absolute z-20 left-0 right-0 mt-1 bg-slate-800 border border-slate-700 rounded-xl shadow-2xl max-h-48 overflow-y-auto"></div>
            </div>

            <!-- Nome Completo -->
            <div class="md:col-span-5 relative">
              <label class="block text-xs font-medium text-slate-300 mb-1.5">Nome do Colaborador *</label>
              <input 
                type="text" 
                id="termName" 
                required
                autocomplete="off"
                oninput="handleEmployeeLookup(this.value, 'name')"
                placeholder="Digite o nome ou busque..." 
                class="w-full bg-slate-950 border border-slate-700 focus:border-indigo-500 rounded-xl px-3.5 py-2.5 text-sm text-white placeholder-slate-500 outline-none"
              />
            </div>

            <!-- Setor / Equipe -->
            <div class="md:col-span-3">
              <label class="block text-xs font-medium text-slate-300 mb-1.5">Setor / Área</label>
              <input 
                type="text" 
                id="termSector" 
                placeholder="Ex: Manutenção" 
                class="w-full bg-slate-950 border border-slate-700 focus:border-indigo-500 rounded-xl px-3.5 py-2.5 text-sm text-white placeholder-slate-500 outline-none"
              />
            </div>
          </div>
        </div>

        <!-- Step 2: Dados da Reserva e Prazo de 7 Dias -->
        <div class="bg-slate-900 border border-slate-800 rounded-2xl p-5 space-y-4">
          <div class="border-b border-slate-800 pb-3">
            <h3 class="text-sm font-bold uppercase tracking-wider text-indigo-400 flex items-center gap-2">
              <span class="w-6 h-6 rounded-full bg-indigo-500/20 text-indigo-400 flex items-center justify-center text-xs">2</span>
              Dados da Reserva & Controle de 7 Dias
            </h3>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
            <!-- Número da Reserva -->
            <div>
              <label class="block text-xs font-medium text-slate-300 mb-1.5">Nº da Reserva (SAP / Sistema) *</label>
              <input 
                type="text" 
                id="termReserva" 
                required
                placeholder="Ex: 00459281" 
                class="w-full bg-slate-950 border border-slate-700 focus:border-indigo-500 rounded-xl px-3.5 py-2.5 text-sm font-mono text-white placeholder-slate-500 outline-none"
              />
            </div>

            <!-- Data/Hora Retirada -->
            <div>
              <label class="block text-xs font-medium text-slate-300 mb-1.5">Data/Hora da Retirada *</label>
              <input 
                type="datetime-local" 
                id="termPickupDate" 
                required
                onchange="updateDueDatePreview()"
                class="w-full bg-slate-950 border border-slate-700 focus:border-indigo-500 rounded-xl px-3.5 py-2.5 text-sm text-white outline-none"
              />
            </div>

            <!-- Previsão Automática de Devolução (+7 dias) -->
            <div>
              <label class="block text-xs font-medium text-emerald-400 mb-1.5">Prazo Limite (+7 Dias Corridos)</label>
              <div class="w-full bg-emerald-950/30 border border-emerald-500/30 rounded-xl px-3.5 py-2.5 text-sm font-mono font-bold text-emerald-400 flex items-center justify-between">
                <span id="termDueDateDisplay">--/--/----</span>
                <i class="fa-solid fa-calendar-check"></i>
              </div>
            </div>
          </div>

          <!-- Local / Frente de Serviço (Opcional) -->
          <div>
            <label class="block text-xs font-medium text-slate-300 mb-1.5">Destino / Frente de Trabalho / OS (Opcional)</label>
            <input 
              type="text" 
              id="termLocation" 
              placeholder="Ex: Frente 03 - Manutenção Preventiva Colhedora / OS 99812" 
              class="w-full bg-slate-950 border border-slate-700 focus:border-indigo-500 rounded-xl px-3.5 py-2.5 text-sm text-white placeholder-slate-500 outline-none"
            />
          </div>
        </div>

        <!-- Step 3: Materiais / Itens que foram para o Campo -->
        <div class="bg-slate-900 border border-slate-800 rounded-2xl p-5 space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-2 border-b border-slate-800 pb-3">
            <h3 class="text-sm font-bold uppercase tracking-wider text-indigo-400 flex items-center gap-2">
              <span class="w-6 h-6 rounded-full bg-indigo-500/20 text-indigo-400 flex items-center justify-center text-xs">3</span>
              Materiais Retirados para Campo
            </h3>
            <button type="button" onclick="addItemRow()" class="text-xs font-semibold bg-indigo-600 hover:bg-indigo-500 text-white px-3 py-2 rounded-xl flex items-center gap-1.5 transition shadow-md shadow-indigo-600/20">
              <i class="fa-solid fa-plus"></i> Adicionar Item
            </button>
          </div>

          <!-- Dynamic Items Container -->
          <div id="itemsContainer" class="space-y-3">
            <!-- Item rows injected via JS -->
          </div>

          <!-- Total Summary Bar -->
          <div class="bg-slate-950 border border-slate-800 rounded-xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-2">
            <div class="text-xs text-slate-400">
              Total de itens na reserva: <strong id="formTotalItems" class="text-white font-mono">0</strong>
            </div>
            <div class="flex items-baseline gap-2">
              <span class="text-xs uppercase tracking-wider text-slate-400 font-semibold">Valor Total do Termo:</span>
              <span id="formGrandTotal" class="text-xl sm:text-2xl font-bold font-mono text-emerald-400">R$ 0,00</span>
            </div>
          </div>
        </div>

        <!-- Step 4: Termo Jurídico & Assinatura Eletrônica -->
        <div class="bg-slate-900 border border-slate-800 rounded-2xl p-5 space-y-4">
          <div class="border-b border-slate-800 pb-3">
            <h3 class="text-sm font-bold uppercase tracking-wider text-indigo-400 flex items-center gap-2">
              <span class="w-6 h-6 rounded-full bg-indigo-500/20 text-indigo-400 flex items-center justify-center text-xs">4</span>
              Declaração & Assinatura Eletrônica do Colaborador
            </h3>
          </div>

          <!-- Texto do Termo -->
          <div class="bg-slate-950/80 border border-slate-800 rounded-xl p-3.5 text-xs text-slate-300 leading-relaxed space-y-1.5">
            <p class="font-semibold text-white"><i class="fa-solid fa-scale-balanced text-indigo-400 mr-1.5"></i>TERMO DE RESPONSABILIDADE DE MATERIAIS:</p>
            <p>
              Declaro ter recebido do Almoxarifado os materiais descritos acima em perfeitas condições de uso, assumindo total responsabilidade pela sua guarda, conservação e correta aplicação em campo. Comprometo-me a efetuar a devolução dos itens sobressalentes/retornáveis ou a devida prestação de contas no prazo máximo de <strong>7 (sete) dias corridos</strong> a contar desta data, estando ciente das normas internas da empresa em caso de extravio ou não devolução injustificada.
            </p>
            <p class="text-[11px] text-slate-400 pt-1">
              Liberado por: <strong class="text-slate-200" id="termFormOperatorLabel">Fransualdos (Mat: 0206042677)</strong>
            </p>
          </div>

          <!-- Signature Pad -->
          <div>
            <div class="flex items-center justify-between mb-2">
              <label class="text-xs font-medium text-slate-300">Assine no quadro abaixo (use o dedo no celular ou o mouse) *</label>
              <button type="button" onclick="clearSignature()" class="text-xs text-rose-400 hover:text-rose-300 bg-rose-500/10 border border-rose-500/20 px-2.5 py-1 rounded-lg transition">
                <i class="fa-solid fa-eraser mr-1"></i> Limpar Assinatura
              </button>
            </div>
            
            <div class="relative rounded-xl border-2 border-dashed border-slate-700 bg-slate-950 overflow-hidden">
              <canvas id="signatureCanvas" class="w-full h-44 sm:h-48 block"></canvas>
              <div id="signaturePlaceholder" class="pointer-events-none absolute inset-0 flex flex-col items-center justify-center text-slate-600">
                <i class="fa-solid fa-signature text-3xl mb-1 opacity-50"></i>
                <span class="text-xs">Assinatura do Colaborador aqui</span>
              </div>
            </div>
          </div>

          <!-- Submit Button -->
          <div class="pt-2 flex flex-col sm:flex-row gap-3 justify-end">
            <button type="button" onclick="switchTab('dashboard')" class="px-5 py-3 rounded-xl border border-slate-700 text-slate-300 hover:bg-slate-800 text-sm font-medium transition">
              Cancelar
            </button>
            <button type="submit" class="px-6 py-3 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-sm font-bold shadow-lg shadow-emerald-600/20 flex items-center justify-center gap-2 transition">
              <i class="fa-solid fa-check-double"></i>
              <span>Registrar Termo & Iniciar Contagem (7 Dias)</span>
            </button>
          </div>
        </div>

      </form>
    </section>

    <!-- ========================================================= -->
    <!-- VIEW 3: BASE DE COLABORADORES                             -->
    <!-- ========================================================= -->
    <section id="view-employees" class="hidden max-w-5xl mx-auto space-y-6">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
        <div>
          <h2 class="text-xl font-bold text-white flex items-center gap-2">
            <i class="fa-solid fa-users-gear text-indigo-400"></i>
            Base de Colaboradores
          </h2>
          <p class="text-sm text-slate-400">Cadastre colaboradores para autocompletar matrícula, nome e setor na hora da retirada.</p>
        </div>
        <button onclick="openModal('quickEmployeeModal')" class="bg-indigo-600 hover:bg-indigo-500 text-white px-4 py-2.5 rounded-xl text-sm font-semibold flex items-center gap-2 shadow-lg shadow-indigo-600/20 self-start sm:self-auto transition">
          <i class="fa-solid fa-user-plus"></i>
          <span>Novo Colaborador</span>
        </button>
      </div>

      <!-- Search Employees -->
      <div class="bg-slate-900 border border-slate-800 rounded-2xl p-4">
        <div class="relative">
          <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400 text-sm"></i>
          <input 
            type="text" 
            id="employeeSearch" 
            oninput="renderEmployeesList()"
            placeholder="Filtrar colaboradores por nome, matrícula ou setor..." 
            class="w-full bg-slate-950 border border-slate-800 focus:border-indigo-500 rounded-xl pl-10 pr-4 py-2.5 text-sm text-white placeholder-slate-500 outline-none"
          />
        </div>
      </div>

      <!-- Employees Grid -->
      <div id="employeesGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
        <!-- Populated dynamically -->
      </div>
    </section>

    <!-- ========================================================= -->
    <!-- VIEW 4: INTEGRAÇÃO PLANILHA AUTOMÁTICA & GERADOR E-MAIL   -->
    <!-- ========================================================= -->
    <section id="view-integrations" class="hidden max-w-6xl mx-auto space-y-6">
      
      <!-- Header -->
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
        <div>
          <h2 class="text-xl font-bold text-white flex items-center gap-2">
            <i class="fa-solid fa-arrows-rotate text-emerald-400"></i>
            Automação de Planilha (Excel / Sheets) & E-mail
          </h2>
          <p class="text-sm text-slate-400">Elimine a digitação manual: alimente sua planilha automaticamente ao assinar e dispare o e-mail com nomes e datas.</p>
        </div>
        <button onclick="openModal('setupGuideModal')" class="bg-indigo-600 hover:bg-indigo-500 text-white px-4 py-2.5 rounded-xl text-xs font-bold flex items-center gap-2 shadow-lg shadow-indigo-600/20 self-start sm:self-auto transition">
          <i class="fa-solid fa-book-open"></i>
          <span>Guia Rápido: Conectar Excel / Google Sheets (2 min)</span>
        </button>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
        
        <!-- LEFT COLUMN: GERADOR AUTOMÁTICO DE E-MAIL (NOMES + DATAS) -->
        <div class="lg:col-span-7 bg-slate-900 border border-slate-800 rounded-2xl p-5 space-y-4 flex flex-col">
          <div class="flex flex-wrap items-center justify-between gap-2 border-b border-slate-800 pb-3">
            <h3 class="text-sm font-bold uppercase tracking-wider text-sky-400 flex items-center gap-2">
              <i class="fa-solid fa-envelope-circle-check"></i>
              Gerador de E-mail (Nomes & Datas)
            </h3>
            <div class="flex items-center gap-2">
              <select id="emailFilterSelect" onchange="generateEmailPreview()" class="bg-slate-950 border border-slate-700 rounded-xl px-3 py-1.5 text-xs text-white outline-none focus:border-sky-500">
                <option value="ACTIVE">Todos Ativos em Campo</option>
                <option value="TODAY">Assinados Hoje</option>
                <option value="WARNING_OVERDUE">Vencendo Hoje + Atrasados</option>
                <option value="OVERDUE">Somente Atrasados (&gt; 7 dias)</option>
              </select>
            </div>
          </div>

          <!-- Destinatários & Assunto -->
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-[11px] font-medium text-slate-400 mb-1">E-mail(s) Destinatário(s) Padrão</label>
              <input 
                type="text" 
                id="emailRecipientsInput" 
                onchange="saveAutomationSettings()"
                placeholder="ex: supervisao@empresa.com.br; pcm@empresa.com.br" 
                class="w-full bg-slate-950 border border-slate-700 focus:border-sky-500 rounded-xl px-3 py-2 text-xs text-white placeholder-slate-500 outline-none"
              />
            </div>
            <div>
              <label class="block text-[11px] font-medium text-slate-400 mb-1">Assunto do E-mail</label>
              <input 
                type="text" 
                id="emailSubjectInput" 
                oninput="updateMailtoLinkOnly()"
                value="Controle de Termos de Responsabilidade (Prazo 7 Dias)" 
                class="w-full bg-slate-950 border border-slate-700 focus:border-sky-500 rounded-xl px-3 py-2 text-xs text-white outline-none"
              />
            </div>
          </div>

          <!-- Visual Preview of Clean Table (Names + Dates) -->
          <div class="space-y-1.5 flex-1 flex flex-col">
            <div class="flex items-center justify-between">
              <span class="text-xs font-medium text-slate-300">Prévia da Relação (Nomes, Reservas e Datas de 7 Dias):</span>
              <span id="emailRecordCount" class="text-[11px] font-mono text-sky-400">0 registros</span>
            </div>

            <div id="emailRichPreviewBox" class="bg-slate-950 border border-slate-800 rounded-xl p-3.5 overflow-x-auto max-h-72 overflow-y-auto text-xs">
              <!-- Populated dynamically with clean table -->
            </div>
          </div>

          <!-- Action Buttons: Copy Rich Table / Copy Text / Open Outlook/Mailto -->
          <div class="pt-2 border-t border-slate-800 flex flex-wrap items-center justify-between gap-2">
            <div class="flex flex-wrap gap-2">
              <button type="button" onclick="copyEmailRichTable()" class="px-3.5 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-700 text-white text-xs font-semibold flex items-center gap-1.5 transition" title="Cola como tabela formatada direto no Outlook ou Gmail">
                <i class="fa-solid fa-table-cells text-emerald-400"></i>
                <span>Copiar Tabela p/ Outlook</span>
              </button>
              <button type="button" onclick="copyEmailPlainText()" class="px-3.5 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-700 text-slate-200 text-xs font-semibold flex items-center gap-1.5 transition">
                <i class="fa-regular fa-copy text-indigo-400"></i>
                <span>Copiar Texto</span>
              </button>
            </div>

            <a id="btnOpenMailClient" href="#" target="_blank" class="px-4 py-2.5 rounded-xl bg-sky-600 hover:bg-sky-500 text-white text-xs font-bold shadow-lg shadow-sky-600/20 flex items-center gap-2 transition">
              <i class="fa-solid fa-paper-plane"></i>
              <span>Abrir no E-mail / Outlook</span>
            </a>
          </div>
        </div>

        <!-- RIGHT COLUMN: WEBHOOK PLANILHA AUTOMÁTICA & EXCEL PROCV -->
        <div class="lg:col-span-5 space-y-6">
          
          <!-- Card A: Webhook Automático ao Assinar -->
          <div class="bg-slate-900 border border-slate-800 rounded-2xl p-5 space-y-4">
            <div class="flex items-center justify-between border-b border-slate-800 pb-3">
              <h3 class="text-sm font-bold uppercase tracking-wider text-emerald-400 flex items-center gap-2">
                <i class="fa-solid fa-bolt"></i>
                Alimentação Automática da Planilha
              </h3>
              <span id="webhookStatusBadge" class="text-[11px] font-mono px-2 py-0.5 rounded bg-slate-800 text-slate-400">Não configurado</span>
            </div>

            <p class="text-xs text-slate-400 leading-relaxed">
              Cole a URL do Webhook do <strong class="text-slate-200">Power Automate (Excel OneDrive/SharePoint)</strong> ou <strong class="text-slate-200">Google Apps Script (Google Sheets)</strong>. Toda assinatura eletrônica enviará a linha automaticamente para a planilha.
            </p>

            <div>
              <label class="block text-[11px] font-medium text-slate-300 mb-1">URL do Webhook (POST JSON)</label>
              <input 
                type="url" 
                id="sheetWebhookUrlInput" 
                placeholder="https://prod-xx.brazilsouth.logic.azure.com:443/..." 
                class="w-full bg-slate-950 border border-slate-700 focus:border-emerald-500 rounded-xl px-3.5 py-2.5 text-xs font-mono text-white placeholder-slate-600 outline-none"
              />
            </div>

            <div class="flex items-center justify-between gap-2">
              <label class="flex items-center gap-2 text-xs text-slate-300 cursor-pointer">
                <input type="checkbox" id="autoOpenEmailOnSign" onchange="saveAutomationSettings()" class="rounded bg-slate-950 border-slate-700 text-indigo-600 focus:ring-indigo-500" />
                <span>Abrir rascunho de e-mail logo após assinar</span>
              </label>
            </div>

            <div class="flex flex-wrap gap-2 pt-1">
              <button type="button" onclick="saveAutomationSettings(true)" class="flex-1 px-4 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-bold shadow-lg shadow-emerald-600/20 transition">
                Salvar & Testar Conexão
              </button>
              <button type="button" onclick="syncAllPendingTermsToWebhook()" class="px-3.5 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-700 text-xs font-semibold text-amber-300 flex items-center gap-1.5 transition" title="Reenviar termos pendentes">
                <i class="fa-solid fa-rotate"></i> Reenviar Pendentes
              </button>
            </div>

            <!-- Sync Log Mini List -->
            <div class="pt-2 border-t border-slate-800">
              <div class="flex items-center justify-between mb-2">
                <span class="text-[11px] font-bold uppercase tracking-wider text-slate-400">Últimos Envios para Planilha</span>
                <span id="syncStatsSummary" class="text-[11px] font-mono text-slate-400">0/0 sincronizados</span>
              </div>
              <div id="webhookSyncLogList" class="space-y-1.5 max-h-36 overflow-y-auto text-xs">
                <!-- Populated dynamically -->
              </div>
            </div>
          </div>

          <!-- Card B: Cruzamento Excel (.XLSX) PROCV / PROCX & Importação -->
          <div class="bg-slate-900 border border-slate-800 rounded-2xl p-5 space-y-3">
            <h3 class="text-sm font-bold uppercase tracking-wider text-indigo-400 flex items-center gap-2 border-b border-slate-800 pb-2.5">
              <i class="fa-solid fa-file-excel"></i>
              Cruzamento Excel (.XLSX) & Importação
            </h3>
            <p class="text-xs text-slate-400">
              Exporte a pasta de trabalho completa com 3 abas prontas (<code class="text-slate-300">Resumo_Emails</code>, <code class="text-slate-300">Base_PROCV_Itens</code> e <code class="text-slate-300">Colaboradores</code>) ou importe sua base do Excel.
            </p>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 pt-1">
              <button type="button" onclick="exportExcelXLSX()" class="px-3.5 py-2.5 rounded-xl bg-emerald-600/20 hover:bg-emerald-600/30 border border-emerald-500/30 text-emerald-300 text-xs font-bold flex items-center justify-center gap-2 transition">
                <i class="fa-solid fa-download"></i> Baixar Excel (.XLSX)
              </button>

              <label class="px-3.5 py-2.5 rounded-xl bg-indigo-600/20 hover:bg-indigo-600/30 border border-indigo-500/30 text-indigo-300 text-xs font-bold flex items-center justify-center gap-2 cursor-pointer transition">
                <i class="fa-solid fa-upload"></i> Importar Planilha Base
                <input type="file" accept=".xlsx,.xls,.csv" onchange="importExcelBaseFile(event)" class="hidden" />
              </label>
            </div>
            <div class="pt-1 flex justify-between items-center text-[11px] text-slate-500">
              <span>Backup completo do sistema:</span>
              <div class="flex gap-3">
                <button type="button" onclick="exportJSONBackup()" class="text-slate-400 hover:text-white underline">Salvar JSON</button>
                <label class="text-slate-400 hover:text-white underline cursor-pointer">
                  Restaurar JSON
                  <input type="file" accept=".json" onchange="importJSONBackup(event)" class="hidden" />
                </label>
              </div>
            </div>
          </div>

        </div>
      </div>
    </section>

  </main>

  <!-- ========================================================= -->
  <!-- MODAL 1: VISUALIZAR COMPROVANTE / DETALHES DO TERMO       -->
  <!-- ========================================================= -->
  <div id="termDetailModal" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-sm flex items-center justify-center p-3 sm:p-4 overflow-y-auto">
    <div class="bg-slate-900 border border-slate-700 rounded-2xl max-w-3xl w-full shadow-2xl overflow-hidden my-auto">
      
      <!-- Modal Top Actions (No Print) -->
      <div class="no-print bg-slate-850 px-5 py-3.5 border-b border-slate-800 flex flex-wrap items-center justify-between gap-2">
        <div class="flex items-center gap-2">
          <span class="text-xs font-bold uppercase tracking-wider text-slate-400">Comprovante Eletrônico</span>
          <span id="modalSheetSyncBadge" class="text-[11px] font-mono px-2 py-0.5 rounded bg-slate-800 text-slate-300">Local</span>
        </div>
        <div class="flex items-center gap-2">
          <button id="btnModalEmailSingle" class="px-3 py-1.5 rounded-xl bg-sky-600 hover:bg-sky-500 text-white text-xs font-semibold flex items-center gap-1.5 transition">
            <i class="fa-solid fa-envelope text-xs"></i> E-mail
          </button>
          <button id="btnModalWhatsApp" class="px-3 py-1.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-semibold flex items-center gap-1.5 transition">
            <i class="fa-brands fa-whatsapp text-sm"></i> WhatsApp
          </button>
          <button onclick="window.print()" class="px-3 py-1.5 rounded-xl bg-slate-700 hover:bg-slate-600 text-white text-xs font-semibold flex items-center gap-1.5 transition">
            <i class="fa-solid fa-print"></i> Imprimir
          </button>
          <button onclick="closeModal('termDetailModal')" class="w-8 h-8 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-300 flex items-center justify-center transition">
            <i class="fa-solid fa-xmark"></i>
          </button>
        </div>
      </div>

      <!-- Printable Receipt Content -->
      <div id="printArea" class="p-5 sm:p-7 space-y-5 print-dark-override">
        <!-- Header Receipt -->
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 border-b border-slate-800 pb-4">
          <div>
            <div class="text-xs font-mono text-indigo-400 font-semibold">TERMO DE RESPONSABILIDADE DE MATERIAIS</div>
            <h3 class="text-xl font-bold text-white mt-0.5">Reserva #<span id="modalReserva">---</span></h3>
            <p class="text-xs text-slate-400">ID Registro: <span id="modalTermId" class="font-mono">---</span></p>
          </div>
          <div id="modalStatusBadge" class="self-start sm:self-center">
            <!-- Status badge injected -->
          </div>
        </div>

        <!-- Info Grid -->
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 bg-slate-950/60 border border-slate-800 rounded-xl p-4 text-sm">
          <div>
            <span class="text-xs text-slate-400 block">Colaborador Responsável</span>
            <strong class="text-white text-base" id="modalEmpName">---</strong>
            <div class="text-xs text-slate-300 font-mono mt-0.5">
              Matrícula: <span id="modalEmpMat">---</span> • Setor: <span id="modalEmpSector">---</span>
            </div>
          </div>
          <div class="sm:text-right">
            <span class="text-xs text-slate-400 block">Datas & Prazo (7 Dias)</span>
            <div class="text-xs text-slate-300 mt-0.5">Retirada: <strong class="text-white font-mono" id="modalPickupDate">---</strong></div>
            <div class="text-xs text-emerald-400 mt-0.5">Limite Devolução: <strong class="font-mono" id="modalDueDate">---</strong></div>
          </div>
          <div class="sm:col-span-2 border-t border-slate-800/80 pt-2.5 flex flex-wrap justify-between gap-2 text-xs text-slate-400">
            <span>Destino/OS: <strong class="text-slate-200" id="modalLocation">Não informado</strong></span>
            <span>Operador Almoxarifado: <strong class="text-slate-200" id="modalOperator">---</strong></span>
          </div>
        </div>

        <!-- Items Table -->
        <div>
          <h4 class="text-xs font-bold uppercase tracking-wider text-slate-400 mb-2">Relação de Materiais Entregues</h4>
          <div class="overflow-x-auto border border-slate-800 rounded-xl">
            <table class="w-full text-left text-xs">
              <thead class="bg-slate-950 text-slate-400 border-b border-slate-800">
                <tr>
                  <th class="py-2.5 px-3">Cód.</th>
                  <th class="py-2.5 px-3">Descrição do Material</th>
                  <th class="py-2.5 px-3 text-center">Qtd</th>
                  <th class="py-2.5 px-3 text-right">Vlr. Unit.</th>
                  <th class="py-2.5 px-3 text-right">Subtotal</th>
                </tr>
              </thead>
              <tbody id="modalItemsBody" class="divide-y divide-slate-800/70">
                <!-- Items injected -->
              </tbody>
              <tfoot class="bg-slate-950 font-bold text-sm">
                <tr>
                  <td colspan="4" class="py-3 px-3 text-right text-slate-300">VALOR TOTAL DO TERMO:</td>
                  <td class="py-3 px-3 text-right font-mono text-emerald-400" id="modalTotalValue">R$ 0,00</td>
                </tr>
              </tfoot>
            </table>
          </div>
        </div>

        <!-- Return Info (If Returned) -->
        <div id="modalReturnBox" class="hidden bg-emerald-950/30 border border-emerald-500/30 rounded-xl p-3.5 text-xs text-emerald-300">
          <div class="font-bold flex items-center gap-1.5 mb-1">
            <i class="fa-solid fa-circle-check"></i> TERMO BAIXADO / DEVOLVIDO
          </div>
          <div>Data da Baixa: <strong id="modalReturnedAt" class="font-mono">---</strong> por <strong id="modalReturnedBy">---</strong></div>
          <div class="mt-1">Observação: <span id="modalReturnNotes">---</span></div>
        </div>

        <!-- Legal & Signature -->
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 items-center pt-2 border-t border-slate-800">
          <p class="text-[11px] text-slate-400 leading-relaxed">
            Assinado eletronicamente no ato da retirada. O colaborador compromete-se a devolver ou prestar contas dos materiais listados em até 7 dias corridos.
          </p>
          <div class="bg-slate-950 border border-slate-800 rounded-xl p-3 text-center">
            <img id="modalSignatureImg" src="" alt="Assinatura do Colaborador" class="max-h-24 mx-auto object-contain print-signature-invert" />
            <div class="border-t border-slate-700 mt-2 pt-1 text-[11px] font-mono text-slate-400" id="modalSignatureCaption">
              Assinatura Digitalizada
            </div>
          </div>
        </div>
      </div>

      <!-- Modal Bottom Action Bar (Return / Baixa) -->
      <div id="modalReturnActionBar" class="no-print bg-slate-950 px-5 py-4 border-t border-slate-800 flex flex-col sm:flex-row gap-3 items-stretch sm:items-center justify-between">
        <input 
          type="text" 
          id="returnNoteInput" 
          placeholder="Observação de devolução (ex: Devolvido integralmente / Aplicado na OS)..." 
          class="flex-1 bg-slate-900 border border-slate-700 rounded-xl px-3.5 py-2 text-xs text-white placeholder-slate-500 outline-none focus:border-emerald-500"
        />
        <button id="btnConfirmReturn" class="px-4 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-bold flex items-center justify-center gap-2 transition shrink-0">
          <i class="fa-solid fa-check-to-slot"></i>
          <span>Dar Baixa / Registrar Devolução</span>
        </button>
      </div>
    </div>
  </div>

  <!-- ========================================================= -->
  <!-- MODAL 4: GUIA RÁPIDO CONEXÃO EXCEL & GOOGLE SHEETS        -->
  <!-- ========================================================= -->
  <div id="setupGuideModal" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-sm flex items-center justify-center p-4 overflow-y-auto">
    <div class="bg-slate-900 border border-slate-700 rounded-2xl max-w-2xl w-full p-6 shadow-2xl space-y-5 my-auto">
      <div class="flex items-center justify-between border-b border-slate-800 pb-3">
        <h3 class="text-base font-bold text-white flex items-center gap-2">
          <i class="fa-solid fa-wand-magic-sparkles text-emerald-400"></i>
          Como Conectar Sua Planilha Sozinha (Sem Digitar Nada)
        </h3>
        <button onclick="closeModal('setupGuideModal')" class="text-slate-400 hover:text-white">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>

      <div class="space-y-4 text-xs text-slate-300 max-h-[70vh] overflow-y-auto pr-1">
        <!-- Option 1: Excel Microsoft 365 / Power Automate -->
        <div class="bg-slate-950 border border-slate-800 rounded-xl p-4 space-y-2">
          <div class="font-bold text-sm text-emerald-400 flex items-center gap-2">
            <i class="fa-solid fa-file-excel"></i> Opção 1: Excel da Empresa (OneDrive / SharePoint via Power Automate)
          </div>
          <ol class="list-decimal list-inside space-y-1.5 text-slate-300 leading-relaxed">
            <li>Crie uma planilha no Excel Online com uma Tabela contendo as colunas: <code class="text-amber-300">ID, Reserva, Matricula, Colaborador, Setor, DataRetirada, Prazo7Dias, ValorTotal, Itens, Status, Operador</code>.</li>
            <li>Acesse <strong>make.powerautomate.com</strong> &rarr; Criar &rarr; <strong>Fluxo da nuvem instantâneo</strong> &rarr; Gatilho: <em>"Quando uma solicitação HTTP é recebida"</em>.</li>
            <li>Adicione a ação do Excel Online: <strong>"Adicionar uma linha a uma tabela"</strong> e mapeie os campos recebidos do JSON.</li>
            <li>Salve o fluxo, copie a <strong>URL HTTP POST</strong> gerada e cole na aba <strong>Planilha & E-mail Auto</strong> deste app.</li>
          </ol>
        </div>

        <!-- Option 2: Google Sheets Apps Script -->
        <div class="bg-slate-950 border border-slate-800 rounded-xl p-4 space-y-2">
          <div class="flex items-center justify-between">
            <div class="font-bold text-sm text-sky-400 flex items-center gap-2">
              <i class="fa-solid fa-table"></i> Opção 2: Google Planilhas (100% Gratuito via Apps Script)
            </div>
            <button type="button" onclick="copyAppsScriptCode()" class="px-2.5 py-1 rounded-lg bg-sky-600/20 hover:bg-sky-600/30 text-sky-300 border border-sky-500/30 text-[11px] font-semibold">
              <i class="fa-regular fa-copy mr-1"></i> Copiar Código Script
            </button>
          </div>
          <ol class="list-decimal list-inside space-y-1 text-slate-300">
            <li>Abra uma planilha no Google Sheets &rarr; menu <strong>Extensões &gt; Apps Script</strong>.</li>
            <li>Cole o código abaixo, clique em <strong>Implantar &gt; Nova implantação &gt; App da Web</strong> (Acesso: <em>Qualquer pessoa</em>) e cole a URL no aplicativo:</li>
          </ol>
          <pre id="appsScriptSnippet" class="bg-slate-900 border border-slate-800 rounded-lg p-3 font-mono text-[11px] text-emerald-300 overflow-x-auto">function doPost(e) {
  var sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
  var data = JSON.parse(e.postData.contents);
  if (sheet.getLastRow() === 0) {
    sheet.appendRow(["ID", "Reserva", "Matricula", "Colaborador", "Setor", "DataRetirada", "Prazo7Dias", "ValorTotal", "Itens", "Status", "Operador"]);
  }
  sheet.appendRow([data.id, data.reserva, data.matricula, data.colaborador, data.setor, data.dataRetirada, data.prazo7Dias, data.valorTotal, data.itensResumo, data.status, data.operador]);
  return ContentService.createTextOutput(JSON.stringify({ok: true})).setMimeType(ContentService.MimeType.JSON);
}</pre>
        </div>
      </div>

      <div class="flex justify-end pt-2 border-t border-slate-800">
        <button type="button" onclick="closeModal('setupGuideModal')" class="px-5 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-white text-xs font-bold">Entendi</button>
      </div>
    </div>
  </div>

  <!-- ========================================================= -->
  <!-- JAVASCRIPT APPLICATION LOGIC                              -->
  <!-- ========================================================= -->
  <script>
    // ---------------------------------------------------------
    // 1. STATE & DEFAULT SEED DATA
    // ---------------------------------------------------------
    const STORAGE_KEYS = {
      OPERATOR: 'termo_app_operator_v1',
      EMPLOYEES: 'termo_app_employees_v1',
      TERMS: 'termo_app_terms_v1',
      AUTOMATION: 'termo_app_automation_v1'
    };

    const DEFAULT_OPERATOR = {
      name: 'Fransualdos',
      matricula: '0206042677'
    };

    const DEFAULT_EMPLOYEES = [
      { matricula: '38894', name: 'Marcelo Santos', sector: 'Manutenção' },
      { matricula: '41022', name: 'Carlos Eduardo Lima', sector: 'Elétrica Industrial' },
      { matricula: '29510', name: 'José Roberto Silva', sector: 'Mecânica Pesada' },
      { matricula: '50188', name: 'Rafael Oliveira', sector: 'Automação / Campo' },
      { matricula: '33409', name: 'Antônio Marcos', sector: 'Caldeiraria' }
    ];

    let appState = {
      operator: { ...DEFAULT_OPERATOR },
      employees: [],
      terms: [],
      automation: {
        webhookUrl: '',
        emailRecipients: '',
        autoOpenEmailOnSign: false
      }
    };

    // Signature Canvas Variables
    let canvas, ctx;
    let isDrawing = false;
    let hasSigned = false;

    // ---------------------------------------------------------
    // 2. INITIALIZATION
    // ---------------------------------------------------------
    window.addEventListener('DOMContentLoaded', () => {
      loadFromStorage();
      updateOperatorUI();
      initSignaturePad();
      resetTermForm();
      renderDashboard();
      renderEmployeesList();
      renderIntegrationsView();
    });

    function loadFromStorage() {
      try {
        const savedOp = localStorage.getItem(STORAGE_KEYS.OPERATOR);
        if (savedOp) appState.operator = JSON.parse(savedOp);

        const savedEmps = localStorage.getItem(STORAGE_KEYS.EMPLOYEES);
        if (savedEmps) {
          appState.employees = JSON.parse(savedEmps);
        } else {
          appState.employees = [...DEFAULT_EMPLOYEES];
          localStorage.setItem(STORAGE_KEYS.EMPLOYEES, JSON.stringify(appState.employees));
        }

        const savedTerms = localStorage.getItem(STORAGE_KEYS.TERMS);
        if (savedTerms) {
          appState.terms = JSON.parse(savedTerms);
        } else {
          // Pre-load 2 realistic sample terms so the dashboard demonstrates active & warning states immediately
          appState.terms = createInitialSampleTerms();
          localStorage.setItem(STORAGE_KEYS.TERMS, JSON.stringify(appState.terms));
        }

        const savedAuto = localStorage.getItem(STORAGE_KEYS.AUTOMATION);
        if (savedAuto) {
          appState.automation = { ...appState.automation, ...JSON.parse(savedAuto) };
        }
        
        // Hydrate Automation inputs
        const whInput = document.getElementById('sheetWebhookUrlInput');
        if (whInput) whInput.value = appState.automation.webhookUrl || '';
        const recInput = document.getElementById('emailRecipientsInput');
        if (recInput) recInput.value = appState.automation.emailRecipients || '';
        const autoMailCb = document.getElementById('autoOpenEmailOnSign');
        if (autoMailCb) autoMailCb.checked = !!appState.automation.autoOpenEmailOnSign;
        
        updateSyncStatusUI();
      } catch (err) {
        console.error('Erro ao carregar dados:', err);
        showToast('Erro ao carregar armazenamento local.', 'error');
      }
    }

    function saveAllToStorage() {
      try {
        localStorage.setItem(STORAGE_KEYS.OPERATOR, JSON.stringify(appState.operator));
        localStorage.setItem(STORAGE_KEYS.EMPLOYEES, JSON.stringify(appState.employees));
        localStorage.setItem(STORAGE_KEYS.TERMS, JSON.stringify(appState.terms));
        localStorage.setItem(STORAGE_KEYS.AUTOMATION, JSON.stringify(appState.automation));
        updateSyncStatusUI();
      } catch (err) {
        console.error('Erro ao salvar:', err);
        showToast('Atenção: falha ao salvar dados localmente.', 'error');
      }
    }

    function createInitialSampleTerms() {
// ... existing code ... -->
          signature: sampleSig,
          operator: { ...DEFAULT_OPERATOR },
          status: 'ACTIVE',
          sheetSynced: false,
          returnedAt: null,
          returnedBy: null,
          returnNotes: ''
        },
        {
          id: 'TRM-' + Math.floor(100000 + Math.random() * 900000),
          reserva: '00488745',
          employee: { matricula: '41022', name: 'Carlos Eduardo Lima', sector: 'Elétrica Industrial' },
          location: 'Subestação Setor Norte',
          pickupDate: pickup2.toISOString(),
          dueDate: due2.toISOString(),
          items: [
            { code: '305112', description: 'Multímetro Digital True RMS Fluke', qty: 1, unit: 'UN', unitPrice: 1890.00 },
            { code: '309810', description: 'Cabo Flexível 16mm² Preto', qty: 25, unit: 'M', unitPrice: 14.50 }
          ],
          totalValue: 2252.50,
          signature: sampleSig2,
          operator: { ...DEFAULT_OPERATOR },
          status: 'ACTIVE',
          sheetSynced: false,
          returnedAt: null,
          returnedBy: null,
          returnNotes: ''
        }
      ];
    }
// ... existing code ... -->
    // ---------------------------------------------------------
    // 3. NAVIGATION & MODALS
    // ---------------------------------------------------------
    function switchTab(tabName) {
      // Hide all views
      ['dashboard', 'newTerm', 'employees', 'integrations'].forEach(v => {
        document.getElementById('view-' + v).classList.add('hidden');
        const btn = document.getElementById('tab-' + v);
        btn.classList.remove('bg-indigo-600', 'text-white', 'shadow-md', 'shadow-indigo-600/20');
        btn.classList.add('text-slate-300', 'hover:text-white', 'hover:bg-slate-800/70');
      });

      // Show selected view
      document.getElementById('view-' + tabName).classList.remove('hidden');
      const activeBtn = document.getElementById('tab-' + tabName);
      activeBtn.classList.remove('text-slate-300', 'hover:text-white', 'hover:bg-slate-800/70');
      activeBtn.classList.add('bg-indigo-600', 'text-white', 'shadow-md', 'shadow-indigo-600/20');

      if (tabName === 'newTerm') {
        setTimeout(resizeSignatureCanvas, 50);
      } else if (tabName === 'dashboard') {
        renderDashboard();
      } else if (tabName === 'employees') {
        renderEmployeesList();
      } else if (tabName === 'integrations') {
        renderIntegrationsView();
      }
    }

    function openEmailReportQuick() {
      switchTab('integrations');
      generateEmailPreview();
    }

    function openModal(modalId) {
// ... existing code ... -->
    // ---------------------------------------------------------
    // 8. SUBMIT NEW TERM
    // ---------------------------------------------------------
    async function submitNewTerm(e) {
      e.preventDefault();

      if (!hasSigned) {
        showToast('Solicite a assinatura eletrônica do colaborador antes de finalizar.', 'warning');
        return;
      }

      const matricula = document.getElementById('termMat').value.trim();
      const name = document.getElementById('termName').value.trim();
      const sector = document.getElementById('termSector').value.trim() || 'Não informado';
      const reserva = document.getElementById('termReserva').value.trim();
      const location = document.getElementById('termLocation').value.trim();
      const pickupVal = document.getElementById('termPickupDate').value;

      const pickupDate = new Date(pickupVal);
      const dueDate = new Date(pickupDate.getTime() + 7 * 24 * 60 * 60 * 1000);

      // Collect items
      const itemRows = document.querySelectorAll('.item-row');
      const items = [];
      let totalValue = 0;

      itemRows.forEach(row => {
        const code = row.querySelector('.item-code').value.trim() || '---';
        const description = row.querySelector('.item-desc').value.trim();
        const qty = parseFloat(row.querySelector('.item-qty').value) || 0;
        const unit = row.querySelector('.item-unit').value;
        const unitPrice = parseFloat(row.querySelector('.item-price').value) || 0;
        totalValue += qty * unitPrice;

        items.push({ code, description, qty, unit, unitPrice });
      });

      // Auto-register employee if not already in database
      if (!appState.employees.some(emp => emp.matricula === matricula)) {
        appState.employees.unshift({ matricula, name, sector });
      }

      const newTerm = {
        id: 'TRM-' + Math.floor(100000 + Math.random() * 900000),
        reserva,
        employee: { matricula, name, sector },
        location,
        pickupDate: pickupDate.toISOString(),
        dueDate: dueDate.toISOString(),
        items,
        totalValue,
        signature: canvas.toDataURL('image/png'),
        operator: { ...appState.operator },
        status: 'ACTIVE',
        sheetSynced: false,
        returnedAt: null,
        returnedBy: null,
        returnNotes: ''
      };

      appState.terms.unshift(newTerm);
      saveAllToStorage();

      showToast(`Termo da Reserva #${reserva} assinado com sucesso!`, 'success');
      resetTermForm();

      // Automatic push to Spreadsheet Webhook if configured
      if (appState.automation.webhookUrl) {
        await pushTermToWebhook(newTerm, true);
      }

      // Optional auto-open email draft right after signing
      if (appState.automation.autoOpenEmailOnSign) {
        shareSingleTermEmail(newTerm.id);
      }

      switchTab('dashboard');
      openTermDetail(newTerm.id);
    }

    // ---------------------------------------------------------
    // 9. DEADLINE CALCULATION & DASHBOARD RENDERING
    // ---------------------------------------------------------
// ... existing code ... -->
                <div class="flex items-center gap-2">
                  <button onclick="shareSingleTermEmail('${term.id}')" title="Enviar E-mail com Nome e Datas" class="p-2.5 rounded-xl bg-sky-500/10 hover:bg-sky-500/20 text-sky-400 border border-sky-500/20 transition">
                    <i class="fa-solid fa-envelope text-sm"></i>
                  </button>

                  <button onclick="shareTermWhatsApp('${term.id}')" title="Enviar resumo no WhatsApp" class="p-2.5 rounded-xl bg-emerald-500/10 hover:bg-emerald-500/20 text-emerald-400 border border-emerald-500/20 transition">
                    <i class="fa-brands fa-whatsapp text-base"></i>
                  </button>

                  <button onclick="openTermDetail('${term.id}')" class="px-3.5 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-white text-xs font-semibold border border-slate-700 flex items-center gap-1.5 transition">
                    <i class="fa-solid fa-eye text-indigo-400"></i>
                    <span>${term.status === 'ACTIVE' ? 'Ver / Baixar' : 'Comprovante'}</span>
                  </button>
                </div>
              </div>

            </div>
          </div>
        `;
      }).join('');
    }

    // ---------------------------------------------------------
    // 10. TERM DETAIL MODAL, RETURN (BAIXA) & WHATSAPP
    // ---------------------------------------------------------
    function openTermDetail(termId) {
      const term = appState.terms.find(t => t.id === termId);
      if (!term) return;

      const info = getTermDeadlineInfo(term);

      document.getElementById('modalReserva').textContent = term.reserva;
      document.getElementById('modalTermId').textContent = term.id;
      
      const syncBadge = document.getElementById('modalSheetSyncBadge');
      if (term.sheetSynced) {
        syncBadge.className = 'text-[11px] font-mono px-2 py-0.5 rounded bg-emerald-500/15 text-emerald-400 border border-emerald-500/30';
        syncBadge.innerHTML = '<i class="fa-solid fa-check mr-1"></i>Planilha Sincronizada';
      } else {
        syncBadge.className = 'text-[11px] font-mono px-2 py-0.5 rounded bg-slate-800 text-slate-400';
        syncBadge.innerHTML = appState.automation.webhookUrl ? 'Pendente Planilha' : 'Salvo Local';
      }

      document.getElementById('modalEmpName').textContent = term.employee.name;
// ... existing code ... -->
      // Signature
      document.getElementById('modalSignatureImg').src = term.signature;
      document.getElementById('modalSignatureCaption').textContent = `${term.employee.name} • Mat: ${term.employee.matricula}`;

      // Email & WhatsApp button bindings
      document.getElementById('btnModalEmailSingle').onclick = () => shareSingleTermEmail(term.id);
      document.getElementById('btnModalWhatsApp').onclick = () => shareTermWhatsApp(term.id);

      // Return status vs Action bar
// ... existing code ... -->
    async function confirmTermReturn(termId) {
      const term = appState.terms.find(t => t.id === termId);
      if (!term) return;

      const note = document.getElementById('returnNoteInput').value.trim();
      term.status = 'RETURNED';
      term.returnedAt = new Date().toISOString();
      term.returnedBy = `${appState.operator.name} (${appState.operator.matricula})`;
      term.returnNotes = note || 'Devolução / Prestação de contas confirmada.';
      term.sheetSynced = false; // Mark for sync update

      saveAllToStorage();
      if (appState.automation.webhookUrl) {
        await pushTermToWebhook(term, false);
      }
      renderDashboard();
      openTermDetail(termId); // Refresh modal UI
      showToast(`Baixa registrada para Reserva #${term.reserva}!`, 'success');
    }

    function shareTermWhatsApp(termId) {
// ... existing code ... -->
      const url = `https://wa.me/?text=${encodeURIComponent(msg)}`;
      window.open(url, '_blank');
    }

    // ---------------------------------------------------------
    // 11. AUTOMATIC SPREADSHEET WEBHOOK, EXCEL (.XLSX) & EMAIL GENERATOR
    // ---------------------------------------------------------
    function renderIntegrationsView() {
      generateEmailPreview();
      renderWebhookSyncLogs();
    }

    function saveAutomationSettings(testConnection = false) {
      let url = document.getElementById('sheetWebhookUrlInput').value.trim();
      const recipients = document.getElementById('emailRecipientsInput').value.trim();
      const autoOpen = document.getElementById('autoOpenEmailOnSign').checked;

      appState.automation.webhookUrl = url;
      appState.automation.emailRecipients = recipients;
      appState.automation.autoOpenEmailOnSign = autoOpen;

      saveAllToStorage();
      updateMailtoLinkOnly();

      if (testConnection) {
        if (!url) {
          showToast('Cole a URL do Webhook (Power Automate ou Google Sheets) antes de testar.', 'warning');
          return;
        }
        testWebhookConnection();
      } else {
        showToast('Preferências de automação salvas!', 'success');
      }
    }

    function updateSyncStatusUI() {
      const dot = document.getElementById('syncDot');
      const label = document.getElementById('syncLabel');
      const whBadge = document.getElementById('webhookStatusBadge');
      const pendingBadge = document.getElementById('badgePendingSync');

      const pendingCount = appState.terms.filter(t => !t.sheetSynced).length;

      if (appState.automation.webhookUrl) {
        dot.className = 'w-2 h-2 rounded-full bg-emerald-400 animate-pulse';
        label.textContent = 'Planilha Auto ON';
        if (whBadge) {
          whBadge.className = 'text-[11px] font-mono px-2 py-0.5 rounded bg-emerald-500/15 text-emerald-400 border border-emerald-500/30';
          whBadge.textContent = 'Conectado';
        }
        if (pendingBadge) {
          if (pendingCount > 0) {
            pendingBadge.textContent = pendingCount;
            pendingBadge.classList.remove('hidden');
          } else {
            pendingBadge.classList.add('hidden');
          }
        }
      } else {
        dot.className = 'w-2 h-2 rounded-full bg-slate-400';
        label.textContent = 'Planilha Local';
        if (whBadge) {
          whBadge.className = 'text-[11px] font-mono px-2 py-0.5 rounded bg-slate-800 text-slate-400';
          whBadge.textContent = 'Não configurado';
        }
        if (pendingBadge) pendingBadge.classList.add('hidden');
      }
    }

    function buildTermWebhookPayload(term) {
      const info = getTermDeadlineInfo(term);
      return {
        id: term.id,
        reserva: term.reserva,
        matricula: term.employee.matricula,
        colaborador: term.employee.name,
        setor: term.employee.sector,
        destino: term.location || '',
        dataRetirada: formatDateTimeBR(term.pickupDate),
        prazo7Dias: formatDateTimeBR(term.dueDate),
        valorTotal: Number(term.totalValue.toFixed(2)),
        itensResumo: term.items.map(i => `${i.qty} ${i.unit} - ${i.description} (R$ ${(i.qty * i.unitPrice).toFixed(2)})`).join(' | '),
        itensDetalhados: term.items,
        status: term.status === 'RETURNED' ? 'DEVOLVIDO' : 'ATIVO',
        situacaoPrazo: info.label,
        operador: `${term.operator.name} (${term.operator.matricula})`,
        dataBaixa: term.returnedAt ? formatDateTimeBR(term.returnedAt) : ''
      };
    }

    async function pushTermToWebhook(term, notifyUser = false) {
      const url = appState.automation.webhookUrl;
      if (!url) return false;

      try {
        const payload = buildTermWebhookPayload(term);
        // Using text/plain avoids strict CORS preflight issues on Google Apps Script while delivering valid JSON body
        await fetch(url, {
          method: 'POST',
          mode: 'no-cors',
          headers: { 'Content-Type': 'text/plain;charset=utf-8' },
          body: JSON.stringify(payload)
        });

        term.sheetSynced = true;
        saveAllToStorage();
        renderWebhookSyncLogs();
        if (notifyUser) {
          showToast(`Planilha alimentada automaticamente (Reserva #${term.reserva})!`, 'success');
        }
        return true;
      } catch (err) {
        console.error('Erro ao enviar para planilha:', err);
        if (notifyUser) {
          showToast('Sem conexão: termo salvo localmente para reenvio posterior.', 'warning');
        }
        return false;
      }
    }

    async function testWebhookConnection() {
      const url = appState.automation.webhookUrl;
      if (!url) return;
      try {
        await fetch(url, {
          method: 'POST',
          mode: 'no-cors',
          headers: { 'Content-Type': 'text/plain;charset=utf-8' },
          body: JSON.stringify({
            id: 'TESTE-CONEXAO',
            reserva: '000000',
            matricula: appState.operator.matricula,
            colaborador: 'TESTE DE INTEGRAÇÃO AUTOMÁTICA',
            setor: 'Almoxarifado',
            dataRetirada: formatDateTimeBR(new Date()),
            prazo7Dias: formatDateTimeBR(new Date(Date.now() + 7 * 86400000)),
            valorTotal: 0,
            itensResumo: 'Teste de conexão TermoEletrônico',
            status: 'TESTE',
            operador: `${appState.operator.name} (${appState.operator.matricula})`
          })
        });
        showToast('Sinal enviado para a planilha! Verifique se a linha de teste apareceu.', 'success');
      } catch (err) {
        showToast('Falha ao conectar com a URL informada.', 'error');
      }
    }

    async function syncAllPendingTermsToWebhook() {
      if (!appState.automation.webhookUrl) {
        showToast('Configure a URL do Webhook da planilha primeiro.', 'warning');
        return;
      }
      const pending = appState.terms.filter(t => !t.sheetSynced);
      if (pending.length === 0) {
        showToast('Todos os termos já estão sincronizados com a planilha!', 'info');
        return;
      }

      let count = 0;
      for (const term of pending) {
        const ok = await pushTermToWebhook(term, false);
        if (ok) count++;
      }
      showToast(`${count} termo(s) enviado(s) para a planilha!`, 'success');
    }

    function renderWebhookSyncLogs() {
      const listEl = document.getElementById('webhookSyncLogList');
      const statsEl = document.getElementById('syncStatsSummary');
      if (!listEl || !statsEl) return;

      const syncedCount = appState.terms.filter(t => t.sheetSynced).length;
      statsEl.textContent = `${syncedCount}/${appState.terms.length} sincronizados`;

      if (appState.terms.length === 0) {
        listEl.innerHTML = '<div class="text-slate-500 text-center py-2">Nenhum registro ainda.</div>';
        return;
      }

      listEl.innerHTML = appState.terms.slice(0, 8).map(t => `
        <div class="flex items-center justify-between bg-slate-950 border border-slate-800/80 rounded-lg px-2.5 py-1.5">
          <div class="truncate pr-2">
            <span class="font-mono text-indigo-300">#${escapeHTML(t.reserva)}</span>
            <span class="text-slate-300 ml-1">${escapeHTML(t.employee.name)}</span>
          </div>
          ${t.sheetSynced 
            ? '<span class="text-[10px] font-mono text-emerald-400 shrink-0"><i class="fa-solid fa-check"></i> Enviado</span>' 
            : '<span class="text-[10px] font-mono text-amber-400 shrink-0"><i class="fa-solid fa-clock"></i> Pendente</span>'}
        </div>
      `).join('');
    }

    // ---------------------------------------------------------
    // 11B. AUTOMATIC EMAIL GENERATOR (CLEAN NAMES + DATES)
    // ---------------------------------------------------------
    function getFilteredTermsForEmail() {
      const filter = document.getElementById('emailFilterSelect')?.value || 'ACTIVE';
      const todayStr = new Date().toLocaleDateString('pt-BR');

      return appState.terms.filter(term => {
        const info = getTermDeadlineInfo(term);
        if (filter === 'ACTIVE') return term.status === 'ACTIVE';
        if (filter === 'TODAY') return formatDateBR(term.pickupDate) === todayStr;
        if (filter === 'WARNING_OVERDUE') return term.status === 'ACTIVE' && (info.code === 'WARNING' || info.code === 'OVERDUE');
        if (filter === 'OVERDUE') return term.status === 'ACTIVE' && info.code === 'OVERDUE';
        return true;
      });
    }

    function generateEmailPreview() {
      const terms = getFilteredTermsForEmail();
      const previewBox = document.getElementById('emailRichPreviewBox');
      const countEl = document.getElementById('emailRecordCount');
      if (!previewBox) return;

      countEl.textContent = `${terms.length} ${terms.length === 1 ? 'registro' : 'registros'}`;

      if (terms.length === 0) {
        previewBox.innerHTML = `<div class="text-slate-500 text-center py-6">Nenhum colaborador encontrado neste filtro para envio de e-mail.</div>`;
        updateMailtoLinkOnly();
        return;
      }

      previewBox.innerHTML = `
        <div id="copyableEmailHtmlArea" style="font-family: Arial, sans-serif; color: #e2e8f0;">
          <p style="margin-bottom: 10px;">Olá, segue a relação atualizada dos <strong>Termos de Responsabilidade (Prazo 7 Dias)</strong>:</p>
          <table style="width: 100%; border-collapse: collapse; font-size: 12px;">
            <thead>
              <tr style="background-color: #1e293b; color: #94a3b8; text-align: left;">
                <th style="padding: 8px; border: 1px solid #334155;">Colaborador</th>
                <th style="padding: 8px; border: 1px solid #334155;">Matrícula</th>
                <th style="padding: 8px; border: 1px solid #334155;">Reserva</th>
                <th style="padding: 8px; border: 1px solid #334155;">Data Assinatura</th>
                <th style="padding: 8px; border: 1px solid #334155;">Prazo (7 Dias)</th>
                <th style="padding: 8px; border: 1px solid #334155;">Situação</th>
              </tr>
            </thead>
            <tbody>
              ${terms.map(t => {
                const info = getTermDeadlineInfo(t);
                return `
                  <tr>
                    <td style="padding: 7px 8px; border: 1px solid #334155; font-weight: bold;">${escapeHTML(t.employee.name)}</td>
                    <td style="padding: 7px 8px; border: 1px solid #334155; font-family: monospace;">${escapeHTML(t.employee.matricula)}</td>
                    <td style="padding: 7px 8px; border: 1px solid #334155; font-family: monospace;">#${escapeHTML(t.reserva)}</td>
                    <td style="padding: 7px 8px; border: 1px solid #334155;">${formatDateBR(t.pickupDate)}</td>
                    <td style="padding: 7px 8px; border: 1px solid #334155; font-weight: bold;">${formatDateBR(t.dueDate)}</td>
                    <td style="padding: 7px 8px; border: 1px solid #334155;">${info.label}</td>
                  </tr>
                `;
              }).join('')}
            </tbody>
          </table>
          <p style="margin-top: 10px; font-size: 11px; color: #94a3b8;">Atenciosamente, ${escapeHTML(appState.operator.name)} (Mat: ${escapeHTML(appState.operator.matricula)}) - Almoxarifado</p>
        </div>
      `;

      updateMailtoLinkOnly();
    }

    function buildPlainEmailText(terms) {
      const lines = terms.map(t => {
        const info = getTermDeadlineInfo(t);
        return `• ${t.employee.name} (Mat: ${t.employee.matricula}) | Reserva: #${t.reserva} | Retirada: ${formatDateBR(t.pickupDate)} | Prazo 7 dias: ${formatDateBR(t.dueDate)} [${info.label}]`;
      });

      return `Olá,\n\nSegue a relação dos colaboradores com Termo de Responsabilidade de Materiais (Prazo de 7 dias):\n\n${lines.join('\n')}\n\nAtenciosamente,\n${appState.operator.name} (Mat: ${appState.operator.matricula})\nAlmoxarifado`;
    }

    function updateMailtoLinkOnly() {
      const btn = document.getElementById('btnOpenMailClient');
      if (!btn) return;
      const recipients = document.getElementById('emailRecipientsInput')?.value.trim() || '';
      const subject = document.getElementById('emailSubjectInput')?.value.trim() || 'Controle de Termos de Responsabilidade (7 Dias)';
      const terms = getFilteredTermsForEmail();
      const body = buildPlainEmailText(terms);

      btn.href = `mailto:${encodeURIComponent(recipients)}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`;
    }

    function shareSingleTermEmail(termId) {
      const term = appState.terms.find(t => t.id === termId);
      if (!term) return;
      const recipients = appState.automation.emailRecipients || '';
      const subject = `Termo Assinado - ${term.employee.name} (Reserva #${term.reserva}) - Prazo 7 Dias`;
      const body = buildPlainEmailText([term]);
      window.location.href = `mailto:${encodeURIComponent(recipients)}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`;
    }

    async function copyEmailRichTable() {
      const terms = getFilteredTermsForEmail();
      if (terms.length === 0) {
        showToast('Nenhum registro na lista para copiar.', 'warning');
        return;
      }

      // Build clean light-theme HTML table specifically formatted for pasting into Outlook/Gmail
      const htmlTable = `
        <div style="font-family: Calibri, Arial, sans-serif; font-size: 14px; color: #1e293b;">
          <p>Olá,<br>Segue a relação atualizada dos <strong>Termos de Responsabilidade (Prazo 7 Dias)</strong>:</p>
          <table border="1" cellpadding="6" cellspacing="0" style="border-collapse: collapse; border-color: #cbd5e1; font-size: 13px; width: 100%;">
            <thead>
              <tr style="background-color: #f1f5f9; color: #0f172a; font-weight: bold;">
                <th>Colaborador</th>
                <th>Matrícula</th>
                <th>Reserva</th>
                <th>Data Assinatura</th>
                <th>Data Limite (7 Dias)</th>
                <th>Situação</th>
              </tr>
            </thead>
            <tbody>
              ${terms.map(t => {
                const info = getTermDeadlineInfo(t);
                return `
                  <tr>
                    <td><strong>${escapeHTML(t.employee.name)}</strong></td>
                    <td>${escapeHTML(t.employee.matricula)}</td>
                    <td>#${escapeHTML(t.reserva)}</td>
                    <td>${formatDateBR(t.pickupDate)}</td>
                    <td><strong>${formatDateBR(t.dueDate)}</strong></td>
                    <td>${info.label}</td>
                  </tr>
                `;
              }).join('')}
            </tbody>
          </table>
          <p style="font-size: 12px; color: #475569;">Atenciosamente,<br><strong>${escapeHTML(appState.operator.name)}</strong> (Mat: ${escapeHTML(appState.operator.matricula)}) - Almoxarifado</p>
        </div>
      `;

      const plainText = buildPlainEmailText(terms);

      try {
        const blobHtml = new Blob([htmlTable], { type: 'text/html' });
        const blobText = new Blob([plainText], { type: 'text/plain' });
        await navigator.clipboard.write([
          new ClipboardItem({ 'text/html': blobHtml, 'text/plain': blobText })
        ]);
        showToast('Tabela formatada copiada! Cole (Ctrl+V) direto no corpo do Outlook/E-mail.', 'success');
      } catch (err) {
        copyEmailPlainText();
      }
    }

    function copyEmailPlainText() {
      const terms = getFilteredTermsForEmail();
      if (terms.length === 0) return;
      const text = buildPlainEmailText(terms);
      navigator.clipboard.writeText(text).then(() => {
        showToast('Lista de nomes e datas copiada para o e-mail!', 'success');
      });
    }

    function copyAppsScriptCode() {
      const code = document.getElementById('appsScriptSnippet').textContent;
      navigator.clipboard.writeText(code).then(() => {
        showToast('Código Google Apps Script copiado!', 'success');
      });
    }

    // ---------------------------------------------------------
    // 11C. NATIVE EXCEL (.XLSX) EXPORT FOR PROCV/PROCX & IMPORT
    // ---------------------------------------------------------
    function exportExcelXLSX() {
      if (appState.terms.length === 0) {
        showToast('Não há termos para exportar para o Excel.', 'warning');
        return;
      }

      if (typeof XLSX === 'undefined') {
        exportCSV();
        return;
      }

      // Sheet 1: Resumo para E-mail & Controle de Prazos (Nomes + Datas)
      const summaryRows = appState.terms.map(t => {
        const info = getTermDeadlineInfo(t);
        return {
          'ID_Termo': t.id,
          'Reserva': t.reserva,
          'Matricula': t.employee.matricula,
          'Colaborador': t.employee.name,
          'Setor': t.employee.sector,
          'Data_Assinatura': formatDateBR(t.pickupDate),
          'Hora_Assinatura': new Date(t.pickupDate).toLocaleTimeString('pt-BR', { hour: '2-digit', minute: '2-digit' }),
          'Data_Limite_7_Dias': formatDateBR(t.dueDate),
          'Situacao_Prazo': info.label,
          'Status_Termo': t.status === 'RETURNED' ? 'DEVOLVIDO' : 'ATIVO',
          'Valor_Total_R$': Number(t.totalValue.toFixed(2)),
          'Destino_OS': t.location || '',
          'Operador': `${t.operator.name} (${t.operator.matricula})`,
          'Data_Baixa': t.returnedAt ? formatDateTimeBR(t.returnedAt) : ''
        };
      });

      // Sheet 2: Base Analítica de Itens (Ideal para PROCV / PROCX / Tabela Dinâmica no Excel)
      const itemRows = [];
      appState.terms.forEach(t => {
        const info = getTermDeadlineInfo(t);
        t.items.forEach(item => {
          itemRows.push({
            'Chave_PROCV': `${t.reserva}-${t.employee.matricula}`,
            'Reserva': t.reserva,
            'Matricula': t.employee.matricula,
            'Colaborador': t.employee.name,
            'Data_Retirada': formatDateBR(t.pickupDate),
            'Prazo_7_Dias': formatDateBR(t.dueDate),
            'Situacao': info.label,
            'Cod_Material': item.code,
            'Descricao_Material': item.description,
            'Quantidade': item.qty,
            'Unidade': item.unit,
            'Valor_Unitario_R$': Number(item.unitPrice.toFixed(2)),
            'Subtotal_R$': Number((item.qty * item.unitPrice).toFixed(2))
          });
        });
      });

      // Sheet 3: Base de Colaboradores
      const empRows = appState.employees.map(e => ({
        'Matricula': e.matricula,
        'Colaborador': e.name,
        'Setor': e.sector
      }));

      const wb = XLSX.utils.book_new();
      const wsSummary = XLSX.utils.json_to_sheet(summaryRows);
      const wsItems = XLSX.utils.json_to_sheet(itemRows);
      const wsEmps = XLSX.utils.json_to_sheet(empRows);

      XLSX.utils.book_append_sheet(wb, wsSummary, 'Resumo_Nomes_Datas');
      XLSX.utils.book_append_sheet(wb, wsItems, 'Itens_Cruzamento_PROCV');
      XLSX.utils.book_append_sheet(wb, wsEmps, 'Colaboradores');

      const fileName = `Controle_Termos_7Dias_${new Date().toISOString().slice(0, 10)}.xlsx`;
      XLSX.writeFile(wb, fileName);
      showToast('Planilha Excel (.XLSX) gerada com 3 abas prontas para cruzamento!', 'success');
    }

    function importExcelBaseFile(event) {
      const file = event.target.files[0];
      if (!file) return;

      const reader = new FileReader();
      reader.onload = (e) => {
        try {
          const data = new Uint8Array(e.target.result);
          const workbook = XLSX.read(data, { type: 'array' });
          const firstSheet = workbook.Sheets[workbook.SheetNames[0]];
          const rows = XLSX.utils.sheet_to_json(firstSheet);

          let addedEmps = 0;
          rows.forEach(row => {
            const mat = String(row.Matricula || row.MATRICULA || row.matricula || '').trim();
            const name = String(row.Colaborador || row.Nome || row.NOME || row.nome || '').trim();
            const sector = String(row.Setor || row.SETOR || row.Area || 'Campo').trim();

            if (mat && name && !appState.employees.some(emp => emp.matricula === mat)) {
              appState.employees.push({ matricula: mat, name, sector });
              addedEmps++;
            }
          });

          saveAllToStorage();
          renderEmployeesList();
          showToast(`${addedEmps} novo(s) colaborador(es) importado(s) da planilha!`, 'success');
        } catch (err) {
          console.error(err);
          showToast('Erro ao ler planilha Excel/CSV. Verifique as colunas Matricula e Nome.', 'error');
        }
      };
      reader.readAsArrayBuffer(file);
    }

    function exportCSV() {
// ... existing code ... -->