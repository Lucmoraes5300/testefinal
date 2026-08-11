# Mundial Distribuidora — Documentação de Layout, HTML/CSS e Funcionalidades

Este documento fornece um guia técnico e funcional completo da interface (layout), estruturas HTML/CSS e de todas as funcionalidades operacionais do **Sistema Corporativo Mundial Distribuidora**.

---

## 🎨 1. Arquitetura de Layout, Design System e Estilização (HTML & CSS)

### 1.1 Sistema de Cores e Tokens CSS (Tailwind CSS v4)
O sistema utiliza **Tailwind CSS v4** com configuração centralizada em `/src/index.css` via diretiva `@theme`. A identidade visual é pautada nas cores institucionais da Mundial Distribuidora (tons de vermelho, bordô e cinzas corporativos de alta legibilidade).

```css
@import "tailwindcss";

@theme {
  --font-sans: "Inter", ui-sans-serif, system-ui, sans-serif;

  /* Cores Institucionais Mundial */
  --color-primary-light: #fef2f2;
  --color-primary: #af1d1d;
  --color-primary-dark: #7f1d1d;
  --color-primary-bordo: #450a0a;
  --color-dark-bg: #020617;

  /* Animações Customizadas */
  --animate-fade-in-up: fade-in-up 0.5s ease-out forwards;
  --animate-fade-in-down: fade-in-down 0.5s ease-out;
  --animate-float: float 8s infinite ease-in-out;
  --animate-pulse-dot: pulse-dot 2.5s infinite cubic-bezier(0.455, 0.03, 0.515, 0.955);
}
```

---

### 1.2 Estrutura HTML/JSX do Layout Principal
O layout base é construído sobre uma grade flexível de tela cheia com navegação superior (`Header`), navegação lateral retrátil/módulo (`Sidebar`), e área de conteúdo expansível com transições suaves (`Framer Motion`).

```tsx
<div className="flex h-screen bg-slate-100 text-slate-800 font-sans">
  {/* Menu Lateral de Módulos (Exibido quando dentro de um módulo operacional) */}
  {isInsideModule && (
    <Sidebar 
      navigateTo={navigateTo} 
      currentView={currentView} 
      pendingCount={pendingCount} 
    />
  )}

  {/* Conteúdo Principal */}
  <div className="flex-1 flex flex-col overflow-hidden relative">
    {/* Cabeçalho Superior Institucional */}
    {!isInsideModule && (
      <Header 
        onLogout={handleLogout} 
        navigateTo={navigateTo} 
        userName={user.name || user.re}
        userEmail={user.email}
        userRole={user.role}
        pendingCount={pendingCount}
      />
    )}

    {/* Área de Visualização com Transição Suave */}
    <main className="flex-1 overflow-x-hidden overflow-y-auto p-4 sm:p-6 lg:p-8">
      <AnimatePresence mode="wait">
        <motion.div
          key={currentView}
          initial={{ opacity: 0, x: -10 }}
          animate={{ opacity: 1, x: 0 }}
          exit={{ opacity: 0, x: 10 }}
          transition={{ duration: 0.3, ease: "easeInOut" }}
          className="w-full h-full"
        >
          {renderView()}
        </motion.div>
      </AnimatePresence>
    </main>
  </div>
</div>
```

---

### 1.3 Componente Header (HTML/CSS & Estrutura)
O `Header` disponibiliza a barra superior permanente com logotipo, cronômetro de sessão ativa, notificações de pendências e menu dropdown de perfil do usuário.

