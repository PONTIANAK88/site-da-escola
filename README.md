# site-da-escola
<html>

<head>
    <style>
        @charset "UTF-8";

/* Importando a fonte Plus Jakarta Sans para um visual limpo e tecnológico */
@import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700;800&display=swap');

/* Configurações Globais */
body {
    font-family: 'Plus Jakarta Sans', sans-serif;
    background-color: #050811; /* Fundo super escuro para destacar o neon */
    transition: background-color 0.5s ease, color 0.5s ease;
    overflow-x: hidden;
}

/* Fundo Dinâmico de Partículas */
#particles-js {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    z-index: -1;
    pointer-events: none; /* Para não bloquear cliques nos botões */
}

/* Efeito Glassmorphism Premium 2026 */
.glass {
    background: rgba(15, 23, 42, 0.45);
    backdrop-filter: blur(20px);
    -webkit-backdrop-filter: blur(20px);
    border: 1px solid rgba(139, 92, 246, 0.15);
    box-shadow: 0 8px 32px rgba(0, 0, 0, 0.2);
    transition: all 0.4s cubic-bezier(0.16, 1, 0.3, 1);
}

.glass:hover {
    border-color: rgba(139, 92, 246, 0.35);
    box-shadow: 0 12px 40px rgba(139, 92, 246, 0.12);
}

/* Modo Claro (Light Mode) */
.light {
    background-color: #f4f4f9;
    color: #0f172a;
}

.light .glass {
    background: rgba(255, 255, 255, 0.75);
    border: 1px solid rgba(139, 92, 246, 0.2);
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.05);
}

.light .text-slate-400 { color: #64748b; }
.light .text-slate-500 { color: #475569; }
.light .bg-slate-900 { background-color: #ffffff; border-color: #e2e8f0; color: #0f172a; }
.light .text-white { color: #0f172a; }

/* Animações de Aparição no Scroll */
.scroll-reveal {
    opacity: 0;
    transform: translateY(40px);
    transition: all 0.8s cubic-bezier(0.16, 1, 0.3, 1);
}

.scroll-reveal.active {
    opacity: 1;
    transform: translateY(0);
}

/* Paginação Customizada e Elegante */
.page-link {
    cursor: pointer;
    padding: 8px 16px;
    border-radius: 8px;
    font-size: 13px;
    font-weight: 800;
    transition: all 0.3s ease;
}

.page-link.active {
    background: #8b5cf6;
    color: white;
    box-shadow: 0 0 15px rgba(139, 92, 246, 0.4);
    transform: scale(1.05);
}

.page-link:hover:not(.active) {
    background: rgba(139, 92, 246, 0.15);
    color: #a78bfa;
}

/* Customização da Barra de Rolagem (Scrollbar) */
::-webkit-scrollbar {
    width: 6px;
    height: 6px;
}
::-webkit-scrollbar-track {
    background: #050811;
}
.light ::-webkit-scrollbar-track {
    background: #e2e8f0;
}
::-webkit-scrollbar-thumb {
    background: #4c1d95;
    border-radius: 10px;
}
::-webkit-scrollbar-thumb:hover {
    background: #8b5cf6;
}

/* Ajustes para Impressão (Exportar PDF) */
@media print {
    .no-print {
        display: none !important;
    }
    body {
        background: white !important;
        color: black !important;
    }
    .glass {
        background: white !important;
        border: 1px solid #cbd5e1 !important;
        box-shadow: none !important;
        break-inside: avoid;
    }
    #particles-js {
        display: none !important;
    }
    canvas {
        max-width: 100% !important;
    }
}

    </style>
</head>

<body>

    <!DOCTYPE html>
<html lang="pt-BR" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SleepAnalytics PRO | Dashboard 2026</title>
    
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    colors: {
                        brand: {
                            400: '#a78bfa', 500: '#8b5cf6', 600: '#7c3aed',
                        },
                        dark: '#050811',
                        surface: '#0f172a'
                    }
                }
            }
        }
    </script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <script src="https://unpkg.com/lucide@latest"></script>
    <link rel="stylesheet" href="style.css">
