<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dashboard Interactivo: Fundamentos de Programación</title>
    <style>
        :root {
            --bg-primary: #0f172a;
            --bg-secondary: #1e293b;
            --accent-teal: #14b8a6;
            --accent-blue: #3b82f6;
            --text-main: #f8fafc;
            --text-muted: #94a3b8;
            --card-border: #334155;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: var(--bg-primary);
            color: var(--text-main);
            display: flex;
            min-height: 100vh;
            overflow-x: hidden;
        }

        /* Lateral Menu / Navigation Sidebar */
        .sidebar {
            width: 280px;
            background-color: var(--bg-secondary);
            border-right: 1px solid var(--card-border);
            padding: 20px;
            display: flex;
            flex-direction: column;
            position: fixed;
            height: 100vh;
            z-index: 10;
        }

        .sidebar-header {
            padding-bottom: 20px;
            border-bottom: 1px solid var(--card-border);
            margin-bottom: 20px;
            text-align: center;
        }

        .sidebar-header h2 {
            font-size: 1.2rem;
            color: var(--accent-teal);
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .sidebar-header p {
            font-size: 0.8rem;
            color: var(--text-muted);
        }

        .nav-btn {
            background: none;
            border: none;
            color: var(--text-muted);
            padding: 12px 15px;
            text-align: left;
            font-size: 1rem;
            cursor: pointer;
            border-radius: 8px;
            margin-bottom: 8px;
            transition: all 0.3s ease;
            width: 100%;
        }

        .nav-btn:hover, .nav-btn.active {
            background-color: rgba(20, 184, 166, 0.1);
            color: var(--accent-teal);
            padding-left: 20px;
            box-shadow: inset 4px 0 0 var(--accent-teal);
        }

        /* Main Content Container */
        .main-content {
            margin-left: 280px;
            padding: 40px;
            width: calc(100% - 280px);
            transition: all 0.3s ease;
        }

        .tab-content {
            display: none;
            animation: fadeIn 0.5s ease forwards;
        }

        .tab-content.active {
            display: block;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(15px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* Typography & Custom Layouts */
        h1 {
            font-size: 2.5rem;
            color: var(--text-main);
            margin-bottom: 10px;
            background: linear-gradient(to right, var(--accent-teal), var(--accent-blue));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .subtitle {
            color: var(--text-muted);
            margin-bottom: 30px;
            font-size: 1.1rem;
        }

        .glass-card {
            background: rgba(30, 41, 59, 0.7);
            border: 1px solid var(--card-border);
            border-radius: 12px;
            padding: 25px;
            margin-bottom: 25px;
            backdrop-filter: blur(8px);
            line-height: 1.7;
            text-align: justify;
        }

        .glass-card h2 {
            color: var(--accent-teal);
            margin-bottom: 15px;
            font-size: 1.4rem;
        }

        /* Tech Grid for Features */
        .tech-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 20px;
            margin-top: 20px;
        }

        .tech-item {
            background: var(--bg-secondary);
            border: 1px solid var(--card-border);
            border-radius: 8px;
            padding: 20px;
            transition: transform 0.3s ease, border-color 0.3s ease;
        }

        .tech-item:hover {
            transform: translateY(-5px);
            border-color: var(--accent-teal);
        }

        .tech-item strong {
            color: var(--accent-blue);
            display: block;
            margin-bottom: 8px;
            font-size: 1.1rem;
        }

        /* Timeline History Design */
        .timeline {
            position: relative;
            max-width: 800px;
            margin: 0 auto;
            padding: 20px 0;
        }

        .timeline::after {
            content: '';
            position: absolute;
            width: 2px;
            background: var(--card-border);
            top: 0;
            bottom: 0;
            left: 50%;
            margin-left: -1px;
        }

        .timeline-container {
            padding: 10px 40px;
            position: relative;
            background-color: inherit;
            width: 50%;
        }

        .timeline-container::after {
            content: '';
            position: absolute;
            width: 16px;
            height: 16px;
            right: -8px;
            background-color: var(--bg-primary);
            border: 4px solid var(--accent-teal);
            top: 15px;
            border-radius: 50%;
            z-index: 1;
        }

        .left { left: 0; }
        .right { left: 50%; }

        .right::after { left: -8px; }

        .timeline-content {
            padding: 20px;
            background: var(--bg-secondary);
            position: relative;
            border-radius: 8px;
            border: 1px solid var(--card-border);
        }

        .timeline-content h3 {
            color: var(--accent-teal);
            margin-bottom: 5px;
        }

        /* Accordion style Q&As */
        .accordion-item {
            background-color: var(--bg-secondary);
            border: 1px solid var(--card-border);
            border-radius: 8px;
            margin-bottom: 12px;
            overflow: hidden;
        }

        .accordion-header {
            width: 100%;
            background: none;
            border: none;
            color: var(--text-main);
            text-align: left;
            padding: 18px 20px;
            font-size: 1.1rem;
            font-weight: 600;
            cursor: pointer;
            display: flex;
            justify-content: space-between;
            align-items: center;
            transition: background-color 0.3s ease;
        }

        .accordion-header:hover {
            background-color: rgba(255, 255, 255, 0.03);
        }

        .accordion-content {
            max-height: 0;
            overflow: hidden;
            transition: max-height 0.3s ease-out;
            background-color: rgba(15, 23, 42, 0.4);
            color: var(--text-muted);
            padding: 0 20px;
        }

        .accordion-content p {
            padding: 15px 0;
            line-height: 1.6;
        }

        /* Software Grid Layout */
        .software-grid {
            display: flex;
            flex-direction: column;
            gap: 20px;
        }

        .software-card {
            display: flex;
            background: var(--bg-secondary);
            border: 1px solid var(--card-border);
            border-radius: 12px;
            padding: 20px;
            align-items: center;
            gap: 25px;
            transition: all 0.3s ease;
        }

        .software-card:hover {
            border-color: var(--accent-blue);
            box-shadow: 0 0 15px rgba(59, 130, 246, 0.2);
        }

        .software-icon-wrapper {
            background: rgba(59, 130, 246, 0.1);
            border-radius: 50%;
            padding: 15px;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .software-icon-wrapper svg {
            width: 45px;
            height: 45px;
            fill: var(--accent-blue);
        }

        .software-info h3 {
            color: var(--text-main);
            margin-bottom: 8px;
        }

        .software-info p {
            color: var(--text-muted);
            font-size: 0.95rem;
            line-height: 1.5;
        }

        /* Cover Tab Styling */
        .cover-container {
            text-align: center;
            padding: 40px 0;
        }

        .badge {
            background: rgba(20, 184, 166, 0.1);
            color: var(--accent-teal);
            padding: 6px 12px;
            border-radius: 20px;
            font-size: 0.85rem;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 1px;
            display: inline-block;
            margin-bottom: 15px;
        }

        .student-details {
            margin-top: 50px;
            display: inline-block;
            text-align: left;
            background: var(--bg-secondary);
            border: 1px solid var(--card-border);
            padding: 30px;
            border-radius: 12px;
            width: 100%;
            max-width: 500px;
        }

        .detail-row {
            margin-bottom: 12px;
            display: flex;
            justify-content: space-between;
            border-bottom: 1px solid rgba(255, 255, 255, 0.05);
            padding-bottom: 8px;
        }

        .detail-row span:first-child {
            color: var(--text-muted);
            font-weight: bold;
        }

        /* Responsive */
        @media (max-width: 768px) {
            body { flex-direction: column; }
            .sidebar { width: 100%; height: auto; position: relative; }
            .main-content { margin-left: 0; width: 100%; padding: 20px; }
            .timeline::after { left: 31px; }
            .timeline-container { width: 100%; padding-left: 70px; padding-right: 25px; }
            .timeline-container::after { left: 23px; }
            .right { left: 0; }
            .software-card { flex-direction: column; text-align: center; }
        }
    </style>
</head>
<body>

    <!-- SIDEBAR NAVIGATION -->
    <div class="sidebar">
        <div class="sidebar-header">
            <h2>I.N.J.I</h2>
            <p>CIENCIAS DE LA COMPUTACIÓN</p>
        </div>
        <button class="nav-btn active" onclick="openTab(event, 'portada')">📁 Portada Principal</button>
        <button class="nav-btn" onclick="openTab(event, 'introduccion')">📖 Introducción</button>
        <button class="nav-btn" onclick="openTab(event, 'objetivos')">🎯 Objetivos</button>
        <button class="nav-btn" onclick="openTab(event, 'definicion')">💻 ¿Qué es Programación?</button>
        <button class="nav-btn" onclick="openTab(event, 'historia')">⏳ Cronología Histórica</button>
        <button class="nav-btn" onclick="openTab(event, 'software')">🛠️ Software & IDEs</button>
        <button class="nav-btn" onclick="openTab(event, 'cuestionario')">❓ Cuestionario Interact.</button>
        <button class="nav-btn" onclick="openTab(event, 'conclusion')">🏁 Conclusión</button>
    </div>

    <!-- MAIN CONTENT -->
    <div class="main-content">

        <!-- TAB: PORTADA -->
        <div id="portada" class="tab-content active">
            <div class="cover-container">
                <span class="badge">INSTITUTO NACIONAL JOSE INGENIEROS</span>
                <h1>Fundamentos e Historia de la Programación</h1>
                <p class="subtitle">Investigación Completa de Fundamentos Informáticos y Herramientas Modernas</p>
                
                <div class="student-details">
                    <div class="detail-row"><span>Estudiante:</span> <span>Wendy Carolina Rogel Mejia</span></div>
                    <div class="detail-row"><span>Docente:</span> <span>Yessenia Evelyn Rodrigues Gonzales</span></div>
                    <div class="detail-row"><span>Materia:</span> <span>Ciencias de la Computación</span></div>
                    <div class="detail-row"><span>Fecha:</span> <span>11 de junio de 2026</span></div>
                    <div class="detail-row"><span>Grado:</span> <span>Primer año de Bachillerato</span></div>
                    <div class="detail-row"><span>Seccion:</span> <span>"B"</span></div>
                </div>
            </div>
        </div>

        <!-- TAB: INTRODUCCION -->
        <div id="introduccion" class="tab-content">
            <h1>Introducción</h1>
            <p class="subtitle">Marco de referencia inicial del proyecto</p>
            <div class="glass-card">
                <p>En el mundo contemporáneo, la tecnología se ha convertido en el motor principal del desarrollo humano, económico y científico. En el núcleo de esta transformación digital se encuentra la programación, una disciplina que va más allá de la simple escritura de líneas de código. Programar representa el arte y la ciencia de estructurar el pensamiento lógico para solucionar problemas complejos por medio de sistemas automatizados.</p>
                <br>
                <p>El presente trabajo ha sido elaborado con el propósito de ofrecer una visión integral y estructurada de los fundamentos de la informática. A través de este documento, se desglosan de forma sistemática los conceptos esenciales que definen la programación, se realiza un recorrido cronológico detallado por su evolución histórica, y se analizan las principales herramientas de software utilizadas en el ecosistema de desarrollo moderno.</p>
                <br>
                <p>A lo largo de las siguientes secciones, el lector encontrará un análisis que abarca desde los primeros hitos mecánicos y lógicos del siglo XIX hasta las sofisticadas plataformas de desarrollo integrado de la actualidad. Asimismo, se incluye un cuestionario de evaluación diseñado para consolidar los conocimientos adquiridos, ofreciendo una base sólida para cualquier estudiante de la ingeniería en desarrollo de software.</p>
            </div>
        </div>

        <!-- TAB: OBJETIVOS -->
        <div id="objetivos" class="tab-content">
            <h1>Objetivos del Proyecto</h1>
            <p class="subtitle">Metas científicas y metodológicas de la investigación</p>
            <div class="glass-card">
                <h2>Objetivo General</h2>
                <p>Investigar y consolidar los conceptos fundamentales, la evolución histórica y las herramientas esenciales de la programación para fundamentar teóricamente el estudio y la práctica del desarrollo de software profesional.</p>
            </div>
            
            <div class="tech-grid">
                <div class="tech-item">
                    <strong>01. Conceptualización</strong>
                    Definir de manera técnica el concepto de programación, comprendiendo la importancia del diseño algorítmico y los lenguajes de programación.
                </div>
                <div class="tech-item">
                    <strong>02. Análisis Histórico</strong>
                    Cronologar la historia de la programación identificando las cinco generaciones de lenguajes y sus aportes científicos esenciales.
                </div>
                <div class="tech-item">
                    <strong>03. Clasificación</strong>
                    Identificar y clasificar cinco de las herramientas de software más utilizadas en la actualidad para la escritura y depuración de código.
                </div>
                <div class="tech-item">
                    <strong>04. Evaluación</strong>
                    Evaluar la comprensión global del tema mediante la redacción de un cuestionario crítico de diez preguntas con sus respectivas respuestas técnicas.
                </div>
            </div>
        </div>

        <!-- TAB: DEFINICION -->
        <div id="definicion" class="tab-content">
            <h1>¿Qué es la Programación?</h1>
            <p class="subtitle">El pilar del software moderno</p>
            <div class="glass-card">
                <p>La programación es el proceso técnico y creativo de diseñar, codificar, depurar y mantener el código fuente de programas computacionales. Este código fuente está escrito en un lenguaje de programación específico, el cual actúa como un puente de comunicación entre la mente humana y la capacidad de procesamiento de una computadora. En su esencia más pura, programar consiste en transformar problemas de la vida real en un conjunto de instrucciones lógicas, secuenciales, finitas y ordenadas (denominadas algoritmos) que una máquina puede entender, procesar y ejecutar de manera exacta.</p>
            </div>
            
            <h2>Componentes Esenciales</h2>
            <div class="tech-grid">
                <div class="tech-item">
                    <strong>El Algoritmo</strong>
                    Es la secuencia lógica y matemática de pasos necesarios para resolver un problema. Todo programa exitoso nace de un algoritmo bien estructurado.
                </div>
                <div class="tech-item">
                    <strong>El Lenguaje</strong>
                    Es el sistema de signos, sintaxis y reglas semánticas que permite al desarrollador escribir las instrucciones de bajo y alto nivel (como Kotlin o Python).
                </div>
                <div class="tech-item">
                    <strong>Compilación</strong>
                    Proceso mediante el cual los compiladores e intérpretes convierten el código estructurado en lenguaje binario directo para el procesador.
                </div>
            </div>
        </div>

        <!-- TAB: HISTORIA -->
        <div id="historia" class="tab-content">
            <h1>Cronología e Historia</h1>
            <p class="subtitle">Evolución del código y la abstracción</p>
            
            <div class="timeline">
                <div class="timeline-container left">
                    <div class="timeline-content">
                        <h3>1801 — Telar de Jacquard</h3>
                        <p>Uso pionero de tarjetas perforadas para automatizar patrones textiles complejos mecánicamente.</p>
                    </div>
                </div>
                <div class="timeline-container right">
                    <div class="timeline-content">
                        <h3>1830s — Ada Lovelace</h3>
                        <p>Escribe el primer algoritmo estructurado para la Máquina Analítica de Babbage. Es considerada la primera programadora del mundo.</p>
                    </div>
                </div>
                <div class="timeline-container left">
                    <div class="timeline-content">
                        <h3>1952 — El Primer Compilador</h3>
                        <p>Grace Hopper diseña el primer compilador, abriendo el camino a lenguajes legibles como COBOL y FORTRAN.</p>
                    </div>
                </div>
                <div class="timeline-container right">
                    <div class="timeline-content">
                        <h3>1972 — Lenguaje C</h3>
                        <p>Dennis Ritchie crea C, marcando la sintaxis moderna que heredaría la mayoría de tecnologías actuales de desarrollo.</p>
                    </div>
                </div>
                <div class="timeline-container left">
                    <div class="timeline-content">
                        <h3>1995 — Java y JavaScript</h3>
                        <p>Lanzamiento de Java orientado a la portabilidad absoluta y JavaScript como el motor de la interactividad web dinámica.</p>
                    </div>
                </div>
                <div class="timeline-container right">
                    <div class="timeline-content">
                        <h3>2017+ — Kotlin & Ecosistema Móvil</h3>
                        <p>Google impulsa Kotlin como el lenguaje de vanguardia para Android, priorizando la concurrencia, seguridad e interoperabilidad completa.</p>
                    </div>
                </div>
            </div>
        </div>

        <!-- TAB: SOFTWARE -->
        <div id="software" class="tab-content">
            <h1>Herramientas de Software e IDEs</h1>
            <p class="subtitle">Entornos para el desarrollo profesional de código fuente</p>
            
            <div class="software-grid">
                <div class="software-card">
                    <div class="software-icon-wrapper">
                        <svg viewBox="0 0 24 24"><path d="M23.922 17.14a.694.694 0 0 0 .195-.494V7.354a.694.694 0 0 0-.195-.494l-3.666-3.666a.7.7 0 0 0-.99 0L12 10.536l-7.266-7.342a.7.7 0 0 0-.99 0L.078 6.86a.694.694 0 0 0-.195.494v9.292c0 .185.074.362.195.494l3.666 3.666a.7.7 0 0 0 .99 0L12 13.464l7.266 7.342a.7.7 0 0 0 .99 0l3.666-3.666zM12 11.944l6.236-6.302 2.676 2.676-8.912 9.004L12 11.944z"/></svg>
                    </div>
                    <div class="software-info">
                        <h3>1. Visual Studio Code</h3>
                        <p>Editor de código fuente ligero de Microsoft. Altamente flexible mediante su repositorio de extensiones, con soporte avanzado integrado para Git, IntelliSense, refactorización y depuración multipropósito.</p>
                    </div>
                </div>

                <div class="software-card">
                    <div class="software-icon-wrapper">
                        <svg viewBox="0 0 24 24"><path d="M17.5 10c-.83 0-1.5-.67-1.5-1.5S16.67 7 17.5 7s1.5.67 1.5 1.5-.67 1.5-1.5 1.5m-11 0c-.83 0-1.5-.67-1.5-1.5S5.67 7 6.5 7 8 7.67 8 8.5 7.33 10 6.5 10m11.92-3.11l1.7-2.95a.496.496 0 0 0-.18-.68c-.25-.15-.57-.06-.71.19l-1.73 3a11.51 11.51 0 0 0-8.6 0l-1.73-3c-.14-.25-.46-.34-.71-.19a.496.496 0 0 0-.18.68l1.7 2.95C3.18 8.55 1 11.52 1 15h22c0-3.48-2.18-6.45-5.08-8.11z"/></svg>
                    </div>
                    <div class="software-info">
                        <h3>2. Android Studio</h3>
                        <p>El IDE oficial para el ecosistema Android basado en la plataforma IntelliJ IDEA. Integra herramientas dedicadas a la maquetación visual interactiva, compilación nativa rápida mediante Gradle y optimización exhaustiva para Kotlin.</p>
                    </div>
                </div>

                <div class="software-card">
                    <div class="software-icon-wrapper">
                        <svg viewBox="0 0 24 24"><path d="M0 0v24h24V0H0zm7.12 18.25H5.06v-7.8h2.06v7.8zm.22-9.44c-.66 0-1.12-.47-1.12-1.12 0-.69.47-1.12 1.12-1.12.69 0 1.13.44 1.13 1.12 0 .66-.44 1.12-1.13 1.12zm9.19 9.44H14.4c0-1.88-.97-2.66-2.28-2.66h-1.47v2.66H8.59V6.2h3.56c2.47 0 3.97 1.34 3.97 3.47 0 1.75-1.03 2.75-2.47 3.12 1.56.32 2.88 1.47 2.88 3.47z"/></svg>
                    </div>
                    <div class="software-info">
                        <h3>3. IntelliJ IDEA</h3>
                        <p>Entorno empresarial premium desarrollado por JetBrains. Altamente reconocido por sus capacidades inteligentes de análisis estático del código, completado automático profundo y refactorización robusta en la JVM.</p>
                    </div>
                </div>

                <div class="software-card">
                    <div class="software-icon-wrapper">
                        <svg viewBox="0 0 24 24"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.5 2 12 2zm1 15.5h-2v-2h2v2zm0-4.5h-2V7h2v6z"/></svg>
                    </div>
                    <div class="software-info">
                        <h3>4. Eclipse</h3>
                        <p>Un clásico de código abierto para proyectos a gran escala. Su potente arquitectura extensible modular mediante plugins permite configurarlo para desarrollo masivo en Java, C++, PHP y entornos corporativos.</p>
                    </div>
                </div>

                <div class="software-card">
                    <div class="software-icon-wrapper">
                        <svg viewBox="0 0 24 24"><path d="M12 22C6.477 22 2 17.523 2 12S6.477 2 12 2s10 4.477 10 10-4.477 10-10 10zm-1-11v6h2v-6h-2zm0-4v2h2V7h-2z"/></svg>
                    </div>
                    <div class="software-info">
                        <h3>5. Xcode</h3>
                        <p>Entorno de desarrollo nativo exclusivo de Apple para macOS. Fundamental para la ingeniería y distribución de aplicaciones móviles y de escritorio que corren bajo Swift en iOS, iPadOS y macOS.</p>
                    </div>
                </div>
            </div>
        </div>

        <!-- TAB: CUESTIONARIO INTERACTIVO -->
        <div id="cuestionario" class="tab-content">
            <h1>Cuestionario de Evaluación</h1>
            <p class="subtitle">Haz clic en cada pregunta para desplegar la respuesta técnica interactiva</p>
            
            <div class="accordion-item">
                <button class="accordion-header" onclick="toggleAccordion(this)">1. ¿Cuál es la diferencia fundamental entre un lenguaje compilado y uno interpretado? <span>+</span></button>
                <div class="accordion-content"><p>Un lenguaje compilado (como C++ o Rust) se traduce por completo a código máquina antes de su ejecución, generando un archivo ejecutable independiente. En cambio, un lenguaje interpretado (como Python o JavaScript) es traducido línea por línea en tiempo real por un programa llamado intérprete mientras la aplicación se está ejecutando.</p></div>
            </div>

            <div class="accordion-item">
                <button class="accordion-header" onclick="toggleAccordion(this)">2. ¿Quién es considerada la primera persona programadora de la historia y por qué? <span>+</span></button>
                <div class="accordion-content"><p>Ada Lovelace. En el siglo XIX, escribió notas detalladas sobre la Máquina Analítica de Charles Babbage e incluyó un algoritmo estructurado para calcular los números de Bernoulli, convirtiéndose en el primer programa de computadora de la historia.</p></div>
            </div>

            <div class="accordion-item">
                <button class="accordion-header" onclick="toggleAccordion(this)">3. ¿Qué es un algoritmo en el contexto informático? <span>+</span></button>
                <div class="accordion-content"><p>Es una secuencia de instrucciones ordenadas, lógicas, finitas y libres de ambigüedad que se diseñan detalladamente para resolver un problema específico o realizar una tarea determinada.</p></div>
            </div>

            <div class="accordion-item">
                <button class="accordion-header" onclick="toggleAccordion(this)">4. ¿Qué es un IDE y en qué se diferencia de un editor de texto plano? <span>+</span></button>
                <div class="accordion-content"><p>Un IDE (Entorno de Desarrollo Integrado) es una suite de software completa que combina un editor de código, un compilador/intérprete, herramientas de depuración automatizadas y sistemas de gestión en una sola interfaz. Un editor de texto plano solo permite modificar texto sin herramientas avanzadas nativas de compilación ni depuración.</p></div>
            </div>

            <div class="accordion-item">
                <button class="accordion-header" onclick="toggleAccordion(this)">5. ¿Qué significa el término "sintaxis" en programación? <span>+</span></button>
                <div class="accordion-content"><p>Se refiere al conjunto estricto de reglas que gobiernan la estructura, combinación y escritura de las palabras clave y símbolos de un lenguaje de programación para que se consideren correctos y puedan ser procesados por el compilador o intérprete.</p></div>
            </div>

            <div class="accordion-item">
                <button class="accordion-header" onclick="toggleAccordion(this)">6. ¿Qué es la Programación Orientada a Objetos (POO)? <span>+</span></button>
                <div class="accordion-content"><p>Es un paradigma de programación que organiza el diseño de software alrededor de "datos" u "objetos" en lugar de funciones o lógica pura. Permite estructurar el código mediante clases, herencia, polimorfismo y encapsulamiento.</p></div>
            </div>

            <div class="accordion-item">
                <button class="accordion-header" onclick="toggleAccordion(this)">7. ¿Cuál es la función del lenguaje Kotlin en el desarrollo moderno? <span>+</span></button>
                <div class="accordion-content"><p>Kotlin es un lenguaje moderno de alto nivel, con tipado estático, ampliamente utilizado para el desarrollo backend y seleccionado por Google como el lenguaje oficial y preferido para crear aplicaciones móviles en el sistema operativo Android, integrando características avanzadas de seguridad y concisión de código.</p></div>
            </div>

            <div class="accordion-item">
                <button class="accordion-header" onclick="toggleAccordion(this)">8. ¿Qué es un "Bug" y qué es el proceso de "Debugging"? <span>+</span></button>
                <div class="accordion-content"><p>Un "Bug" es un error, fallo o defecto de software que causa que un programa funcione de manera incorrecta o inesperada. El "Debugging" (depuración) es el proceso técnico de buscar, rastrear, aislar y corregir dichos fallos en el código fuente.</p></div>
            </div>

            <div class="accordion-item">
                <button class="accordion-header" onclick="toggleAccordion(this)">9. ¿Por qué es importante el lenguaje de programación C en la historia de la computación? <span>+</span></button>
                <div class="accordion-content"><p>Porque demostró que un lenguaje de alto nivel podía ser tan eficiente como el lenguaje ensamblador para sistemas operativos complejos (como UNIX). Además, sirvió como base sintáctica e conceptual para los lenguajes más populares de la actualidad.</p></div>
            </div>

            <div class="accordion-item">
                <button class="accordion-header" onclick="toggleAccordion(this)">10. ¿Qué rol juegan las variables dentro de un programa informático? <span>+</span></button>
                <div class="accordion-content"><p>Las variables funcionan como contenedores o espacios de memoria reservados a los cuales se les asigna un nombre simbólico. Sirven para almacenar, recuperar y manipular datos dinámicos durante el tiempo de ejecución de la aplicación.</p></div>
            </div>
        </div>

        <!-- TAB: CONCLUSION -->
        <div id="conclusion" class="tab-content">
            <h1>Conclusión</h1>
            <p class="subtitle">Síntesis y consideraciones finales</p>
            <div class="glass-card">
                <p>La culminación de este trabajo de investigación subraya que la programación no es simplemente una actividad técnica estática, sino una disciplina dinámica en constante evolución que requiere una base teórica sólida y el dominio práctico de herramientas especializadas. Desde los conceptos básicos de algoritmos hasta el uso de entornos integrados como Android Studio o IntelliJ, cada elemento cumple una función crítica en la creación de soluciones digitales eficientes.</p>
                <br>
                <p>A través del recorrido histórico, se hace evidente que el desarrollo de software progresa de manera iterativa: cada generación de lenguajes ha buscado abstraer la complejidad del hardware para permitir que la mente humana se concentre plenamente en la resolución lógica de los problemas. El entendimiento profundo de estas bases conceptuales e históricas capacita a los estudiantes e ingenieros de software para adaptarse con agilidad a los rápidos cambios tecnológicos del mercado global.</p>
            </div>
        </div>

    </div>

    <!-- INTERACTIVE JAVASCRIPT FOR NAVIGATION & ACCORDIONS -->
    <script>
        function openTab(evt, tabName) {
            // Hide all tab content
            const tabContents = document.getElementsByClassName("tab-content");
            for (let i = 0; i < tabContents.length; i++) {
                tabContents[i].classList.remove("active");
            }

            // Remove active status from all navigation buttons
            const navButtons = document.getElementsByClassName("nav-btn");
            for (let i = 0; i < navButtons.length; i++) {
                navButtons[i].classList.remove("active");
            }

            // Show selected tab content and highlight button
            document.getElementById(tabName).classList.add("active");
            evt.currentTarget.classList.add("active");
        }

        function toggleAccordion(header) {
            const content = header.nextElementSibling;
            const icon = header.querySelector("span");
            
            if (content.style.maxHeight && content.style.maxHeight !== "0px") {
                content.style.maxHeight = "0px";
                icon.innerText = "+";
            } else {
                content.style.maxHeight = content.scrollHeight + "px";
                icon.innerText = "−";
            }
        }
    </script>
</body>
</html>