```tsx
<header className="bg-white border-b border-slate-100 z-50 sticky top-0">
  <div className="px-6 flex justify-between items-center h-14">
    {/* Lado Esquerdo: Logo Mundial + Botão Voltar */}
    <div className="flex items-center space-x-4">
      <button onClick={() => navigateTo(View.HOME)} className="flex items-center gap-2">
        <Logo />
      </button>
    </div>

    {/* Lado Direito: Cronômetro de Sessão + Perfil + Logout */}
    <div className="flex items-center space-x-4">
      <div className="hidden sm:flex items-center space-x-2 bg-slate-50 border border-slate-200 px-3 py-1 rounded-full text-xs font-mono text-slate-600">
        <span className="w-2 h-2 rounded-full bg-emerald-500 animate-pulse"></span>
        <span>Sessão: {formatTime(elapsedTime)}</span>
      </div>

      {/* Dropdown do Usuário */}
      <div className="relative" ref={dropdownRef}>
        <button 
          onClick={() => setIsDropdownOpen(!isDropdownOpen)}
          className="flex items-center space-x-2 p-1.5 rounded-lg hover:bg-slate-50 transition-colors"
        >
          <div className="w-8 h-8 rounded-full bg-primary text-white flex items-center justify-center font-bold text-sm">
            {userName.charAt(0).toUpperCase()}
          </div>
          <span className="text-sm font-semibold text-slate-700 hidden md:inline">{userName}</span>
        </button>

        {isDropdownOpen && (
          <div className="absolute right-0 mt-2 w-56 bg-white rounded-xl shadow-xl border border-slate-100 py-1 z-50">
            <div className="px-4 py-2 border-b border-slate-100">
              <p className="text-xs font-bold text-slate-800">{userName}</p>
              <p className="text-[11px] text-slate-500">{userEmail}</p>
              <span className="mt-1 inline-block px-2 py-0.5 bg-primary-light text-primary font-bold text-[10px] rounded-full">
                {userRole}
              </span>
            </div>
            {isAdmin && (
              <button onClick={handleSettingsClick} className="w-full px-4 py-2 text-left text-xs font-medium text-slate-700 hover:bg-slate-50 flex items-center gap-2">
                <Settings size={14} /> Configurações Admin
              </button>
            )}
            <button onClick={onLogout} className="w-full px-4 py-2 text-left text-xs font-medium text-rose-600 hover:bg-rose-50 flex items-center gap-2">
              <LogOut size={14} /> Encerrar Sessão
            </button>
          </div>
        )}
      </div>
    </div>
  </div>
</header>
```

---

### 1.4 Componente Sidebar (Navegação Lateral Operacional)
A `Sidebar` permite a alternância rápida entre os submódulos da logística quando o usuário acessa uma das telas de operação.

```tsx
<aside className="w-64 bg-slate-900 text-slate-300 flex flex-col h-screen border-r border-slate-800 sticky top-0">
  {/* Topo da Sidebar */}
  <div className="p-4 border-b border-slate-800 flex items-center justify-between">
    <Logo variant="dark" />
    <button onClick={() => navigateTo(View.HOME)} className="p-1.5 rounded-lg text-slate-400 hover:text-white hover:bg-slate-800 transition-colors">
      <ChevronLeft size={18} />
    </button>
  </div>

  {/* Itens de Navegação Operacional */}
  <nav className="flex-1 overflow-y-auto p-3 space-y-1">
    {sidebarItems.OPERACIONAL.map((item) => (
      <button
        key={item.view}
        onClick={() => navigateTo(item.view)}
        className={`w-full flex items-center justify-between px-3 py-2.5 rounded-lg text-xs font-medium transition-all ${
          currentView === item.view 
            ? 'bg-primary text-white font-bold shadow-md' 
            : 'text-slate-400 hover:bg-slate-800 hover:text-slate-100'
        }`}
      >
        <div className="flex items-center space-x-3">
          {item.icon}
          <span>{item.label}</span>
        </div>
        {item.badgeCount && item.badgeCount > 0 && (
          <span className="px-2 py-0.5 rounded-full text-[10px] font-bold bg-amber-500 text-slate-950">
            {item.badgeCount}
          </span>
        )}
      </button>
    ))}
  </nav>
</aside>
```

---

### 1.5 Cards de Estatística (`StatCard.tsx`)
Utilizados nos dashboards para indicar KPIs operacionais (totais, avarias, pendências, eficiências).

```tsx
<div className="bg-white rounded-2xl p-5 border border-slate-100 shadow-sm hover:shadow-md transition-shadow">
  <div className="flex items-center justify-between mb-3">
    <span className="text-xs font-semibold uppercase tracking-wider text-slate-400">{title}</span>
    <div className={`p-2 rounded-xl ${bgColor}`}>{icon}</div>
  </div>
  <div className="flex items-baseline space-x-2">
    <h3 className="text-2xl font-black text-slate-800">{value}</h3>
    {trend && (
      <span className={`text-xs font-bold ${isPositive ? 'text-emerald-600' : 'text-rose-600'}`}>
        {isPositive ? '↑' : '↓'} {trend}
      </span>
    )}
  </div>
  {subtitle && <p className="text-[11px] text-slate-400 mt-1">{subtitle}</p>}
</div>
```