</head>
<body class="bg-dark text-slate-200 antialiased font-sans">

    <canvas id="particles-js"></canvas>

    <nav class="sticky top-4 z-50 px-6 py-4 glass no-print mx-4 rounded-2xl flex justify-between items-center shadow-2xl">
        <div class="flex items-center gap-3">
            <div class="p-2 bg-brand-600 rounded-lg shadow-[0_0_15px_rgba(139,92,246,0.5)]">
                <i data-lucide="bar-chart-3" class="text-white"></i>
            </div>
            <div>
                <h1 class="text-xl font-bold tracking-tight">Sleep<span class="text-brand-500">Insights</span></h1>
                <p class="text-[9px] text-slate-500 font-bold uppercase tracking-[0.2em]">Angelo Gabriel • 2026</p>
            </div>
        </div>

        <div class="flex items-center gap-4">
            <button onclick="toggleTheme()" class="p-2 hover:bg-brand-500/10 rounded-full transition-all">
                <i data-lucide="sun" id="theme-icon"></i>
            </button>
            <div class="h-6 w-[1px] bg-slate-800 mx-2"></div>
            <button onclick="exportCSV()" class="bg-brand-600 hover:bg-brand-500 px-4 py-2 rounded-xl text-xs font-bold transition-all shadow-lg hover:scale-105 active:scale-95">
                EXPORTAR DADOS
            </button>
        </div>
    </nav>

    <main class="container mx-auto px-4 pb-20 mt-12">
        
        <header class="text-center mb-16 scroll-reveal">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-brand-500/10 border border-brand-500/20 text-brand-400 text-[10px] font-bold uppercase mb-6">
                <span class="relative flex h-2 w-2">
                    <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-brand-400 opacity-75"></span>
                    <span class="relative inline-flex rounded-full h-2 w-2 bg-brand-500"></span>
                </span>
                Análise em Tempo Real
            </div>
            <h2 class="text-5xl md:text-7xl font-black text-white mb-6 tracking-tight">O impacto do <span class="text-brand-500">descanso</span></h2>
            <p class="max-w-2xl mx-auto text-slate-400 text-lg leading-relaxed">
                Relatório científico detalhado sobre a correlação entre horas de sono, hábitos digitais e o desempenho acadêmico de 100 estudantes.
            </p>
        </header>

        <section class="grid grid-cols-2 md:grid-cols-4 gap-6 mb-12 scroll-reveal">
            <div class="glass p-6 rounded-3xl group border-l-4 border-brand-500">
                <p class="text-slate-500 text-[10px] font-bold uppercase">Média de Sono</p>
                <h4 class="text-4xl font-black mt-2 text-white" id="stat-sleep-val">0.0h</h4>
            </div>
            <div class="glass p-6 rounded-3xl group border-l-4 border-pink-500">
                <p class="text-slate-500 text-[10px] font-bold uppercase">Uso de Celular</p>
                <h4 class="text-4xl font-black mt-2 text-white" id="stat-screens-val">0%</h4>
            </div>
            <div class="glass p-6 rounded-3xl group border-l-4 border-yellow-500">
                <p class="text-slate-500 text-[10px] font-bold uppercase">Sono em Aula</p>
                <h4 class="text-4xl font-black mt-2 text-white" id="stat-class-val">0%</h4>
            </div>
            <div class="glass p-6 rounded-3xl group border-l-4 border-green-500">
                <p class="text-slate-500 text-[10px] font-bold uppercase">Média Escolar</p>
                <h4 class="text-4xl font-black mt-2 text-white" id="stat-grade-val">0.0</h4>
            </div>
        </section>

        <section class="grid grid-cols-1 lg:grid-cols-2 gap-8 mb-12">
            <div class="glass p-8 rounded-3xl scroll-reveal">
                <div class="flex justify-between items-center mb-8">
                    <h3 class="text-xl font-bold">Rendimento por Faixa de Sono</h3>
                    <i data-lucide="bar-chart" class="text-brand-500 w-5"></i>
                </div>
                <div class="h-[350px]">
                    <canvas id="chartSleepGrades"></canvas>
                </div>
            </div>
            <div class="glass p-8 rounded-3xl scroll-reveal">
                <div class="flex justify-between items-center mb-8">
                    <h3 class="text-xl font-bold">Distribuição de Causas</h3>
                    <i data-lucide="pie-chart" class="text-pink-500 w-5"></i>
                </div>
                <div class="h-[350px]">
                    <canvas id="chartReasons"></canvas>
                </div>
            </div>
        </section>

        <section class="glass p-8 rounded-3xl mb-12 scroll-reveal border-t border-brand-500/30">
            <div class="flex flex-col md:flex-row justify-between items-start md:items-center gap-6 mb-10">
                <div>
                    <h3 class="text-2xl font-bold text-white mb-2">Análise por Disciplina</h3>
                    <p class="text-sm text-slate-400">Selecione uma matéria para ver o impacto específico do sono.</p>
                </div>
                <select id="subject-selector" onchange="updateSubjectAnalysis()" class="bg-slate-900 border border-slate-700 text-white rounded-xl px-6 py-3 outline-none focus:border-brand-500 transition-all cursor-pointer font-bold">
                    <option value="Matemática">Matemática</option>
                    <option value="Física">Física</option>
                    <option value="Artes">Artes</option>
                    <option value="História">História</option>
                    <option value="Biologia">Biologia</option>
                    <option value="Português">Português</option>
                    <option value="Química">Química</option>
                    <option value="Inglês">Inglês</option>
                </select>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <div class="bg-slate-900/40 p-6 rounded-2xl border border-slate-800">
                    <p class="text-slate-500 text-xs font-bold uppercase mb-4">Incidência de Sono</p>
                    <div class="flex items-end gap-2 mb-2">
                        <span id="subject-sleep-perc" class="text-4xl font-black text-white">0%</span>
                        <span id="subject-count" class="text-slate-500 text-xs mb-1">/ 0 alunos</span>
                    </div>
                    <div class="h-2 w-full bg-slate-800 rounded-full overflow-hidden">
                        <div id="subject-progress-bar" class="h-full bg-brand-500 transition-all duration-1000" style="width: 0%"></div>
                    </div>
                </div>

                <div class="bg-slate-900/40 p-6 rounded-2xl border border-slate-800">
                    <p class="text-slate-500 text-xs font-bold uppercase mb-4">Média Acadêmica do Grupo</p>
                    <h4 id="subject-grade" class="text-4xl font-black text-white mb-1">0.0</h4>
                    <p class="text-slate-500 text-[10px]">Nota média dos alunos que dormem nesta aula</p>
                </div>

                <div class="bg-slate-900/40 p-6 rounded-2xl border border-slate-800 flex flex-col justify-center">
                    <p class="text-slate-500 text-xs font-bold uppercase mb-2">Nível de Risco</p>
                    <div id="subject-risk-badge" class="px-4 py-2 rounded-lg text-center font-black text-sm uppercase tracking-widest">
                        ANALISANDO...
                    </div>
                </div>
            </div>
        </section>

        <section class="glass rounded-3xl overflow-hidden mb-12 scroll-reveal">
            <div class="p-8 border-b border-slate-800 flex flex-col md:flex-row justify-between items-center gap-4">
                <h3 class="text-xl font-bold">Base de Dados Completa</h3>
                <input type="text" id="table-search" onkeyup="searchTable()" placeholder="Buscar por ID, motivo ou matéria..." class="bg-slate-900 border border-slate-700 rounded-xl py-2 px-4 outline-none focus:border-brand-500 text-white w-full md:w-80 transition-all">
            </div>
            <div class="overflow-x-auto">
                <table class="w-full text-left">
                    <thead class="bg-slate-900/50 text-slate-500 text-[10px] uppercase font-black tracking-widest">
                        <tr>
                            <th class="px-8 py-4">ID</th>
                            <th class="px-8 py-4">Sono</th>
                            <th class="px-8 py-4">Celular</th>
                            <th class="px-8 py-4">Sono em Aula</th>
                            <th class="px-8 py-4">Causa</th>
                            <th class="px-8 py-4">Nota</th>
                        </tr>
                    </thead>
                    <tbody id="main-table-body" class="divide-y divide-slate-800/50"></tbody>
                </table>
            </div>
            <div class="p-4 bg-slate-900/30 flex justify-center gap-2" id="pagination"></div>
        </section>

        <footer class="text-center py-10 opacity-50">
            <p class="text-xs font-bold tracking-[0.3em] uppercase">Angelo Gabriel Pereira de Souza &copy; 2026</p>
        </footer>
    </main>

    <script src="script.js"></script>
