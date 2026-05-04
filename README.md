# DSTtool
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover, user-scalable=yes">
    <title>DST Tool Pro - GMAO Avancée</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/xlsx/dist/xlsx.full.min.js"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/flatpickr/dist/flatpickr.min.css">
    <script src="https://cdn.jsdelivr.net/npm/flatpickr"></script>
    <script src="https://cdn.jsdelivr.net/npm/flatpickr/dist/l10n/fr.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/qrcodejs@1.0.0/qrcode.min.js"></script>
    <style>
        /* VOS STYLES ORIGINAUX - CONSERVÉS INTÉGRALEMENT */
        @keyframes fadeSlideUp { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }
        @keyframes slideInRight { from { opacity: 0; transform: translateX(100px); } to { opacity: 1; transform: translateX(0); } }
        @keyframes pulseRed { 0%, 100% { background-color: #fee2e2; } 50% { background-color: #fecaca; } }
        .animate-card { animation: fadeSlideUp 0.4s ease-out; }
        .toast-notif { animation: slideInRight 0.3s ease-out; position: fixed; top: 20px; right: 20px; z-index: 9999; }
        .hover-lift { transition: all 0.25s cubic-bezier(0.2, 0.9, 0.4, 1.1); }
        .hover-lift:hover { transform: translateY(-4px); box-shadow: 0 20px 25px -12px rgba(0,0,0,0.15); }
        .btn-click:active { transform: scale(0.96); transition: transform 0.08s; }
        .sidebar-collapsed { width: 80px; }
        .sidebar-collapsed .sidebar-text { display: none; }
        .photo-thumb { transition: all 0.2s; cursor: pointer; border-radius: 8px; object-fit: cover; width: 80px; height: 80px; border: 2px solid #e2e8f0; position: relative; }
        .photo-thumb:hover { transform: scale(1.05); box-shadow: 0 4px 12px rgba(0,0,0,0.2); }
        .photo-wrapper { position: relative; display: inline-block; margin: 5px; }
        .delete-photo-btn { position: absolute; top: -8px; right: -8px; background: #ef4444; color: white; border-radius: 50%; width: 22px; height: 22px; display: flex; align-items: center; justify-content: center; font-size: 12px; cursor: pointer; transition: all 0.2s; z-index: 10; border: 1px solid white; }
        .delete-photo-btn:hover { background: #dc2626; transform: scale(1.1); }
        .lightbox { position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.9); display: flex; align-items: center; justify-content: center; z-index: 1000; cursor: pointer; }
        .lightbox img { max-width: 90%; max-height: 90%; border-radius: 1rem; }
        .urgence-critique { background: #fee2e2; border-left: 4px solid #dc2626; animation: pulseRed 2s infinite; }
        .urgence-urgent { background: #ffedd5; border-left: 4px solid #f97316; }
        .urgence-normal { background: #f0fdf4; border-left: 4px solid #22c55e; }
        .calendar-grid { display: grid; grid-template-columns: repeat(7, 1fr); gap: 8px; }
        .calendar-day { padding: 12px 8px; border-radius: 12px; background: white; border: 1px solid #e2e8f0; transition: all 0.2s; cursor: pointer; min-height: 85px; text-align: center; }
        .calendar-day:hover { background: #eff6ff; transform: scale(1.02); }
        .calendar-day.today { background: #dbeafe; border: 2px solid #2563eb; }
        .calendar-day.has-event { background: #fef3c7; }
        .weekday { font-weight: bold; text-align: center; padding: 10px; background: #f1f5f9; border-radius: 10px; }
        .stat-card { transition: all 0.3s ease; cursor: pointer; }
        .stat-card:hover { transform: translateY(-5px); }
        body.dark-mode { background-color: #0f172a; color: #f1f5f9; }
        body.dark-mode .bg-white { background-color: #1e293b; color: #e2e8f0; }
        body.dark-mode .bg-slate-50 { background-color: #0f172a; }
        body.dark-mode .border { border-color: #334155; }
        body.dark-mode .bg-slate-100 { background-color: #334155; }
        body.dark-mode .text-slate-900 { color: #f1f5f9; }
        body.dark-mode .calendar-day { background: #1e293b; border-color: #475569; color: #e2e8f0; }
        body.dark-mode .weekday { background: #334155; }
        .sidebar { transition: width 0.3s ease; }
        @media print { .no-print { display: none; } }
        .stat-clickable { cursor: pointer; }
        .photo-preview-pdf { max-width: 150px; margin: 8px; border-radius: 8px; box-shadow: 0 2px 8px rgba(0,0,0,0.1); }
        .gantt-container-custom { background: white; border-radius: 1rem; padding: 1rem; box-shadow: 0 1px 3px rgba(0,0,0,0.1); }
        body.dark-mode .gantt-container-custom { background: #1e293b; }
        .gantt-bar-anim { transition: width 0.3s ease; }
        @media print {
            body { background: white; padding: 0; margin: 0; }
            .no-print, .sidebar, .btn-click, button, .toast-notif { display: none !important; }
            .page { display: block !important; }
            .bg-white, .bg-slate-50, .bg-slate-100 { background: white !important; color: black !important; }
            .border { border-color: #ddd !important; }
            .photo-preview-pdf { max-width: 120px; page-break-inside: avoid; }
        }
        .drop-zone {
            border: 2px dashed #cbd5e1;
            border-radius: 1rem;
            transition: all 0.3s;
            cursor: pointer;
        }
        .drop-zone:hover, .drop-zone.drag-over {
            border-color: #3b82f6;
            background-color: #eff6ff;
        }
        .signature-canvas {
            border: 1px solid #e2e8f0;
            border-radius: 0.5rem;
            background: white;
            cursor: crosshair;
        }
        .notification-badge {
            position: relative;
        }
        .notification-badge::after {
            content: attr(data-count);
            position: absolute;
            top: -8px;
            right: -8px;
            background: #ef4444;
            color: white;
            border-radius: 50%;
            padding: 2px 6px;
            font-size: 10px;
            font-weight: bold;
        }
        
        /* ============================================ */
        /* SEUL AJOUT : STYLES POUR AMÉLIORER LE RENDU MOBILE SANS CHANGER LE DESIGN */
        /* ============================================ */
        @media (max-width: 768px) {
            /* Améliore la lisibilité sur mobile */
            html {
                -webkit-text-size-adjust: 100%;
            }
            /* Empêche le zoom automatique sur les inputs iOS */
            input, select, textarea {
                font-size: 16px !important;
            }
            /* Ajuste le padding du main sur mobile */
            main {
                padding: 16px !important;
            }
            /* Réduit légèrement les titres sur mobile */
            h1 {
                font-size: 1.8rem !important;
            }
            /* Les cartes de statistiques en 2 colonnes sur mobile */
            #stats-summary {
                grid-template-columns: repeat(2, 1fr) !important;
                gap: 12px !important;
            }
            /* Ajuste les tableaux pour qu'ils soient scrollables horizontalement */
            .overflow-x-auto {
                -webkit-overflow-scrolling: touch;
            }
            /* Réduit le padding des cellules de tableau */
            .table-historique th, .table-historique td {
                padding: 8px !important;
            }
            /* Calendrier plus compact sur mobile */
            .calendar-grid {
                gap: 4px !important;
            }
            .calendar-day {
                min-height: 65px !important;
                padding: 6px 4px !important;
                font-size: 12px !important;
            }
            .calendar-day .font-bold {
                font-size: 14px !important;
            }
            /* Ajuste les graphiques */
            canvas {
                max-height: 250px !important;
            }
            /* Menu sidebar amélioré pour mobile - le menu existe toujours */
            .sidebar {
                position: fixed;
                z-index: 1050;
                transform: translateX(-100%);
                transition: transform 0.3s ease;
                width: 260px !important;
            }
            .sidebar.open {
                transform: translateX(0);
            }
            /* Overlay pour fermer le menu */
            .sidebar-overlay {
                position: fixed;
                top: 0;
                left: 0;
                right: 0;
                bottom: 0;
                background: rgba(0,0,0,0.5);
                z-index: 1040;
                display: none;
            }
            .sidebar-overlay.open {
                display: block;
            }
            /* Bouton menu mobile */
            .mobile-menu-btn {
                display: flex;
                position: fixed;
                bottom: 20px;
                right: 20px;
                width: 56px;
                height: 56px;
                border-radius: 28px;
                background: #2563eb;
                color: white;
                align-items: center;
                justify-content: center;
                box-shadow: 0 4px 12px rgba(0,0,0,0.3);
                z-index: 1030;
                cursor: pointer;
                border: none;
            }
            .mobile-menu-btn:active {
                transform: scale(0.95);
            }
        }
        
        @media (min-width: 769px) {
            .mobile-menu-btn, .mobile-menu-btn-margin {
                display: none !important;
            }
        }
        
        /* Animation pour le menu */
        .sidebar {
            transition: transform 0.3s cubic-bezier(0.2, 0.9, 0.4, 1.1);
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-900 font-sans" id="app-body">
    <!-- Overlay pour fermer le menu sur mobile -->
    <div class="sidebar-overlay" id="sidebarOverlay" onclick="closeMobileSidebar()"></div>
    
    <div class="flex h-screen overflow-hidden">
        <aside class="sidebar w-72 bg-slate-900 text-white flex flex-col shadow-2xl transition-all duration-300 overflow-y-auto no-print" id="sidebar">
            <div class="p-6 flex justify-between items-center">
                <div class="text-2xl font-extrabold text-blue-400 italic sidebar-text">DST TOOL PRO</div>
                <button onclick="toggleSidebar()" class="text-white hover:text-blue-400 transition-all">
                    <i class="fas fa-chevron-left" id="sidebarToggleIcon"></i>
                </button>
            </div>
            <nav class="flex-1 px-4 space-y-2">
                <button onclick="showPage('dashboard')" class="w-full flex items-center p-3 rounded-lg hover:bg-slate-800 transition-all hover:translate-x-1 btn-click">
                    <i class="fas fa-chart-line mr-3 w-5"></i><span class="sidebar-text">Dashboard</span>
                </button>
                <button onclick="showPage('calendrier')" class="w-full flex items-center p-3 rounded-lg hover:bg-slate-800 transition-all hover:translate-x-1 btn-click">
                    <i class="fas fa-calendar-alt mr-3 w-5"></i><span class="sidebar-text">Calendrier</span>
                </button>
                <button onclick="showPage('gantt')" class="w-full flex items-center p-3 rounded-lg hover:bg-slate-800 transition-all hover:translate-x-1 btn-click">
                    <i class="fas fa-chart-gantt mr-3 w-5"></i><span class="sidebar-text">Diagramme Gantt</span>
                </button>
                <button onclick="openNewIntervention()" class="w-full flex items-center p-3 rounded-lg bg-blue-600 hover:bg-blue-700 transition-all font-bold mt-4 shadow-lg btn-click">
                    <i class="fas fa-plus mr-3 w-5"></i><span class="sidebar-text">Nouvelle DI</span>
                </button>
                <button onclick="showPage('parc')" class="w-full flex items-center p-3 rounded-lg hover:bg-slate-800 transition-all hover:translate-x-1 btn-click">
                    <i class="fas fa-tractor mr-3 w-5"></i><span class="sidebar-text">Parc Engins</span>
                </button>
                <button onclick="showPage('historique')" class="w-full flex items-center p-3 rounded-lg hover:bg-slate-800 transition-all hover:translate-x-1 btn-click">
                    <i class="fas fa-history mr-3 w-5"></i><span class="sidebar-text">Historique</span>
                </button>
                <button onclick="showPage('analytics')" class="w-full flex items-center p-3 rounded-lg hover:bg-slate-800 transition-all hover:translate-x-1 btn-click">
                    <i class="fas fa-chart-pie mr-3 w-5"></i><span class="sidebar-text">Analytique</span>
                </button>
                <hr class="my-4 border-slate-700">
                <button onclick="toggleDarkMode()" class="w-full flex items-center p-3 rounded-lg hover:bg-slate-800 transition-all btn-click">
                    <i class="fas fa-moon mr-3 w-5"></i><span class="sidebar-text">Thème sombre/clair</span>
                </button>
                <button onclick="startVoiceCommand()" class="w-full flex items-center p-3 rounded-lg bg-purple-600 hover:bg-purple-700 transition-all btn-click">
                    <i class="fas fa-microphone mr-3 w-5"></i><span class="sidebar-text">Commande vocale</span>
                </button>
                <button onclick="exportData()" class="w-full flex items-center p-3 rounded-lg bg-emerald-600 hover:bg-emerald-700 transition-all btn-click">
                    <i class="fas fa-download mr-3 w-5"></i><span class="sidebar-text">Exporter JSON</span>
                </button>
                <button onclick="exportToExcel()" class="w-full flex items-center p-3 rounded-lg bg-cyan-600 hover:bg-cyan-700 transition-all btn-click">
                    <i class="fas fa-file-excel mr-3 w-5"></i><span class="sidebar-text">Export Excel</span>
                </button>
                <button onclick="exportDashboardToPDF()" class="w-full flex items-center p-3 rounded-lg bg-rose-600 hover:bg-rose-700 transition-all btn-click">
                    <i class="fas fa-file-pdf mr-3 w-5"></i><span class="sidebar-text">Export Dashboard PDF</span>
                </button>
                <label class="w-full flex items-center p-3 rounded-lg bg-amber-600 hover:bg-amber-700 transition-all btn-click cursor-pointer">
                    <i class="fas fa-upload mr-3 w-5"></i><span class="sidebar-text">Importer JSON</span>
                    <input type="file" id="importFile" accept=".json" class="hidden" onchange="importData(this)">
                </label>
            </nav>
        </aside>

        <main class="flex-1 overflow-y-auto p-6 scroll-smooth" id="main-content">
            <!-- TOUT VOTRE CONTENU RESTE IDENTIQUE -->
            <section id="page-dashboard" class="page animate-card">
                <h1 class="text-3xl font-bold mb-6">Tableau de Bord</h1>
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4 mb-8" id="stats-summary"></div>
                <div class="grid grid-cols-1 lg:grid-cols-2 gap-6 mb-8">
                    <div class="bg-white p-6 rounded-2xl shadow-sm border hover-lift">
                        <h2 class="font-bold mb-4"><i class="fas fa-chart-line text-blue-500 mr-2"></i> Évolution des interventions</h2>
                        <canvas id="evolutionChart" height="200"></canvas>
                    </div>
                    <div class="bg-white p-6 rounded-2xl shadow-sm border hover-lift">
                        <h2 class="font-bold mb-4"><i class="fas fa-chart-pie text-purple-500 mr-2"></i> Répartition par criticité</h2>
                        <canvas id="criticiteChart"></canvas>
                    </div>
                </div>
                <div class="grid grid-cols-1 lg:grid-cols-2 gap-6 mb-8">
                    <div class="bg-white p-6 rounded-2xl shadow-sm border hover-lift">
                        <h2 class="font-bold mb-4"><i class="fas fa-chart-bar text-orange-500 mr-2"></i> Interventions par type</h2>
                        <canvas id="typeChart"></canvas>
                    </div>
                    <div class="bg-white p-6 rounded-2xl shadow-sm border hover-lift">
                        <h2 class="font-bold mb-4"><i class="fas fa-gauge-high text-green-500 mr-2"></i> Jauge de criticité globale</h2>
                        <div class="relative pt-4">
                            <div class="flex justify-between text-sm mb-2">
                                <span>🟢 Normal</span>
                                <span>🟠 Urgent</span>
                                <span>🔴 Critique</span>
                            </div>
                            <div class="w-full bg-gray-200 rounded-full h-4 overflow-hidden">
                                <div id="criticite-gauge-normal" class="bg-green-500 h-4 float-left" style="width: 0%"></div>
                                <div id="criticite-gauge-urgent" class="bg-orange-500 h-4 float-left" style="width: 0%"></div>
                                <div id="criticite-gauge-critique" class="bg-red-500 h-4 float-left" style="width: 0%"></div>
                            </div>
                        </div>
                    </div>
                </div>
                <div class="bg-white p-6 rounded-2xl shadow-sm border mb-8">
                    <h2 class="text-xl font-bold mb-4"><i class="fas fa-stopwatch text-red-500 mr-2"></i> Statistiques avancées - Temps d'arrêt</h2>
                    <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                        <div class="text-center p-4 bg-blue-50 rounded-xl">
                            <p class="text-sm text-gray-500">Temps d'arrêt moyen</p>
                            <p class="text-3xl font-bold text-blue-600" id="avg-downtime">0 h</p>
                            <p class="text-xs">par intervention</p>
                        </div>
                        <div class="text-center p-4 bg-red-50 rounded-xl">
                            <p class="text-sm text-gray-500">Temps d'arrêt total</p>
                            <p class="text-3xl font-bold text-red-600" id="total-downtime">0 h</p>
                            <p class="text-xs">cumulé toutes interventions</p>
                        </div>
                        <div class="text-center p-4 bg-green-50 rounded-xl">
                            <p class="text-sm text-gray-500">Disponibilité moyenne</p>
                            <p class="text-3xl font-bold text-green-600" id="availability">100%</p>
                            <p class="text-xs">basé sur 720h/mois</p>
                        </div>
                    </div>
                    <canvas id="downtimeChart" height="80" class="mt-4"></canvas>
                </div>
                <div class="grid grid-cols-1 lg:grid-cols-2 gap-6 mb-8">
                    <div class="bg-white p-6 rounded-2xl shadow-sm border">
                        <h2 class="text-xl font-bold mb-4"><i class="fas fa-tasks text-orange-500 mr-2"></i> Interventions urgentes</h2>
                        <div id="todo-list" class="space-y-3 max-h-96 overflow-y-auto"></div>
                    </div>
                    <div class="bg-white p-6 rounded-2xl shadow-sm border">
                        <h2 class="text-xl font-bold mb-4"><i class="fas fa-clock text-amber-500 mr-2"></i> Maintenance préventive</h2>
                        <div id="preventive-alerts" class="space-y-3 max-h-96 overflow-y-auto"></div>
                    </div>
                </div>
                <div class="bg-white p-6 rounded-2xl shadow-sm border">
                    <h2 class="text-xl font-bold mb-4"><i class="fas fa-chart-simple text-indigo-500 mr-2"></i> Prévisions vs Réalisé</h2>
                    <canvas id="forecastChart" height="100"></canvas>
                </div>
            </section>

            <section id="page-calendrier" class="page hidden">
                <h1 class="text-3xl font-bold mb-6"><i class="fas fa-calendar-alt mr-3 text-blue-500"></i> Calendrier des interventions</h1>
                <div class="bg-white p-6 rounded-2xl shadow-sm border">
                    <div class="flex justify-between items-center mb-6">
                        <button onclick="changeMonth(-1)" class="px-4 py-2 bg-slate-100 rounded-lg hover:bg-slate-200 btn-click"><i class="fas fa-chevron-left"></i> Mois précédent</button>
                        <h2 class="text-2xl font-bold" id="calendar-month-year"></h2>
                        <button onclick="changeMonth(1)" class="px-4 py-2 bg-slate-100 rounded-lg hover:bg-slate-200 btn-click">Mois suivant <i class="fas fa-chevron-right"></i></button>
                    </div>
                    <div class="calendar-grid" id="calendar-grid">
                        <div class="weekday">Lun</div><div class="weekday">Mar</div><div class="weekday">Mer</div><div class="weekday">Jeu</div><div class="weekday">Ven</div><div class="weekday">Sam</div><div class="weekday">Dim</div>
                    </div>
                </div>
            </section>

            <section id="page-gantt" class="page hidden">
                <h1 class="text-3xl font-bold mb-6"><i class="fas fa-chart-gantt mr-3 text-indigo-500"></i> Diagramme de Gantt - Interventions Planifiées</h1>
                <div class="bg-white p-4 rounded-2xl shadow-sm border mb-4 flex flex-wrap gap-3 items-center">
                    <label class="font-semibold">Filtrer par machine :</label>
                    <select id="gantt-machine-filter" class="p-2 border rounded-lg bg-white"></select>
                    <button onclick="renderGanttChart()" class="bg-indigo-600 text-white px-4 py-2 rounded-lg hover:bg-indigo-700 btn-click"><i class="fas fa-sync-alt mr-1"></i> Actualiser</button>
                    <div class="text-sm text-gray-500 ml-auto"><i class="fas fa-info-circle"></i> Barres de progression selon l'échéance (J-...)</div>
                </div>
                <div class="gantt-container-custom" id="gantt-chart-wrapper">
                    <div id="gantt-chart" style="min-height: 400px;"></div>
                    <p id="gantt-empty-msg" class="text-center text-gray-400 py-12 hidden">Aucune intervention planifiée. Renseignez une date prévue (OT) pour voir la planification.</p>
                </div>
            </section>

            <section id="page-edit-inter" class="page hidden">
                <div class="flex justify-between items-center mb-6"><h1 class="text-3xl font-bold">Intervention</h1><button onclick="showPage('dashboard')" class="text-slate-500 hover:text-slate-800">Annuler</button></div>
                <div class="bg-white p-6 rounded-3xl shadow-xl border-t-8 border-blue-500">
                    <form id="main-form" class="space-y-6">
                        <input type="hidden" id="inter-id">
                        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-5 gap-4 bg-slate-100 p-4 rounded-xl">
                            <div><label>Machine *</label><select id="f-machine" class="w-full p-2 rounded border" required></select></div>
                            <div><label>Type</label><select id="f-type" class="w-full p-2 rounded border"><option>Préventive</option><option>Prédictive</option><option>Corrective</option><option>Curative</option></select></div>
                            <div><label>Urgence</label><select id="f-urgence" class="w-full p-2 rounded border"><option value="normal">🟢 Normal</option><option value="urgent">🟠 Urgent</option><option value="critique">🔴 Critique</option></select></div>
                            <div><label>Heures machine</label><input type="number" id="f-heures" class="w-full p-2 rounded border"></div>
                            <div><label>Technicien</label><input type="text" id="f-staff" class="w-full p-2 rounded border"></div>
                        </div>
                        <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                            <div class="bg-blue-50 rounded-xl p-5"><h3 class="font-bold mb-3">📄 DI</h3><label>Date DI *</label><input type="date" id="f-date-di" class="w-full p-2 rounded border mt-1" required><label class="mt-3">Anomalies</label><textarea id="f-di-obs" class="w-full p-2 rounded border mt-1" rows="3"></textarea></div>
                            <div class="bg-orange-50 rounded-xl p-5"><h3 class="font-bold mb-3">🔧 OT (Ordre de Travail)</h3><label>Date OT</label><input type="date" id="f-date-bi" class="w-full p-2 rounded border"><label class="mt-3">Date prévue</label><input type="date" id="f-date-plan" class="w-full p-2 rounded border"><label class="mt-3">Travail à faire</label><textarea id="f-bi-travail" class="w-full p-2 rounded border" rows="2"></textarea></div>
                            <div class="bg-green-50 rounded-xl p-5"><h3 class="font-bold mb-3">✅ RP</h3><label>Date RP</label><input type="date" id="f-date-rp" class="w-full p-2 rounded border"><label class="mt-3">Temps passé (h)</label><input type="number" id="f-duree" class="w-full p-2 rounded border" step="0.5"><label class="mt-3">Travail réalisé</label><textarea id="f-rp-fait" class="w-full p-2 rounded border" rows="2"></textarea><label class="mt-3">Pièces remplacées</label><input type="text" id="f-pieces" class="w-full p-2 rounded border"><label class="mt-3">Photos</label><input type="file" id="fichier-input" accept="image/*" multiple class="w-full text-sm p-1 border rounded" onchange="previewImages(this)"><div id="fichier-preview" class="flex flex-wrap gap-2 mt-2"></div><input type="hidden" id="f-fichiers-data"></div>
                        </div>
                        <div class="bg-purple-50 rounded-xl p-5 border"><h3 class="font-bold mb-3"><i class="fas fa-check-square mr-2"></i> Checklist</h3><div id="checklist-container" class="space-y-2"></div><button type="button" onclick="addChecklistItem()" class="text-purple-600 text-sm mt-2"><i class="fas fa-plus"></i> Ajouter point</button></div>
                        <div class="bg-amber-50 rounded-xl p-5"><h3 class="font-bold mb-3"><i class="fas fa-signature mr-2"></i> Signature numérique</h3><canvas id="signature-canvas" width="400" height="150" class="signature-canvas w-full" style="max-width: 100%; height: auto;"></canvas><div class="flex gap-2 mt-2"><button type="button" onclick="clearSignature()" class="text-sm bg-gray-500 text-white px-3 py-1 rounded">Effacer</button><button type="button" onclick="saveSignature()" class="text-sm bg-blue-500 text-white px-3 py-1 rounded">Enregistrer</button></div><input type="hidden" id="f-signature-data"></div>
                        <div class="bg-gray-50 rounded-xl p-5"><h3 class="font-bold mb-3"><i class="fas fa-comments mr-2"></i> Commentaires</h3><div id="comments-list" class="max-h-32 overflow-y-auto mb-3 space-y-2"></div><div class="flex gap-2"><input type="text" id="new-comment" class="flex-1 p-2 rounded border" placeholder="Ajouter..."><button type="button" onclick="addComment()" class="bg-gray-600 text-white px-4 py-2 rounded-lg">Ajouter</button></div></div>
                        <div class="flex flex-col md:flex-row gap-4 pt-6 border-t">
                            <button type="button" onclick="saveIntervention('Ouvert')" class="flex-1 bg-slate-700 text-white py-3 rounded-xl font-bold btn-click"><i class="fas fa-save mr-2"></i> Enregistrer</button>
                            <button type="button" onclick="saveIntervention('Clôturé')" class="flex-1 bg-green-600 text-white py-3 rounded-xl font-bold btn-click"><i class="fas fa-check-double mr-2"></i> Clôturer</button>
                        </div>
                    </form>
                </div>
            </section>

            <section id="page-historique" class="page hidden">
                <h1 class="text-3xl font-bold mb-6">Historique</h1>
                <div class="bg-white p-4 rounded-xl shadow-sm border mb-6 grid grid-cols-1 md:grid-cols-6 gap-3">
                    <input type="text" id="search-global" placeholder="🔍 Rechercher..." class="p-2 border rounded" onkeyup="renderHistorique()">
                    <select id="filter-machine-select" class="p-2 border rounded" onchange="renderHistorique()"></select>
                    <select id="filter-urgence-select" class="p-2 border rounded" onchange="renderHistorique()"><option value="all">Urgence</option><option value="normal">Normal</option><option value="urgent">Urgent</option><option value="critique">Critique</option></select>
                    <select id="filter-statut-select" class="p-2 border rounded" onchange="renderHistorique()"><option value="all">Statut</option><option value="Ouvert">Ouvert</option><option value="Clôturé">Clôturé</option></select>
                    <select id="filter-type-select" class="p-2 border rounded" onchange="renderHistorique()"><option value="all">Type</option><option value="Préventive">Préventive</option><option value="Prédictive">Prédictive</option><option value="Corrective">Corrective</option><option value="Curative">Curative</option></select>
                    <button onclick="exportMultiplePDF()" class="bg-purple-600 text-white px-4 py-2 rounded-lg btn-click"><i class="fas fa-file-pdf"></i> Export multiple</button>
                </div>
                <div class="bg-white rounded-2xl shadow-sm border overflow-x-auto"><table class="w-full min-w-[900px]"><thead class="bg-slate-100"><tr><th class="p-4">N° DI</th><th>Dates</th><th>Machine</th><th>Anomalie</th><th>Pièces</th><th>Urgence</th><th>Statut</th><th>Actions</th></tr></thead><tbody id="table-historique"></tbody></table></div>
            </section>

            <section id="page-parc" class="page hidden">
                <div class="flex justify-between items-center mb-6"><h1 class="text-3xl font-bold">Parc Engins</h1><button onclick="addMachinePrompt()" class="bg-blue-600 text-white px-4 py-2 rounded-xl btn-click"><i class="fas fa-plus mr-2"></i> Ajouter</button></div>
                <div id="parc-list" class="grid grid-cols-1 md:grid-cols-3 gap-6"></div>
            </section>

            <section id="page-analytics" class="page hidden">
                <h1 class="text-3xl font-bold mb-6"><i class="fas fa-chart-line mr-3 text-indigo-500"></i> Analytique avancée</h1>
                <div class="grid grid-cols-1 lg:grid-cols-2 gap-6 mb-8">
                    <div class="bg-white p-6 rounded-2xl shadow-sm border">
                        <h2 class="font-bold mb-4"><i class="fas fa-chart-line text-blue-500 mr-2"></i> Prévision des pannes</h2>
                        <canvas id="predictionChart" height="200"></canvas>
                        <div id="prediction-insights" class="mt-4 text-sm text-gray-600"></div>
                    </div>
                    <div class="bg-white p-6 rounded-2xl shadow-sm border">
                        <h2 class="font-bold mb-4"><i class="fas fa-chart-simple text-green-500 mr-2"></i> Performance des techniciens</h2>
                        <canvas id="techPerformanceChart" height="200"></canvas>
                    </div>
                </div>
                <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
                    <div class="bg-white p-6 rounded-2xl shadow-sm border">
                        <h2 class="font-bold mb-4"><i class="fas fa-chart-pie text-orange-500 mr-2"></i> Interventions par type</h2>
                        <canvas id="analyticsTypeChart" height="200"></canvas>
                    </div>
                    <div class="bg-white p-6 rounded-2xl shadow-sm border">
                        <h2 class="font-bold mb-4"><i class="fas fa-chart-bar text-red-500 mr-2"></i> Interventions par machine</h2>
                        <canvas id="machineFrequencyChart" height="200"></canvas>
                    </div>
                </div>
            </section>
        </main>
    </div>

    <!-- Bouton menu mobile (FAB) - Apparaît uniquement sur mobile -->
    <button class="mobile-menu-btn" onclick="toggleMobileSidebar()">
        <i class="fas fa-bars text-2xl"></i>
    </button>

    <script>
        // TOUTES VOS FONCTIONS ORIGINALES RESTENT IDENTIQUES
        let nextDiNumber = parseInt(localStorage.getItem('dst_next_di_number')) || 1;
        let machines = JSON.parse(localStorage.getItem('dst_pro_machines')) || [{ id: 1, nom: "Pelle Cat 320", num: "P-01", heures: 1200, seuilMaintenance: 500 }, { id: 2, nom: "Grue Grove 150t", num: "G-15", heures: 3400, seuilMaintenance: 500 }];
        let interventions = JSON.parse(localStorage.getItem('dst_pro_inters')) || [];
        let modificationLogs = JSON.parse(localStorage.getItem('dst_modification_logs')) || [];
        let currentMonth = new Date().getMonth();
        let currentYear = new Date().getFullYear();
        let chartType, chartCriticite, chartEvolution, chartDowntime, chartForecast, chartPrediction, chartTechPerformance, chartAnalyticsType, chartMachineFrequency;
        let signatureDrawing = false;
        let signatureCanvas, signatureCtx;

        // NOUVELLES FONCTIONS POUR LE MENU MOBILE (AJOUTÉES SANS MODIFIER LES EXISTANTES)
        function toggleMobileSidebar() {
            const sidebar = document.getElementById('sidebar');
            const overlay = document.getElementById('sidebarOverlay');
            sidebar.classList.toggle('open');
            overlay.classList.toggle('open');
        }
        
        function closeMobileSidebar() {
            const sidebar = document.getElementById('sidebar');
            const overlay = document.getElementById('sidebarOverlay');
            sidebar.classList.remove('open');
            overlay.classList.remove('open');
        }

        // VOS FONCTIONS ORIGINALES (conservées telles quelles)
        function toggleSidebar() { document.getElementById('sidebar').classList.toggle('sidebar-collapsed'); }
        
        function showToast(msg, type = 'success') { const t = document.createElement('div'); t.className = `toast-notif px-6 py-3 rounded-xl shadow-2xl text-white font-bold ${type === 'success' ? 'bg-green-600' : type === 'error' ? 'bg-red-600' : 'bg-blue-600'}`; t.innerHTML = `<i class="fas ${type === 'success' ? 'fa-check-circle' : type === 'error' ? 'fa-exclamation-triangle' : 'fa-info-circle'} mr-2"></i> ${msg}`; document.body.appendChild(t); setTimeout(() => t.remove(), 3000); }
        
        function exportData() { const data = { machines, interventions, nextDiNumber, modificationLogs }; const b = new Blob([JSON.stringify(data, null, 2)], { type: 'application/json' }); const a = document.createElement('a'); a.href = URL.createObjectURL(b); a.download = `dst_backup_${Date.now()}.json`; a.click(); showToast("Exporté !"); }
        
        function exportToExcel() { const wsData = interventions.map(i => ({ "N° DI": i.diNumber, Machine: i.machineName, Type: i.type, Urgence: i.urgence, DateDI: i.dateDI, DateRP: i.dateRP, "Temps arrêt(h)": i.duree || 0, Statut: i.status, Technicien: i.tech || "" })); const ws = XLSX.utils.json_to_sheet(wsData); const wb = XLSX.utils.book_new(); XLSX.utils.book_append_sheet(wb, ws, "Interventions"); XLSX.writeFile(wb, `dst_interventions_${Date.now()}.xlsx`); showToast("Export Excel terminé !"); }
        
        function exportDashboardToPDF() { const element = document.getElementById('page-dashboard'); const opt = { margin: [0.5, 0.5, 0.5, 0.5], filename: `dashboard_dst_${Date.now()}.pdf`, image: { type: 'jpeg', quality: 0.98 }, html2canvas: { scale: 2, useCORS: true }, jsPDF: { unit: 'in', format: 'a4', orientation: 'landscape' } }; html2pdf().set(opt).from(element).save(); showToast("Export PDF du dashboard lancé !"); }
        
        function importData(input) { const f = input.files[0]; if (!f) return; const r = new FileReader(); r.onload = e => { try { const d = JSON.parse(e.target.result); if (d.machines) machines = d.machines; if (d.interventions) interventions = d.interventions; if (d.nextDiNumber) nextDiNumber = d.nextDiNumber; if (d.modificationLogs) modificationLogs = d.modificationLogs; localStorage.setItem('dst_next_di_number', nextDiNumber); saveDB(); showToast("Importé !"); } catch (err) { showToast("Fichier invalide", "error"); } }; r.readAsText(f); input.value = ''; }
        
        function saveDB() { localStorage.setItem('dst_pro_machines', JSON.stringify(machines)); localStorage.setItem('dst_pro_inters', JSON.stringify(interventions)); localStorage.setItem('dst_next_di_number', nextDiNumber); localStorage.setItem('dst_modification_logs', JSON.stringify(modificationLogs)); initUI(); updateCharts(); updateDowntimeStats(); updateAnalytics(); if (document.getElementById('page-gantt') && !document.getElementById('page-gantt').classList.contains('hidden')) renderGanttChart(); checkPreventiveMaintenance(); }
        
        function logModification(entityType, entityId, action, details) { modificationLogs.unshift({ id: Date.now(), date: new Date().toISOString(), entityType, entityId, action, details, user: "Technicien" }); if (modificationLogs.length > 1000) modificationLogs = modificationLogs.slice(0, 1000); localStorage.setItem('dst_modification_logs', JSON.stringify(modificationLogs)); }
        
        function showPage(id) { document.querySelectorAll('.page').forEach(p => p.classList.add('hidden')); document.getElementById('page-' + id).classList.remove('hidden'); if (id === 'dashboard') { updateCharts(); updateDowntimeStats(); checkPreventiveMaintenance(); } if (id === 'calendrier') renderCalendar(); if (id === 'historique') renderHistorique(); if (id === 'gantt') { renderGanttChart(); } if (id === 'analytics') { updateAnalytics(); } closeMobileSidebar(); }
        
        function toggleDarkMode() { document.body.classList.toggle('dark-mode'); const isDark = document.body.classList.contains('dark-mode'); localStorage.setItem('darkMode', isDark); showToast(isDark ? "Mode sombre activé" : "Mode clair activé", "info"); renderGanttChart(); }
        
        if (localStorage.getItem('darkMode') === 'true') document.body.classList.add('dark-mode');
        
        function startVoiceCommand() { const recognition = new (window.SpeechRecognition || window.webkitSpeechRecognition)(); recognition.lang = 'fr-FR'; recognition.onresult = (e) => { const command = e.results[0][0].transcript.toLowerCase(); if (command.includes('nouvelle intervention')) openNewIntervention(); else if (command.includes('dashboard')) showPage('dashboard'); else if (command.includes('historique')) showPage('historique'); else if (command.includes('calendrier')) showPage('calendrier'); else if (command.includes('gantt')) showPage('gantt'); else showToast(`Commande: ${command}`, 'info'); }; recognition.start(); showToast("Parlez maintenant...", 'info'); }
        
        function initSignature() { signatureCanvas = document.getElementById('signature-canvas'); if (!signatureCanvas) return; signatureCtx = signatureCanvas.getContext('2d'); signatureCtx.strokeStyle = '#000'; signatureCtx.lineWidth = 2; let drawing = false; const startDrawing = (e) => { drawing = true; const pos = getCanvasCoordinates(e); signatureCtx.beginPath(); signatureCtx.moveTo(pos.x, pos.y); signatureCtx.lineTo(pos.x, pos.y); signatureCtx.stroke(); }; const draw = (e) => { if (!drawing) return; const pos = getCanvasCoordinates(e); signatureCtx.lineTo(pos.x, pos.y); signatureCtx.stroke(); }; const stopDrawing = () => { drawing = false; signatureCtx.beginPath(); }; const getCanvasCoordinates = (e) => { const rect = signatureCanvas.getBoundingClientRect(); const scaleX = signatureCanvas.width / rect.width; const scaleY = signatureCanvas.height / rect.height; let clientX, clientY; if (e.touches) { clientX = e.touches[0].clientX; clientY = e.touches[0].clientY; } else { clientX = e.clientX; clientY = e.clientY; } return { x: (clientX - rect.left) * scaleX, y: (clientY - rect.top) * scaleY }; }; signatureCanvas.addEventListener('mousedown', startDrawing); signatureCanvas.addEventListener('mousemove', draw); signatureCanvas.addEventListener('mouseup', stopDrawing); signatureCanvas.addEventListener('mouseleave', stopDrawing); signatureCanvas.addEventListener('touchstart', startDrawing); signatureCanvas.addEventListener('touchmove', draw); signatureCanvas.addEventListener('touchend', stopDrawing); }
        
        function clearSignature() { if (signatureCtx) { signatureCtx.clearRect(0, 0, signatureCanvas.width, signatureCanvas.height); document.getElementById('f-signature-data').value = ''; } }
        
        function saveSignature() { if (signatureCanvas) { const dataUrl = signatureCanvas.toDataURL(); document.getElementById('f-signature-data').value = dataUrl; showToast("Signature enregistrée!"); } }
        
        function loadSignature(signatureData) { if (signatureData && signatureCtx) { const img = new Image(); img.onload = () => { signatureCtx.clearRect(0, 0, signatureCanvas.width, signatureCanvas.height); signatureCtx.drawImage(img, 0, 0, signatureCanvas.width, signatureCanvas.height); }; img.src = signatureData; } }
        
        function checkPreventiveMaintenance() {
            const machinesDue = machines.filter(m => {
                const seuil = m.seuilMaintenance || 500;
                const reste = seuil - (m.heures % seuil);
                return reste <= 50 && reste > 0;
            });
            const alertsDiv = document.getElementById('preventive-alerts');
            if (alertsDiv) {
                if (machinesDue.length) {
                    alertsDiv.innerHTML = machinesDue.map(m => {
                        const seuil = m.seuilMaintenance || 500;
                        const reste = seuil - (m.heures % seuil);
                        return `<div class="p-3 rounded-xl bg-yellow-50 border-l-4 border-yellow-500">
                            <div class="flex justify-between items-center">
                                <div><strong>${m.nom}</strong><div class="text-xs">${m.heures} heures - Prochaine maintenance dans ${reste} h</div></div>
                                <i class="fas fa-exclamation-triangle text-yellow-500"></i>
                            </div>
                        </div>`;
                    }).join('');
                    showToast(`${machinesDue.length} machine(s) nécessitent une maintenance préventive bientôt !`, 'info');
                } else {
                    alertsDiv.innerHTML = '<p class="text-slate-400 text-center py-4">✅ Aucune maintenance préventive imminente</p>';
                }
            }
            return machinesDue;
        }
        
        function deletePreviewImage(imgElement, imageSrc, wrapperElement) { wrapperElement.remove(); const currentImagesData = document.getElementById('f-fichiers-data').value; if (currentImagesData) { let imagesArray = JSON.parse(currentImagesData); imagesArray = imagesArray.filter(src => src !== imageSrc); document.getElementById('f-fichiers-data').value = JSON.stringify(imagesArray); } }
        
        function previewImages(input) { const preview = document.getElementById('fichier-preview'); const files = Array.from(input.files); let currentImagesData = document.getElementById('f-fichiers-data').value; let imagesArray = currentImagesData ? JSON.parse(currentImagesData) : []; files.forEach(file => { const reader = new FileReader(); reader.onload = function(e) { imagesArray.push(e.target.result); const wrapper = document.createElement('div'); wrapper.className = 'photo-wrapper'; const img = document.createElement('img'); img.src = e.target.result; img.className = 'photo-thumb'; img.onclick = (ev) => { ev.stopPropagation(); const lightbox = document.createElement('div'); lightbox.className = 'lightbox'; lightbox.innerHTML = `<img src="${e.target.result}">`; lightbox.onclick = () => lightbox.remove(); document.body.appendChild(lightbox); }; const deleteBtn = document.createElement('div'); deleteBtn.className = 'delete-photo-btn'; deleteBtn.innerHTML = '✕'; deleteBtn.onclick = (ev) => { ev.stopPropagation(); deletePreviewImage(img, e.target.result, wrapper); }; wrapper.appendChild(img); wrapper.appendChild(deleteBtn); preview.appendChild(wrapper); document.getElementById('f-fichiers-data').value = JSON.stringify(imagesArray); }; reader.readAsDataURL(file); }); input.value = ''; }
        
        function addChecklistItem() { const container = document.getElementById('checklist-container'); const div = document.createElement('div'); div.className = 'flex items-center gap-2'; div.innerHTML = `<input type="checkbox" class="checklist-check"><input type="text" placeholder="Action à vérifier..." class="flex-1 p-2 border rounded"><button type="button" onclick="this.parentElement.remove()" class="text-red-500">✕</button>`; container.appendChild(div); }
        
        function addComment() { const interId = document.getElementById('inter-id').value; const newComment = document.getElementById('new-comment').value; if (!newComment || !interId) { showToast("Sauvegardez d'abord l'intervention", "error"); return; } const idx = interventions.findIndex(i => i.id == parseInt(interId)); if (idx !== -1) { if (!interventions[idx].comments) interventions[idx].comments = []; interventions[idx].comments.push({ date: new Date().toISOString(), text: newComment }); logModification('intervention', interId, 'comment', `Ajout commentaire: ${newComment.substring(0,50)}`); saveDB(); document.getElementById('new-comment').value = ""; renderComments(interventions[idx].comments); } }
        
        function renderComments(comments) { const div = document.getElementById('comments-list'); if (!comments || !comments.length) { div.innerHTML = '<p class="text-slate-400 italic">Aucun commentaire</p>'; return; } div.innerHTML = comments.map(c => `<div class="text-sm border-b pb-1"><span class="text-xs text-slate-400">${new Date(c.date).toLocaleString()}</span><br>${c.text}</div>`).join(''); }

        function renderCalendar() {
            const firstDay = new Date(currentYear, currentMonth, 1).getDay();
            const daysInMonth = new Date(currentYear, currentMonth + 1, 0).getDate();
            const startOffset = firstDay === 0 ? 6 : firstDay - 1;
            document.getElementById('calendar-month-year').innerHTML = `${new Date(currentYear, currentMonth).toLocaleString('fr', { month: 'long', year: 'numeric' })}`;
            const grid = document.getElementById('calendar-grid');
            while (grid.children.length > 7) grid.removeChild(grid.lastChild);
            for (let i = 0; i < startOffset; i++) { const empty = document.createElement('div'); empty.className = 'calendar-day bg-gray-50 opacity-50'; empty.innerHTML = ''; grid.appendChild(empty); }
            for (let d = 1; d <= daysInMonth; d++) {
                const dateStr = `${currentYear}-${String(currentMonth + 1).padStart(2, '0')}-${String(d).padStart(2, '0')}`;
                const dayEvents = interventions.filter(i => i.datePlan === dateStr || i.dateDI === dateStr);
                const isToday = new Date().toISOString().slice(0, 10) === dateStr;
                const dayDiv = document.createElement('div');
                dayDiv.className = `calendar-day ${isToday ? 'today' : ''} ${dayEvents.length ? 'has-event' : ''}`;
                dayDiv.innerHTML = `<div class="font-bold text-lg">${d}</div>${dayEvents.length ? `<div class="text-xs mt-1 text-blue-600">${dayEvents.length} inter.</div>` : ''}`;
                dayDiv.onclick = () => { if(dayEvents.length) showToast(`${dayEvents.length} intervention(s) ce jour`, 'info'); };
                grid.appendChild(dayDiv);
            }
        }
        
        function changeMonth(delta) { currentMonth += delta; if (currentMonth < 0) { currentMonth = 11; currentYear--; } if (currentMonth > 11) { currentMonth = 0; currentYear++; } renderCalendar(); }

        function printInterventionPDF(id) {
            const inter = interventions.find(i => i.id == id);
            if (!inter) return;
            let photosHtml = '';
            if (inter.images && inter.images.length > 0) {
                photosHtml = `<div class="print-section"><div class="print-section-header">📸 PHOTOS DES PIÈCES / INTERVENTION</div><div class="print-photos-container">${inter.images.map(img => `<img src="${img}" class="print-photo" alt="Photo pièce">`).join('')}</div></div>`;
            }
            const printHtml = `<!DOCTYPE html><html><head><title>Fiche Intervention DST - N°${String(inter.diNumber).padStart(4, '0')}</title><meta charset="UTF-8"><style>*{margin:0;padding:0;box-sizing:border-box;}body{font-family:'Segoe UI',Arial,sans-serif;padding:30px;background:white;color:#1e293b;}.print-header{background:linear-gradient(135deg,#1e3a8a 0%,#3b82f6 100%);color:white;padding:30px;text-align:center;border-radius:16px;margin-bottom:25px;page-break-after:avoid;}.print-header h1{font-size:28px;letter-spacing:2px;margin-bottom:8px;}.print-header p{font-size:18px;opacity:0.9;}.print-header .di-number{font-size:32px;font-weight:bold;margin-top:10px;letter-spacing:3px;}.print-section{border:1px solid #e2e8f0;border-radius:12px;margin-bottom:20px;page-break-inside:avoid;background:white;box-shadow:0 1px 3px rgba(0,0,0,0.05);}.print-section-header{background:#f1f5f9;padding:14px 20px;font-weight:bold;font-size:18px;border-bottom:2px solid #3b82f6;border-radius:12px 12px 0 0;color:#1e40af;}.print-section-content{padding:20px;line-height:1.6;}.print-grid{display:grid;grid-template-columns:1fr 2fr;gap:12px;margin-bottom:8px;}.print-label{font-weight:700;color:#475569;}.print-value{color:#0f172a;}.print-status-badge{display:inline-block;padding:4px 12px;border-radius:20px;font-size:13px;font-weight:bold;}.status-closed{background:#dcfce7;color:#166534;}.status-open{background:#fed7aa;color:#9a3412;}.urgence-critique{background:#fee2e2;color:#991b1b;border-left:4px solid #dc2626;padding:10px;border-radius:8px;}.urgence-urgent{background:#ffedd5;color:#9a3412;border-left:4px solid #f97316;padding:10px;border-radius:8px;}.urgence-normal{background:#f0fdf4;color:#166534;border-left:4px solid #22c55e;padding:10px;border-radius:8px;}.print-photos-container{display:flex;flex-wrap:wrap;gap:15px;padding:15px;justify-content:flex-start;}.print-photo{max-width:180px;max-height:180px;border-radius:8px;box-shadow:0 4px 12px rgba(0,0,0,0.15);border:1px solid #e2e8f0;object-fit:cover;}.print-footer{margin-top:30px;text-align:center;font-size:12px;color:#94a3b8;border-top:1px solid #e2e8f0;padding-top:20px;}@media print{body{padding:0;margin:0;}.print-photo{max-width:150px;max-height:150px;break-inside:avoid;}.print-section{break-inside:avoid;}}</style></head><body>
                <div class="print-header"><h1>DST TOOL PRO</h1><p>SYSTÈME DE GMAO AVANCÉE</p><div class="di-number">FICHE N° ${String(inter.diNumber).padStart(4, '0')}</div></div>
                <div class="print-section"><div class="print-section-header">📄 INFORMATIONS GÉNÉRALES</div><div class="print-section-content"><div class="print-grid"><span class="print-label">Machine :</span><span class="print-value">${inter.machineName || '-'}</span></div><div class="print-grid"><span class="print-label">Type d'intervention :</span><span class="print-value">${inter.type || '-'}</span></div><div class="print-grid"><span class="print-label">Technicien :</span><span class="print-value">${inter.tech || 'Non assigné'}</span></div><div class="print-grid"><span class="print-label">Statut :</span><span class="print-value"><span class="print-status-badge ${inter.status === 'Clôturé' ? 'status-closed' : 'status-open'}">${inter.status || 'Ouvert'}</span></span></div><div class="print-grid"><span class="print-label">Urgence :</span><span class="print-value"><div class="${inter.urgence === 'critique' ? 'urgence-critique' : (inter.urgence === 'urgent' ? 'urgence-urgent' : 'urgence-normal')}" style="display:inline-block; padding:4px 12px;">${inter.urgence === 'critique' ? '🔴 CRITIQUE' : (inter.urgence === 'urgent' ? '🟠 URGENT' : '🟢 NORMAL')}</div></span></div></div></div>
                <div class="print-section"><div class="print-section-header">📄 DEMANDE D'INTERVENTION (DI)</div><div class="print-section-content"><div class="print-grid"><span class="print-label">Date DI :</span><span class="print-value">${inter.dateDI || 'Non renseignée'}</span></div><div class="print-grid"><span class="print-label">Anomalies signalées :</span><span class="print-value">${inter.anomalie || 'Aucune'}</span></div>${inter.heures ? `<div class="print-grid"><span class="print-label">Heures machine :</span><span class="print-value">${inter.heures} h</span></div>` : ''}</div></div>
                <div class="print-section"><div class="print-section-header">🔧 ORDRE DE TRAVAIL (OT)</div><div class="print-section-content"><div class="print-grid"><span class="print-label">Date OT :</span><span class="print-value">${inter.dateBI || 'Non renseignée'}</span></div><div class="print-grid"><span class="print-label">Date prévue :</span><span class="print-value">${inter.datePlan || 'Non planifiée'}</span></div><div class="print-grid"><span class="print-label">Travail à effectuer :</span><span class="print-value">${inter.travailBI || 'Aucune instruction'}</span></div></div></div>
                <div class="print-section"><div class="print-section-header">✅ RAPPORT D'INTERVENTION (RP)</div><div class="print-section-content"><div class="print-grid"><span class="print-label">Date de réalisation :</span><span class="print-value">${inter.dateRP || 'Non clôturée'}</span></div><div class="print-grid"><span class="print-label">Temps passé :</span><span class="print-value">${inter.duree ? inter.duree + ' heures' : 'Non renseigné'}</span></div><div class="print-grid"><span class="print-label">Travail réalisé :</span><span class="print-value">${inter.travailRP || 'Non renseigné'}</span></div><div class="print-grid"><span class="print-label">Pièces remplacées :</span><span class="print-value">${inter.pieces || 'Aucune'}</span></div></div></div>
                ${photosHtml}
                <div class="print-footer">Document généré par DST TOOL PRO - GMAO Avancée<br>Date d'impression : ${new Date().toLocaleString('fr-FR')}</div>
                </body></html>`;
            const printWindow = window.open('', '_blank');
            printWindow.document.write(printHtml);
            printWindow.document.close();
            printWindow.focus();
            setTimeout(() => { printWindow.print(); }, 500);
        }

        function exportMultiplePDF() {
            const filterMachine = document.getElementById('filter-machine-select')?.value || 'all';
            const filterUrgence = document.getElementById('filter-urgence-select')?.value || 'all';
            const filterStatut = document.getElementById('filter-statut-select')?.value || 'all';
            let list = interventions;
            if (filterMachine !== 'all') list = list.filter(i => i.machineId == filterMachine);
            if (filterUrgence !== 'all') list = list.filter(i => i.urgence === filterUrgence);
            if (filterStatut !== 'all') list = list.filter(i => i.status === filterStatut);
            if (list.length === 0) { showToast("Aucune intervention à exporter", "error"); return; }
            if (list.length > 10 && !confirm(`${list.length} interventions vont être exportées. Continuer ?`)) return;
            showToast(`Export de ${list.length} intervention(s) en cours...`, 'info');
            let exportCount = 0;
            list.forEach((inter, index) => {
                setTimeout(() => {
                    printInterventionPDF(inter.id);
                    exportCount++;
                    if (exportCount === list.length) showToast(`${list.length} PDF(s) généré(s) !`, 'success');
                }, index * 1000);
            });
        }

        function openNewIntervention() { 
            document.getElementById('main-form').reset(); 
            document.getElementById('inter-id').value = ""; 
            document.getElementById('fichier-preview').innerHTML = ""; 
            document.getElementById('f-fichiers-data').value = ""; 
            document.getElementById('checklist-container').innerHTML = ""; 
            document.getElementById('comments-list').innerHTML = "";
            clearSignature();
            showPage('edit-inter'); 
        }
        
        function editIntervention(id) { 
            const inter = interventions.find(i => i.id == id); 
            if (!inter) return; 
            document.getElementById('inter-id').value = inter.id; 
            document.getElementById('f-machine').value = inter.machineId; 
            document.getElementById('f-date-di').value = inter.dateDI || ''; 
            document.getElementById('f-date-bi').value = inter.dateBI || ''; 
            document.getElementById('f-date-plan').value = inter.datePlan || ''; 
            document.getElementById('f-date-rp').value = inter.dateRP || ''; 
            document.getElementById('f-type').value = inter.type; 
            document.getElementById('f-urgence').value = inter.urgence || 'normal'; 
            document.getElementById('f-heures').value = inter.heures; 
            document.getElementById('f-di-obs').value = inter.anomalie || ''; 
            document.getElementById('f-bi-travail').value = inter.travailBI || ''; 
            document.getElementById('f-staff').value = inter.tech || ''; 
            document.getElementById('f-rp-fait').value = inter.travailRP || ''; 
            document.getElementById('f-pieces').value = inter.pieces || '';
            document.getElementById('f-duree').value = inter.duree || ''; 
            if (inter.signature) loadSignature(inter.signature);
            const preview = document.getElementById('fichier-preview'); preview.innerHTML = '';
            if (inter.images && inter.images.length) {
                inter.images.forEach(src => {
                    const wrapper = document.createElement('div'); wrapper.className = 'photo-wrapper';
                    const img = document.createElement('img'); img.src = src; img.className = 'photo-thumb';
                    img.onclick = () => { const lb = document.createElement('div'); lb.className = 'lightbox'; lb.innerHTML = `<img src="${src}">`; lb.onclick = () => lb.remove(); document.body.appendChild(lb); };
                    const deleteBtn = document.createElement('div'); deleteBtn.className = 'delete-photo-btn'; deleteBtn.innerHTML = '✕';
                    deleteBtn.onclick = (ev) => { ev.stopPropagation(); deletePreviewImage(img, src, wrapper); };
                    wrapper.appendChild(img); wrapper.appendChild(deleteBtn); preview.appendChild(wrapper);
                });
                document.getElementById('f-fichiers-data').value = JSON.stringify(inter.images);
            }
            renderComments(inter.comments || []); 
            showPage('edit-inter'); 
        }
        
        function saveIntervention(status) {
            const id = document.getElementById('inter-id').value;
            const machineId = parseInt(document.getElementById('f-machine').value);
            const machine = machines.find(m => m.id === machineId);
            if (!machine) { showToast("Choisissez une machine", "error"); return; }
            let images = [];
            const imagesData = document.getElementById('f-fichiers-data').value;
            if (imagesData) images = JSON.parse(imagesData);
            const signatureData = document.getElementById('f-signature-data').value;
            const interData = {
                id: id ? parseInt(id) : Date.now(),
                diNumber: id ? (interventions.find(i => i.id == id)?.diNumber || nextDiNumber) : nextDiNumber,
                machineId, machineName: `${machine.nom} (${machine.num})`,
                dateDI: document.getElementById('f-date-di').value, dateBI: document.getElementById('f-date-bi').value,
                datePlan: document.getElementById('f-date-plan').value, dateRP: document.getElementById('f-date-rp').value,
                type: document.getElementById('f-type').value, urgence: document.getElementById('f-urgence').value,
                heures: parseInt(document.getElementById('f-heures').value) || 0, anomalie: document.getElementById('f-di-obs').value,
                travailBI: document.getElementById('f-bi-travail').value, tech: document.getElementById('f-staff').value,
                travailRP: document.getElementById('f-rp-fait').value, pieces: document.getElementById('f-pieces').value,
                duree: parseFloat(document.getElementById('f-duree').value) || 0, status: status,
                comments: interventions.find(i => i.id == parseInt(id))?.comments || [],
                images: images,
                signature: signatureData || null
            };
            const isNew = !id;
            if (id) { const idx = interventions.findIndex(i => i.id == id); interventions[idx] = interData; logModification('intervention', id, 'update', `Mise à jour intervention ${interData.diNumber}`); }
            else { interventions.unshift(interData); nextDiNumber++; localStorage.setItem('dst_next_di_number', nextDiNumber); logModification('intervention', interData.id, 'create', `Création intervention ${interData.diNumber}`); }
            if (status === 'Clôturé') { 
                machine.heures = interData.heures;
                logModification('machine', machine.id, 'update', `Mise à jour heures machine à ${interData.heures}`);
            }
            saveDB(); 
            showToast(`Intervention ${status === 'Clôturé' ? 'clôturée' : 'sauvegardée'} !`); 
            showPage('dashboard');
        }

        function navigateToHistoryWithFilters(filters) { const statutSelect = document.getElementById('filter-statut-select'); const urgenceSelect = document.getElementById('filter-urgence-select'); if (filters.status && statutSelect) statutSelect.value = filters.status; if (filters.urgence && urgenceSelect) urgenceSelect.value = filters.urgence; showPage('historique'); renderHistorique(); }

        function updateDowntimeStats() {
            const closedInterventions = interventions.filter(i => i.status === 'Clôturé' && i.duree > 0);
            const totalDowntime = closedInterventions.reduce((sum, i) => sum + (i.duree || 0), 0);
            const avgDowntime = closedInterventions.length ? (totalDowntime / closedInterventions.length).toFixed(1) : 0;
            const totalPossibleHours = interventions.length * 24;
            const availability = totalPossibleHours > 0 ? Math.max(0, 100 - (totalDowntime / totalPossibleHours * 100)).toFixed(1) : 100;
            document.getElementById('avg-downtime').innerText = `${avgDowntime} h`;
            document.getElementById('total-downtime').innerText = `${totalDowntime} h`;
            document.getElementById('availability').innerText = `${availability}%`;
            const machinesDowntime = {};
            closedInterventions.forEach(i => { machinesDowntime[i.machineName] = (machinesDowntime[i.machineName] || 0) + (i.duree || 0); });
            const sorted = Object.entries(machinesDowntime).sort((a,b) => b[1] - a[1]).slice(0,5);
            if (chartDowntime) chartDowntime.destroy();
            const ctx = document.getElementById('downtimeChart')?.getContext('2d');
            if (ctx && sorted.length) chartDowntime = new Chart(ctx, { type: 'bar', data: { labels: sorted.map(s => s[0]), datasets: [{ label: 'Temps d\'arrêt (heures)', data: sorted.map(s => s[1]), backgroundColor: '#ef4444', borderRadius: 8 }] }, options: { responsive: true, maintainAspectRatio: true, plugins: { legend: { position: 'bottom' } } } });
            else if (ctx) chartDowntime = new Chart(ctx, { type: 'bar', data: { labels: ['Aucune donnée'], datasets: [{ label: 'Temps d\'arrêt', data: [0], backgroundColor: '#ef4444' }] }, options: { responsive: true } });
        }

        function updateCharts() {
            const types = { Préventive: 0, Prédictive: 0, Corrective: 0, Curative: 0 };
            const urgence = { normal: 0, urgent: 0, critique: 0 };
            const evolution = {};
            interventions.forEach(i => { 
                types[i.type] = (types[i.type] || 0) + 1; 
                urgence[i.urgence || 'normal'] = (urgence[i.urgence || 'normal'] || 0) + 1;
                if (i.dateDI) { const mois = i.dateDI.substring(0, 7); evolution[mois] = (evolution[mois] || 0) + 1; }
            });
            const total = interventions.length || 1;
            document.getElementById('criticite-gauge-normal').style.width = `${(urgence.normal / total) * 100}%`;
            document.getElementById('criticite-gauge-urgent').style.width = `${(urgence.urgent / total) * 100}%`;
            document.getElementById('criticite-gauge-critique').style.width = `${(urgence.critique / total) * 100}%`;
            
            if (chartType) chartType.destroy(); if (chartCriticite) chartCriticite.destroy(); if (chartEvolution) chartEvolution.destroy();
            
            const ctxType = document.getElementById('typeChart')?.getContext('2d');
            const ctxCrit = document.getElementById('criticiteChart')?.getContext('2d');
            const ctxEvo = document.getElementById('evolutionChart')?.getContext('2d');
            
            if (ctxType) chartType = new Chart(ctxType, { type: 'bar', data: { labels: Object.keys(types), datasets: [{ label: 'Nb interventions', data: Object.values(types), backgroundColor: '#3b82f6', borderRadius: 8 }] }, options: { responsive: true } });
            if (ctxCrit) chartCriticite = new Chart(ctxCrit, { type: 'doughnut', data: { labels: ['Normal', 'Urgent', 'Critique'], datasets: [{ data: [urgence.normal, urgence.urgent, urgence.critique], backgroundColor: ['#22c55e', '#f97316', '#ef4444'], borderWidth: 0 }] }, options: { responsive: true } });
            
            const sortedMonths = Object.keys(evolution).sort();
            if (ctxEvo && sortedMonths.length) chartEvolution = new Chart(ctxEvo, { type: 'line', data: { labels: sortedMonths, datasets: [{ label: 'Interventions', data: sortedMonths.map(m => evolution[m]), borderColor: '#3b82f6', backgroundColor: 'rgba(59,130,246,0.1)', fill: true, tension: 0.4 }] }, options: { responsive: true } });
            
            const ctxForecast = document.getElementById('forecastChart')?.getContext('2d');
            if (ctxForecast) {
                const planned = interventions.filter(i => i.datePlan && i.status === 'Ouvert').length;
                const completed = interventions.filter(i => i.status === 'Clôturé').length;
                if (chartForecast) chartForecast.destroy();
                chartForecast = new Chart(ctxForecast, { type: 'bar', data: { labels: ['Planifiées', 'Réalisées'], datasets: [{ label: 'Interventions', data: [planned, completed], backgroundColor: ['#f97316', '#22c55e'], borderRadius: 8 }] }, options: { responsive: true, maintainAspectRatio: true } });
            }
        }

        function updateAnalytics() {
            const machineInterventions = {};
            interventions.forEach(i => {
                if (!machineInterventions[i.machineId]) machineInterventions[i.machineId] = [];
                machineInterventions[i.machineId].push(i);
            });
            const predictions = Object.entries(machineInterventions).map(([machineId, inters]) => {
                const machine = machines.find(m => m.id == machineId);
                const avgInterval = inters.length > 1 ? inters.length / (new Date(inters[0].dateDI || Date.now()) - new Date(inters[inters.length-1].dateDI || Date.now())) * 30 : 30;
                const nextPrediction = avgInterval > 0 ? Math.round(avgInterval) : 30;
                return { machineName: machine?.nom || `Machine ${machineId}`, nextPrediction, interventionsCount: inters.length };
            });
            const ctxPrediction = document.getElementById('predictionChart')?.getContext('2d');
            if (ctxPrediction) {
                if (chartPrediction) chartPrediction.destroy();
                chartPrediction = new Chart(ctxPrediction, { type: 'bar', data: { labels: predictions.slice(0,5).map(p => p.machineName), datasets: [{ label: 'Jours estimés avant prochaine panne', data: predictions.slice(0,5).map(p => p.nextPrediction), backgroundColor: '#8b5cf6', borderRadius: 8 }] }, options: { responsive: true } });
            }
            document.getElementById('prediction-insights').innerHTML = `<i class="fas fa-robot text-purple-500 mr-2"></i> Basé sur ${interventions.length} interventions historiques. Les machines avec le plus d'historique ont des prévisions plus fiables.`;
            
            const techPerformance = {};
            interventions.forEach(i => { if(i.tech) { if(!techPerformance[i.tech]) techPerformance[i.tech] = { count: 0, totalDuree: 0 }; techPerformance[i.tech].count++; techPerformance[i.tech].totalDuree += i.duree || 0; } });
            const techData = Object.entries(techPerformance).map(([name, data]) => ({ name, avgTime: data.count ? (data.totalDuree / data.count).toFixed(1) : 0, count: data.count }));
            const ctxTech = document.getElementById('techPerformanceChart')?.getContext('2d');
            if (ctxTech) {
                if (chartTechPerformance) chartTechPerformance.destroy();
                chartTechPerformance = new Chart(ctxTech, { type: 'bar', data: { labels: techData.map(t => t.name), datasets: [{ label: 'Temps moyen par intervention (heures)', data: techData.map(t => t.avgTime), backgroundColor: '#ec4899', borderRadius: 8 }] }, options: { responsive: true } });
            }
            
            const typeCounts = { Préventive: 0, Prédictive: 0, Corrective: 0, Curative: 0 };
            interventions.forEach(i => { typeCounts[i.type] = (typeCounts[i.type] || 0) + 1; });
            const ctxTypeAnalytics = document.getElementById('analyticsTypeChart')?.getContext('2d');
            if (ctxTypeAnalytics) {
                if (chartAnalyticsType) chartAnalyticsType.destroy();
                chartAnalyticsType = new Chart(ctxTypeAnalytics, { type: 'pie', data: { labels: Object.keys(typeCounts), datasets: [{ data: Object.values(typeCounts), backgroundColor: ['#3b82f6', '#f97316', '#ef4444', '#10b981'] }] }, options: { responsive: true } });
            }
            
            const machineFreq = {};
            interventions.forEach(i => { machineFreq[i.machineName] = (machineFreq[i.machineName] || 0) + 1; });
            const sortedFreq = Object.entries(machineFreq).sort((a,b) => b[1] - a[1]).slice(0,6);
            const ctxMachineFreq = document.getElementById('machineFrequencyChart')?.getContext('2d');
            if (ctxMachineFreq) {
                if (chartMachineFrequency) chartMachineFrequency.destroy();
                chartMachineFrequency = new Chart(ctxMachineFreq, { type: 'bar', data: { labels: sortedFreq.map(f => f[0]), datasets: [{ label: "Nombre d'interventions", data: sortedFreq.map(f => f[1]), backgroundColor: '#f59e0b', borderRadius: 8 }] }, options: { responsive: true } });
            }
        }

        function renderHistorique() {
            const filterMachine = document.getElementById('filter-machine-select')?.value || 'all';
            const filterUrgence = document.getElementById('filter-urgence-select')?.value || 'all';
            const filterStatut = document.getElementById('filter-statut-select')?.value || 'all';
            const filterType = document.getElementById('filter-type-select')?.value || 'all';
            const search = document.getElementById('search-global')?.value.toLowerCase() || '';
            let list = interventions;
            if (filterMachine !== 'all') list = list.filter(i => i.machineId == filterMachine);
            if (filterUrgence !== 'all') list = list.filter(i => i.urgence === filterUrgence);
            if (filterStatut !== 'all') list = list.filter(i => i.status === filterStatut);
            if (filterType !== 'all') list = list.filter(i => i.type === filterType);
            if (search) list = list.filter(i => i.machineName.toLowerCase().includes(search) || (i.anomalie || '').toLowerCase().includes(search) || (i.tech || '').toLowerCase().includes(search));
            document.getElementById('table-historique').innerHTML = list.map(i => `<tr class="border-b text-sm hover:bg-slate-50"><td class="p-4 font-bold text-blue-600">${String(i.diNumber || i.id).padStart(4, '0')}</td><td class="p-4"><div>DI:${i.dateDI || '-'}</div><div>RP:${i.dateRP || '-'}</div></td><td class="font-bold">${i.machineName}</td><td>${i.anomalie?.slice(0, 40) || '-'}</td><td>${i.pieces?.slice(0, 30) || '-'}</td><td><span class="px-2 py-1 rounded-full text-xs ${i.urgence === 'critique' ? 'bg-red-100 text-red-700' : i.urgence === 'urgent' ? 'bg-orange-100 text-orange-700' : 'bg-green-100 text-green-700'}">${i.urgence || 'normal'}</span></td><td><span class="px-2 py-1 rounded-full text-xs ${i.status === 'Clôturé' ? 'bg-green-100 text-green-700' : 'bg-orange-100 text-orange-700'}">${i.status}</span></td><td><button onclick="editIntervention(${i.id})" class="text-blue-600 underline">Éditer</button> <button onclick="printInterventionPDF(${i.id})" class="text-purple-600 underline ml-2"><i class="fas fa-print"></i> PDF</button></td></tr>`).join('');
        }

        function renderParc() { 
            document.getElementById('parc-list').innerHTML = machines.map(m => `<div class="bg-white p-6 rounded-2xl shadow-sm border hover-lift"><h3 class="font-bold text-lg">${m.nom}</h3><p class="text-blue-500">${m.num}</p><p>⏱️ ${m.heures} h</p><p class="text-sm mt-1">🔧 Seuil maintenance: ${m.seuilMaintenance || 500} h</p><div id="qrcode-${m.id}" class="mt-3 flex justify-center"></div><button onclick="alert('QR Code: ${m.num}')" class="mt-2 text-xs bg-gray-100 px-3 py-1 rounded">📱 Afficher QR</button></div>`).join(''); 
            machines.forEach(m => { try { new QRCode(document.getElementById(`qrcode-${m.id}`), { text: m.num, width: 80, height: 80 }); } catch (e) { } }); 
        }
        
        function addMachinePrompt() { 
            const nom = prompt("Nom machine"); 
            if (!nom) return; 
            const num = prompt("Numéro parc"); 
            if (!num) return; 
            const h = parseInt(prompt("Heures actuelles")) || 0; 
            const seuil = parseInt(prompt("Seuil de maintenance préventive (heures)", "500")) || 500;
            machines.push({ id: Date.now(), nom, num, heures: h, seuilMaintenance: seuil }); 
            logModification('machine', Date.now(), 'create', `Ajout machine ${nom}`);
            saveDB(); 
        }

        function renderGanttChart() {
            const filterMachine = document.getElementById('gantt-machine-filter')?.value || 'all';
            let interventionsPlanifiees = interventions.filter(i => i.datePlan && i.datePlan.trim() !== '' && i.status !== 'Clôturé');
            if (filterMachine !== 'all') interventionsPlanifiees = interventionsPlanifiees.filter(i => i.machineId == filterMachine);
            interventionsPlanifiees.sort((a,b) => new Date(a.datePlan) - new Date(b.datePlan));
            const ganttDiv = document.getElementById('gantt-chart');
            const emptyMsg = document.getElementById('gantt-empty-msg');
            if (!interventionsPlanifiees.length) {
                ganttDiv.innerHTML = '';
                emptyMsg.classList.remove('hidden');
                return;
            }
            emptyMsg.classList.add('hidden');
            const today = new Date();
            today.setHours(0,0,0,0);
            const html = `<div class="space-y-4"><div class="font-bold mb-2 text-indigo-600">📅 Interventions planifiées (${interventionsPlanifiees.length})</div>${interventionsPlanifiees.map(inter => {
                const planDate = new Date(inter.datePlan);
                const diffTime = planDate - today;
                const daysDiff = Math.ceil(diffTime / (1000 * 60 * 60 * 24));
                let widthPercent = 50;
                let colorClass = 'bg-green-500';
                let label = '';
                if (daysDiff < 0) { colorClass = 'bg-red-600'; label = `Dépassé (${Math.abs(daysDiff)}j)`; widthPercent = Math.min(95, Math.max(30, 80 + daysDiff * 3)); }
                else if (daysDiff === 0) { colorClass = 'bg-orange-600'; label = `Prévue aujourd'hui`; widthPercent = 70; }
                else if (daysDiff <= 2) { colorClass = 'bg-orange-500'; label = `J-${daysDiff} (urgent)`; widthPercent = Math.min(90, 60 + daysDiff * 8); }
                else if (daysDiff <= 7) { colorClass = 'bg-yellow-500'; label = `J-${daysDiff}`; widthPercent = Math.min(85, 50 + daysDiff * 4); }
                else { colorClass = 'bg-green-500'; label = `J-${daysDiff}`; widthPercent = Math.min(80, 40 + daysDiff); }
                widthPercent = Math.min(96, Math.max(12, widthPercent));
                return `<div class="hover:bg-slate-50 dark:hover:bg-slate-700 p-3 rounded-xl transition-all">
                            <div class="flex flex-wrap justify-between items-center mb-1">
                                <div class="font-semibold text-base">${inter.machineName} <span class="text-xs text-slate-500">(N°${String(inter.diNumber).slice(-4)})</span></div>
                                <div class="text-sm font-mono">📅 ${inter.datePlan}</div>
                            </div>
                            <div class="w-full bg-gray-200 dark:bg-slate-600 rounded-full h-7 mt-1 overflow-hidden shadow-inner">
                                <div class="${colorClass} h-7 rounded-full text-white text-xs md:text-sm pl-2 leading-7 font-medium transition-all duration-500 gantt-bar-anim" style="width: ${widthPercent}%">${label || (daysDiff>0?`J-${daysDiff}`:`J+${Math.abs(daysDiff)}`)}</div>
                            </div>
                            <div class="text-xs text-slate-500 mt-1 truncate">${inter.travailBI ? inter.travailBI.substring(0, 60) : (inter.anomalie ? inter.anomalie.substring(0,60) : 'Aucune description')}</div>
                        </div>`;
            }).join('')}</div>`;
            ganttDiv.innerHTML = html;
        }

        let autoSaveInterval = setInterval(() => {
            if (interventions.length) {
                localStorage.setItem('dst_auto_backup', JSON.stringify({ interventions, machines, nextDiNumber, modificationLogs, timestamp: Date.now() }));
                console.log('✅ Sauvegarde auto effectuée');
            }
        }, 300000);

        function checkUpcomingInterventions() {
            if (!("Notification" in window)) return;
            if (Notification.permission === 'granted') {
                const tomorrow = new Date(Date.now() + 86400000).toISOString().slice(0,10);
                interventions.forEach(i => {
                    if (i.datePlan === tomorrow && i.status !== 'Clôturé') {
                        new Notification(`🔔 Intervention prévue demain : ${i.machineName}`, { body: i.anomalie?.slice(0, 50) || i.travailBI?.slice(0, 50) || "Prévoir intervention" });
                    }
                });
            } else if (Notification.permission !== 'denied') {
                Notification.requestPermission();
            }
        }
        setInterval(checkUpcomingInterventions, 3600000);
        setTimeout(() => { if (Notification.permission === 'default') Notification.requestPermission(); }, 5000);

        function initUI() {
            const selects = ['f-machine', 'filter-machine-select']; 
            selects.forEach(sId => { 
                const sel = document.getElementById(sId); 
                if (!sel) return; 
                const val = sel.value; 
                sel.innerHTML = sId.includes('filter') ? '<option value="all">-- Tous --</option>' : '<option value="">Choisir...</option>'; 
                machines.forEach(m => sel.innerHTML += `<option value="${m.id}">${m.num} - ${m.nom}</option>`); 
                sel.value = val; 
            });
            const ganttFilter = document.getElementById('gantt-machine-filter');
            if(ganttFilter) { ganttFilter.innerHTML = '<option value="all">Toutes les machines</option>'; machines.forEach(m => ganttFilter.innerHTML += `<option value="${m.id}">${m.num} - ${m.nom}</option>`); ganttFilter.value = 'all'; }
            
            const ouvertes = interventions.filter(i => i.status === 'Ouvert').length;
            const cloturees = interventions.filter(i => i.status === 'Clôturé').length;
            const critiques = interventions.filter(i => i.urgence === 'critique' && i.status !== 'Clôturé').length;
            const total = interventions.length || 1;
            
            document.getElementById('stats-summary').innerHTML = `
                <div onclick="navigateToHistoryWithFilters({ status: 'Ouvert' })" class="bg-gradient-to-br from-orange-500 to-orange-600 text-white p-5 rounded-2xl shadow-lg stat-card stat-clickable"><div class="flex items-center justify-between"><div><p class="text-xs opacity-90">À faire</p><p class="text-4xl font-bold">${ouvertes}</p></div><i class="fas fa-clipboard-list text-4xl opacity-50"></i></div><div class="mt-2 text-xs">${Math.round((ouvertes/total)*100)}% du total</div></div>
                <div onclick="navigateToHistoryWithFilters({ status: 'Clôturé' })" class="bg-gradient-to-br from-green-600 to-green-700 text-white p-5 rounded-2xl shadow-lg stat-card stat-clickable"><div class="flex items-center justify-between"><div><p class="text-xs opacity-90">Clôturées</p><p class="text-4xl font-bold">${cloturees}</p></div><i class="fas fa-check-circle text-4xl opacity-50"></i></div><div class="mt-2 text-xs">Taux clôture ${Math.round((cloturees/total)*100)}%</div></div>
                <div onclick="navigateToHistoryWithFilters({ urgence: 'critique' })" class="bg-gradient-to-br from-red-600 to-red-700 text-white p-5 rounded-2xl shadow-lg stat-card stat-clickable"><div class="flex items-center justify-between"><div><p class="text-xs opacity-90">Critiques</p><p class="text-4xl font-bold">${critiques}</p></div><i class="fas fa-exclamation-triangle text-4xl opacity-50"></i></div><div class="mt-2 text-xs">${critiques} intervention(s) critique(s) non clôturées</div></div>
                <div class="bg-gradient-to-br from-blue-600 to-blue-700 text-white p-5 rounded-2xl shadow-lg stat-card"><div class="flex items-center justify-between"><div><p class="text-xs opacity-90">Machines</p><p class="text-4xl font-bold">${machines.length}</p></div><i class="fas fa-tractor text-4xl opacity-50"></i></div><div class="mt-2 text-xs">Parc total</div></div>`;
            
            document.getElementById('todo-list').innerHTML = interventions.filter(i => i.status === 'Ouvert' && (i.urgence === 'critique' || i.urgence === 'urgent')).slice(0, 5).map(i => `<div class="flex justify-between p-3 rounded-xl ${i.urgence === 'critique' ? 'urgence-critique' : 'urgence-urgent'}"><div><strong>${i.machineName}</strong><div class="text-xs">${i.anomalie?.slice(0, 40)}</div><span class="text-xs font-semibold">${i.urgence === 'critique' ? '🔴 CRITIQUE' : '🟠 URGENT'}</span></div><button onclick="editIntervention(${i.id})" class="border px-3 py-1 rounded hover:bg-white transition-all">Traiter</button></div>`).join('') || '<p class="text-slate-400">Aucune intervention urgente</p>';
            
            renderHistorique(); 
            renderParc(); 
            renderCalendar(); 
            updateCharts(); 
            updateDowntimeStats(); 
            renderGanttChart();
            checkPreventiveMaintenance();
            initSignature();
        }
        
        initUI(); 
        showPage('dashboard');
    </script>
</body>
</html>