---

## 🛠️ 2. Guia Detalhado das Funcionalidades e Módulos Operacionais

O sistema é dividido em **8 Módulos Principais**, cada um responsável por um fluxo logístico ou de controle de qualidade da Mundial Distribuidora:

---

### 📊 2.1 Tela Inicial — Dashboard Principal (`HomeScreen.tsx`)
* **O que faz:** Funciona como a central de comando da operação. Exibe resumos executivos de todos os indicadores operacionais em tempo real e fornece cartões interativos de acesso direto aos módulos.
* **Como funciona:**
  1. **Indicadores de Desempenho (KPIs):** Calcula dinamicamente métricas como total de registros SAC abertos, avarias pendentes, recebimentos terceiros/importados concluídos e produtividade média.
  2. **Gráficos com Recharts:** Mostra tendências operacionais dos últimos meses ou semanas por categoria.
  3. **Acesso aos Módulos:** Apresenta cards ilustrados (SAC, Avarias, Terceiros, Importados, Devoluções, Produtividade, Montagem e Painel Admin).
  4. **Atalhos Rápidos:** Permite o disparo de ações imediatas como inclusão rápida de ocorrência SAC ou solicitação de aprovação.

---

### 🎧 2.2 Controle de Qualidade — SAC (`SacScreen.tsx`)
* **O que faz:** Gerencia ocorrências, reclamações de clientes e solicitações de atendimento ao cliente (SAC) de produtos comercializados pela Mundial.
* **Como funciona:**
  1. **Formulário de Abertura:** Registro de novos protocolos SAC contendo código do cliente, NF, código do produto, motivo (defeito, item faltante, avaria), prioridade e observações.
  2. **Filtros e Pesquisa:** Filtra ocorrências por status (*Pendente, Em Análise, Concluído, Cancelado*), por período de data ou busca textual por número de protocolo/cliente.
  3. **Tratamento de Ocorrência:** O operador pode alterar o status da ocorrência, anexar tratativas internas e gerar relatórios.
  4. **Exportação de Relatórios:** Exportação dos dados de SAC em formato CSV/Excel.

---

### ⚠️ 2.3 Controle de Avarias (`AvariaScreen.tsx`)
* **O que faz:** Registra, classifica e rastreia produtos avariados identificados no armazém ou devolvidos pelo transporte.
* **Como funciona:**
  1. **Lançamento de Avaria:** Cadastro do SKU do produto, quantidade avariada, tipo de avaria (*embalagem rasgada, produto quebrado, molhado, amassado*), setor de origem e foto comprovatória.
  2. **Análise de Causa Raiz:** Mapeamento do setor responsável (Recebimento, Separação, Transporte ou Fornecedor).
  3. **Painel de Descarte/Reaproveitamento:** Controle sobre itens destinados ao descarte autorizado ou reembalagem.

---

### 🚚 2.4 Recebimento de Terceiros (`TerceirosScreen.tsx`)
* **O que faz:** Controla o fluxo de veículos, fretes e recebimentos de mercadorias entregues por transportadoras terceirizadas.
* **Como funciona:**
  1. **Registro de Entrada na Doca:** Cadastro da placa do veículo, nome da transportadora, motorista, número do documento e horário de chegada.
  2. **Conferência Físico x NF:** Apontamento de divergências de quantidades ou caixas danificadas na descarga.
  3. **Liberação de Veículo:** Registro do horário de término da descarga e assinatura de conformidade do conferente.

---

### 🌐 2.5 Recebimento de Importados (`ImportadosScreen.tsx`)
* **O que faz:** Rastreia o recebimento e a conferência de contêineres e lotes de mercadorias importadas.
* **Como funciona:**
  1. **Gestão de Contêineres:** Cadastro do número do contêiner, DI (Declaração de Importação), data de atracação e previsão de descarga.
  2. **Conferência Cega/Bipagem:** Leitura de códigos de barra para verificação de SKUs importados x Packing List.
  3. **Relatório de Divergências:** Emissão automática de relatório de itens faltantes ou excedentes no contêiner para formalização com o agente internacional.

---