</body>
</html>


    <script>
        /* =========================================================
PROJETO: SleepInsights PRO
AUTOR: Angelo Gabriel Pereira de Souza
ANO: 2026
DESCRIÇÃO: Dashboard Analítico Científico de Dados Escolares
CODIFICAÇÃO: UTF-8
=========================================================
*/

// ==========================================
// 1. GERAÇÃO DE DADOS (100 ALUNOS - LÓGICA HUMANA E REALISTA)
// ==========================================
const generateData = () => {
    // Matérias com pesos (Artes, Matemática e Física aparecem mais vezes para aumentar a chance de sorteio)
    const subjectsPool = ["Artes", "Artes", "Artes", "Matemática", "Matemática", "Física", "Física", "História", "Biologia", "Português", "Química", "Inglês"];
    const reasons = ["Celular", "Ansiedade", "Trabalho", "Estudos", "Outros"];
    let students = [];

    for (let i = 1; i <= 100; i++) {
        // Distribuição de sono: Maioria entre 5h e 6h. Poucos com 8h+.
        let sleep = Math.floor(Math.random() * 6) + 3; // Gera entre 3 e 8 horas
        if (sleep === 8) sleep = 7; // Agrupa 7 e 8 como "7h+" para realismo escolar

        // Lógica de motivos associados ao tempo de sono
        let reason = reasons[Math.floor(Math.random() * reasons.length)];
        if (sleep <= 4 && reason === "Estudos") reason = "Ansiedade"; // Ninguém dorme 3h só estudando, geralmente envolve ansiedade ou trabalho
        if (sleep >= 7 && reason === "Trabalho") reason = "Outros"; // Quem trabalha dificilmente dorme 7h+

        let screens = (reason === "Celular" || Math.random() > 0.3) ? "Sim" : "Não";
        if (sleep >= 7 && Math.random() > 0.5) screens = "Não"; // Bons dorminhocos usam menos tela

        // LÓGICA REALISTA DE NOTAS (Máximo absoluto de ~9.1)
        let baseGrade = 4.0;
        if (sleep === 3) baseGrade = 4.0 + (Math.random() * 1.2); // 4.0 a 5.2
        if (sleep === 4) baseGrade = 4.8 + (Math.random() * 1.5); // 4.8 a 6.3
        if (sleep === 5) baseGrade = 5.8 + (Math.random() * 1.2); // 5.8 a 7.0
        if (sleep === 6) baseGrade = 6.8 + (Math.random() * 1.2); // 6.8 a 8.0
        if (sleep >= 7)  baseGrade = 7.9 + (Math.random() * 1.2); // 7.9 a 9.1

        // Penalidades e Bônus de comportamento
        if (screens === "Sim") baseGrade -= 0.4;
        if (reason === "Ansiedade" || reason === "Trabalho") baseGrade -= 0.7; // Forte impacto na nota
        if (reason === "Estudos") baseGrade += 0.4;

        // Limita a nota entre 3.5 e 9.1 para ser realista (nada de 10 perfeito ou 0)
        let grade = Math.max(3.5, Math.min(9.1, baseGrade));

        // Lógica de dormir na aula (Menos de 6h de sono = alta chance)
        let classSleep = "Não";
        if (sleep <= 5 || (sleep === 6 && Math.random() > 0.6)) {
            let sub = subjectsPool[Math.floor(Math.random() * subjectsPool.length)];
            classSleep = `Sim (${sub})`;
        }

        students.push({
            id: i,
            sleep: sleep,
            screens: screens,
            classSleep: classSleep,
            reason: reason,
            grade: parseFloat(grade.toFixed(1))
        });
    }
    return students;
};

// ==========================================
// 2. VARIÁVEIS GLOBAIS E INICIALIZAÇÃO
// ==========================================
const allStudents = generateData();
let filteredData = [...allStudents];
let currentPage = 1;
const rowsPerPage = 10;
let charts = {};

document.addEventListener('DOMContentLoaded', () => {
    lucide.createIcons();
    initParticles();
    updateDashboard();
    setupScrollReveal();
    updateSubjectAnalysis(); // Inicia a seção de matérias com o valor padrão
});

const updateDashboard = () => {
    renderStats();
    renderBarChart();
    renderPieChart();
    renderTable();
    renderPagination();
};

// ==========================================
// 3. ESTATÍSTICAS E ANIMAÇÕES DE NÚMEROS
// ==========================================
const renderStats = () => {
    if (filteredData.length === 0) return;

    const avgSleep = (filteredData.reduce((a, b) => a + b.sleep, 0) / filteredData.length).toFixed(1);
    const avgGrade = (filteredData.reduce((a, b) => a + b.grade, 0) / filteredData.length).toFixed(1);
    const screenPerc = Math.round((filteredData.filter(s => s.screens === 'Sim').length / filteredData.length) * 100);
    const classSleepPerc = Math.round((filteredData.filter(s => s.classSleep !== 'Não').length / filteredData.length) * 100);

    animateValue("stat-sleep-val", 0, parseFloat(avgSleep), 1000, 'h');
    animateValue("stat-grade-val", 0, parseFloat(avgGrade), 1000, '');
    animateValue("stat-screens-val", 0, screenPerc, 1000, '%');
    animateValue("stat-class-val", 0, classSleepPerc, 1000, '%');
};