### 🔄 2.6 Controle de Devoluções & Importação em Massa (`DevolucaoScreen.tsx` & `DevolucaoMassImportModal.tsx`)
* **O que faz:** Gerencia o fluxo de notas de devolução de clientes e trocas na expedição, além de permitir a **Importação em Massa** via planilhas CSV/Excel.
* **Como funciona:**
  1. **Lançamento Individual:** Entrada manual de nota fiscal de devolução, motivo de retorno do cliente e estado da mercadoria.
  2. **Modal de Importação em Massa (`DevolucaoMassImportModal`):**
     - O usuário pode arrastar ou selecionar um arquivo `.csv` / `.xlsx`.
     - Utiliza a biblioteca `PapaParse` para fazer o parse dos dados da planilha no cliente.
     - Valida colunas obrigatórias (*NF, Cliente, SKU, Quantidade, Motivo*).
     - Exibe prévia dos dados antes de confirmar a gravação em lote.
  3. **Mapeamento de Estoque:** Envio dos itens aceitos de volta ao estoque de venda ou direcionamento para quarentena/avaria.

---

### 📈 2.7 Produtividade Operacional (`ProdutividadeScreen.tsx`)
* **O que faz:** Monitora a performance da equipe de logística (separadores, conferentes, empilhadeiristas).
* **Como funciona:**
  1. **Acompanhamento de Metas:** Exibe indicadores por hora ou por turno de itens bipados, caixas movimentadas e pedidos consolidados.
  2. **Ranking de Produtividade:** Tabela com posições de desempenho operacional com destaques visuais para metas atingidas.
  3. **Filtros por Operador e Turno:** Permite ao supervisor analisar variações de desempenho individual.

---

### 📦 2.8 Montagem de Kits Operacional (`MontagemScreen.tsx`)
* **O que faz:** Gerencia as ordens de montagem de kits, embalagens promocionais e kitting do armazém.
* **Como funciona:**
  1. **Ordens de Montagem (OM):** Cadastro do kit final e dos componentes individuais necessários.
  2. **Baixa de Componentes:** Verificação da disponibilidade dos itens de insumo no estoque antes do início.
  3. **Apontamento de Conclusão:** Registro das unidades montadas, etiqueta de lote gerada e transferência do kit pronto para o estoque de expedição.

---

### ⚙️ 2.9 Painel Administrativo & Gestão de Usuários (`AdminPanel.tsx`)
* **O que faz:** Módulo exclusivo para administradores e supervisores configurarem acessos, aprovarem novos usuários e gerenciarem o sistema.
* **Como funciona:**
  1. **Gestão de Usuários:** Cadastro, edição, alteração de nível de acesso (*Admin, Supervisor, Operador*) e redefinição de senhas.
  2. **Controle de Permissões por Módulo:** Definição fina de quais visões/telas cada usuário tem permissão para acessar.
  3. **Fila de Aprovações:** Análise e aprovação/rejeição de novos cadastros de operadores que solicitaram acesso.
  4. **Log de Modificações e Auditoria:** Histórico completo de alterações realizadas no sistema (quem alterou, quando e o que foi modificado).
  5. **Configurações Gerais:** Parametrização de e-mails de notificação e regras operacionais do SAC e da logística.

---

## 🔔 3. Sistema de Notificações Toast (`NotificationContext.tsx` & `Notification.tsx`)

O sistema conta com um barramento global de notificações flutuantes para alertar o operador sobre o resultado de qualquer operação:

```tsx
// Exemplo de chamada na interface
const { showNotification } = useNotification();

showNotification("Lote de devoluções importado com sucesso!", "success");
showNotification("Atenção: Quantidade informada é maior que a NF", "warning");
showNotification("Erro ao conectar com o banco de dados", "error");
```

---

## 📄 Resumo da Arquitetura do Frontend

| Camada | Tecnologia Utilizada | Responsabilidade |
| :--- | :--- | :--- |
| **Framework UI** | React 19 com TypeScript | Renderização de componentes reativos e seguros de tipo |
| **Estilização & CSS** | Tailwind CSS v4 | Estilos utilitários, temas, cores e responsividade |
| **Animações** | Framer Motion & CSS `@theme` | Transições de tela, modals e feedbacks visuais |
| **Ícones** | Lucide React | Ícones vetoriais padronizados para navegação e ações |
| **Gráficos & KPIs** | Recharts | Visualizações estatísticas e dashboards |
| **Processamento de Planilhas** | PapaParse | Leitura e validação de planilhas CSV/Excel no navegador |

---
*Mundial Distribuidora — Sistema Corporativo Integrado de Logística e Qualidade*