const animateValue = (id, start, end, duration, suffix) => {
    const obj = document.getElementById(id);
    let startTimestamp = null;
    const step = (timestamp) => {
        if (!startTimestamp) startTimestamp = timestamp;
        const progress = Math.min((timestamp - startTimestamp) / duration, 1);
        let currentVal = (progress * (end - start) + start);
        obj.innerHTML = (suffix === '%' ? Math.floor(currentVal) : currentVal.toFixed(1)) + suffix;
        if (progress < 1) window.requestAnimationFrame(step);
    };
    window.requestAnimationFrame(step);
};

// ==========================================
// 4. GRÁFICOS INTERATIVOS PREMIUM
// ==========================================

const getChartColor = () => document.documentElement.classList.contains('light') ? '#475569' : '#94a3b8';

// Gráfico 1: Rendimento Escolar por Faixa de Sono (Bar Chart)
const renderBarChart = () => {
    const ctx = document.getElementById('chartSleepGrades').getContext('2d');
    Chart.defaults.color = getChartColor();
    Chart.defaults.font.family = 'Plus Jakarta Sans';

    if (charts.bar) charts.bar.destroy();

    const groups = { "3h": [], "4h": [], "5h": [], "6h": [], "7h+": [] };
    
    filteredData.forEach(s => {
        if (s.sleep <= 3) groups["3h"].push(s.grade);
        else if (s.sleep === 4) groups["4h"].push(s.grade);
        else if (s.sleep === 5) groups["5h"].push(s.grade);
        else if (s.sleep === 6) groups["6h"].push(s.grade);
        else groups["7h+"].push(s.grade);
    });

    const labels = Object.keys(groups);
    const dataAverages = labels.map(label => {
        const arr = groups[label];
        return arr.length > 0 ? (arr.reduce((a,b)=>a+b,0) / arr.length).toFixed(1) : 0;
    });

    const barColors = ['#ef4444', '#f97316', '#eab308', '#8b5cf6', '#10b981'];

    charts.bar = new Chart(ctx, {
        type: 'bar',
        data: {
            labels: labels,
            datasets: [{
                label: 'Média de Nota',
                data: dataAverages,
                backgroundColor: barColors,
                borderRadius: 8,
                borderWidth: 0,
                barThickness: 45
            }]
        },
        options: {
            responsive: true,
            maintainAspectRatio: false,
            plugins: {
                legend: { display: false },
                tooltip: {
                    backgroundColor: 'rgba(15, 23, 42, 0.9)',
                    titleFont: { size: 14 },
                    padding: 12,
                    callbacks: { label: (ctx) => ` Média Escolar: ${ctx.raw}` }
                }
            },
            scales: {
                y: { beginAtZero: true, max: 10, title: { display: true, text: 'Nota' } },
                x: { title: { display: true, text: 'Horas Dormidas' } }
            }
        }
    });
};

// Gráfico 2: Distribuição de Motivos (Pie/Doughnut Chart)
const renderPieChart = () => {
    const ctx = document.getElementById('chartReasons').getContext('2d');
    if (charts.pie) charts.pie.destroy();

    const counts = { "Celular": 0, "Ansiedade": 0, "Trabalho": 0, "Estudos": 0, "Outros": 0 };
    filteredData.forEach(s => {
        if (counts[s.reason] !== undefined) counts[s.reason]++;
    });

    charts.pie = new Chart(ctx, {
        type: 'doughnut',
        data: {
            labels: Object.keys(counts),
            datasets: [{
                data: Object.values(counts),
                backgroundColor: ['#3b82f6', '#ec4899', '#f59e0b', '#10b981', '#64748b'],
                borderWidth: 2,
                borderColor: document.documentElement.classList.contains('light') ? '#ffffff' : '#050811',
                hoverOffset: 10
            }]
        },
        options: {
            responsive: true,
            maintainAspectRatio: false,
            cutout: '65%',
            plugins: {
                legend: { position: 'right', labels: { padding: 20 } }
            }
        }
    });
};

// ==========================================
// 5. ANÁLISE INTERATIVA POR MATÉRIA
// ==========================================
window.updateSubjectAnalysis = () => {
    const subject = document.getElementById('subject-selector').value;
    
    const sleepersInSubject = allStudents.filter(s => s.classSleep.includes(subject));
    
    const totalStudents = allStudents.length;
    const affectedCount = sleepersInSubject.length;
    const percentage = Math.round((affectedCount / totalStudents) * 100);
    
    const avgGrade = affectedCount > 0 
        ? (sleepersInSubject.reduce((a, b) => a + b.grade, 0) / affectedCount).toFixed(1) 
        : 0;

    document.getElementById('subject-count').innerText = `/ ${affectedCount} alunos afetados`;
    animateValue('subject-sleep-perc', 0, percentage, 800, '%');
    
    const gradeEl = document.getElementById('subject-grade');
    gradeEl.innerText = avgGrade > 0 ? avgGrade : '-.-';
    
    const progressBar = document.getElementById('subject-progress-bar');
    progressBar.style.width = `${percentage}%`;

    const riskBadge = document.getElementById('subject-risk-badge');
    if (affectedCount === 0) {
        riskBadge.className = "px-4 py-2 rounded-lg text-center font-black text-sm uppercase tracking-widest bg-slate-800 text-slate-400";
        riskBadge.innerText = "SEM DADOS";
        progressBar.style.backgroundColor = "#64748b";
    } else if (percentage >= 15) {
        riskBadge.className = "px-4 py-2 rounded-lg text-center font-black text-sm uppercase tracking-widest bg-red-500/20 text-red-500 border border-red-500/30";
        riskBadge.innerText = "RISCO ALTO";
        progressBar.style.backgroundColor = "#ef4444";
        gradeEl.className = "text-4xl font-black mb-1 text-red-500";
    } else if (percentage >= 8) {
        riskBadge.className = "px-4 py-2 rounded-lg text-center font-black text-sm uppercase tracking-widest bg-yellow-500/20 text-yellow-500 border border-yellow-500/30";
        riskBadge.innerText = "RISCO MÉDIO";
        progressBar.style.backgroundColor = "#eab308";
        gradeEl.className = "text-4xl font-black mb-1 text-yellow-500";
    } else {
        riskBadge.className = "px-4 py-2 rounded-lg text-center font-black text-sm uppercase tracking-widest bg-green-500/20 text-green-500 border border-green-500/30";
        riskBadge.innerText = "RISCO BAIXO";
        progressBar.style.backgroundColor = "#10b981";
        gradeEl.className = "text-4xl font-black mb-1 text-green-500";
    }
};

// ==========================================
// 6. TABELA, BUSCA E PAGINAÇÃO
// ==========================================
const renderTable = () => {
    const tbody = document.getElementById('main-table-body');
    tbody.innerHTML = '';
    
    const start = (currentPage - 1) * rowsPerPage;
    const paginatedItems = filteredData.slice(start, start + rowsPerPage);

    if (paginatedItems.length === 0) {
        tbody.innerHTML = '<tr><td colspan="6" class="px-8 py-5 text-center text-slate-500 font-bold">Nenhum registro encontrado.</td></tr>';
        return;
    }

    paginatedItems.forEach(s => {
        const gradeColor = s.grade >= 7.5 ? 'text-green-500' : (s.grade >= 6.0 ? 'text-yellow-500' : 'text-red-500');
        
        const row = `
            <tr class="hover:bg-slate-800/20 transition-colors group">
                <td class="px-8 py-5 font-black text-slate-500 group-hover:text-brand-400 text-sm transition-colors">#${String(s.id).padStart(3, '0')}</td>
                <td class="px-8 py-5 text-slate-300">
                    <div class="flex items-center gap-2">
                        <span class="w-2 h-2 rounded-full ${s.sleep <= 4 ? 'bg-red-500 shadow-[0_0_8px_#ef4444]' : 'bg-brand-500'}"></span>
                        <span class="font-bold">${s.sleep}h</span>
                    </div>
                </td>
                <td class="px-8 py-5 text-sm text-slate-400 font-medium">${s.screens}</td>
                <td class="px-8 py-5 text-xs text-slate-400 italic">${s.classSleep}</td>
                <td class="px-8 py-5"><span class="bg-slate-800/50 text-slate-300 px-3 py-1.5 rounded-full text-[10px] font-bold uppercase border border-slate-700/50">${s.reason}</span></td>
                <td class="px-8 py-5 font-black ${gradeColor} text-base">${s.grade.toFixed(1)}</td>
            </tr>
        `;
        tbody.innerHTML += row;
    });
};

const renderPagination = () => {
    const container = document.getElementById('pagination');
    container.innerHTML = '';
    const pageCount = Math.ceil(filteredData.length / rowsPerPage);

    if (pageCount <= 1) return;

    for(let i = 1; i <= pageCount; i++) {
        container.innerHTML += `<button onclick="goToPage(${i})" class="page-link ${i === currentPage ? 'active' : 'bg-slate-800 text-slate-400'}">${i}</button>`;
    }
};

window.goToPage = (page) => {
    currentPage = page;
    renderTable();
    renderPagination();
};

window.searchTable = () => {
    const term = document.getElementById('table-search').value.toLowerCase();
    
    filteredData = allStudents.filter(s => 
        s.reason.toLowerCase().includes(term) || 
        s.classSleep.toLowerCase().includes(term) ||
        String(s.id).includes(term)
    );
    
    currentPage = 1;
    updateDashboard(); 
};

// ==========================================
// 7. UTILIDADES (TEMA, EXPORTAR, EFEITOS)
// ==========================================

window.toggleTheme = () => {
    document.documentElement.classList.toggle('light');
    const isLight = document.documentElement.classList.contains('light');
    document.getElementById('theme-icon').setAttribute('data-lucide', isLight ? 'moon' : 'sun');
    lucide.createIcons();
    updateDashboard(); 
};

window.exportCSV = () => {
    let csv = "ID,Horas_Dormidas,Usou_Celular,Dormiu_na_Aula,Causa_Principal,Media_Escolar\n";
    allStudents.forEach(s => {
        csv += `${s.id},${s.sleep},${s.screens},"${s.classSleep}","${s.reason}",${s.grade}\n`;
    });
    // O prefixo UTF-8 BOM ajuda o Excel a ler acentos no CSV
    const blob = new Blob(["\uFEFF"+csv], { type: 'text/csv;charset=utf-8;' });
    const url = window.URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.setAttribute('href', url);
    a.setAttribute('download', 'Pesquisa_Sono_2026_AngeloGabriel.csv');
    document.body.appendChild(a);
    a.click();
    document.body.removeChild(a);
};

const setupScrollReveal = () => {
    const observer = new IntersectionObserver((entries) => {
        entries.forEach(entry => {
            if(entry.isIntersecting) {
                entry.target.classList.add('active');
            }
        });
    }, { threshold: 0.1 });

    document.querySelectorAll('.scroll-reveal').forEach(el => observer.observe(el));
};

const initParticles = () => {
    const canvas = document.getElementById('particles-js');
    const ctx = canvas.getContext('2d');
    
    const resizeCanvas = () => {
        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;
    };
    window.addEventListener('resize', resizeCanvas);
    resizeCanvas();

    let pArray = [];

    class Particle {
        constructor() {
            this.x = Math.random() * canvas.width;
            this.y = Math.random() * canvas.height;
            this.size = Math.random() * 2;
            this.speedY = Math.random() * -0.5 - 0.2; 
            this.opacity = Math.random() * 0.5 + 0.1;
        }
        update() {
            this.y += this.speedY;
            if(this.y < 0) {
                this.y = canvas.height;
                this.x = Math.random() * canvas.width;
            }
        }
        draw() {
            ctx.fillStyle = `rgba(139, 92, 246, ${this.opacity})`;
            ctx.beginPath();
            ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2);
            ctx.fill();
        }
    }

    for(let i = 0; i < 60; i++) pArray.push(new Particle());

    function animate() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);
        pArray.forEach(p => { p.update(); p.draw(); });
        requestAnimationFrame(animate);
    }
    animate();
};

    </script>

</body>
</html>