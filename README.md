# Shiva-hackers
<!DOCTYPE html>
<html lang="en" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>NETRUNNER // CYBER-LMS v4.2</title>
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Google Fonts: JetBrains Mono & Share Tech Mono -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:ital,wght@0,300;0,400;0,500;0,700;0,800;1,400&family=Share+Tech+Mono&display=swap" rel="stylesheet">
    
    <!-- Font Awesome for Cyber Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        mono: ['"JetBrains Mono"', '"Share Tech Mono"', 'monospace'],
                        display: ['"Share Tech Mono"', 'monospace'],
                    },
                    colors: {
                        cyber: {
                            black: '#050807',
                            dark: '#090e0c',
                            panel: '#0c1411',
                            border: '#143326',
                            green: '#00ff41',
                            greenDim: '#00b32d',
                            cyan: '#00f3ff',
                            red: '#ff2a55',
                            amber: '#ffb800',
                        }
                    },
                    boxShadow: {
                        'neon-green': '0 0 12px rgba(0, 255, 65, 0.35), inset 0 0 6px rgba(0, 255, 65, 0.15)',
                        'neon-cyan': '0 0 12px rgba(0, 243, 255, 0.35), inset 0 0 6px rgba(0, 243, 255, 0.15)',
                        'neon-red': '0 0 12px rgba(255, 42, 85, 0.35), inset 0 0 6px rgba(255, 42, 85, 0.15)',
                    }
                }
            }
        }
    </script>

    <style>
        /* Custom Cyber Scrollbars & Effects */
        * {
            scrollbar-width: thin;
            scrollbar-color: #00ff41 #090e0c;
        }
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #090e0c;
        }
        ::-webkit-scrollbar-thumb {
            background: #143326;
            border-radius: 3px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #00ff41;
        }

        body {
            background-color: #050807;
            color: #d1fae5;
            font-family: 'JetBrains Mono', monospace;
            overflow-x: hidden;
        }

        /* Subtle CRT Scanline Overlay */
        .scanlines {
            position: fixed;
            top: 0;
            left: 0;
            width: 100vw;
            height: 100vh;
            background: linear-gradient(
                rgba(18, 16, 16, 0) 50%, 
                rgba(0, 0, 0, 0.28) 50%
            ), linear-gradient(
                90deg,
                rgba(255, 0, 0, 0.02),
                rgba(0, 255, 0, 0.01),
                rgba(0, 0, 255, 0.02)
            );
            background-size: 100% 3px, 6px 100%;
            pointer-events: none;
            z-index: 9998;
        }

        /* Terminal Blinking Cursor */
        @keyframes blink {
            0%, 49% { opacity: 1; }
            50%, 100% { opacity: 0; }
        }
        .cursor-blink {
            animation: blink 1s infinite;
        }

        /* Glitch / Pulse subtle glow */
        .glow-text-green {
            text-shadow: 0 0 8px rgba(0, 255, 65, 0.6);
        }
        .glow-text-cyan {
            text-shadow: 0 0 8px rgba(0, 243, 255, 0.6);
        }
        .glow-text-red {
            text-shadow: 0 0 8px rgba(255, 42, 85, 0.6);
        }

        /* Panel Glassmorphism */
        .cyber-card {
            background: rgba(12, 20, 17, 0.88);
            backdrop-filter: blur(8px);
            border: 1px solid #143326;
            transition: all 0.2s ease;
        }
        .cyber-card:hover {
            border-color: rgba(0, 255, 65, 0.45);
        }

        /* Custom Input Autofill Override for Dark Theme */
        input:-webkit-autofill,
        input:-webkit-autofill:hover, 
        input:-webkit-autofill:focus, 
        select:-webkit-autofill {
            -webkit-text-fill-color: #00ff41;
            -webkit-box-shadow: 0 0 0px 1000px #090e0c inset;
            transition: background-color 5000s ease-in-out 0s;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col relative selection:bg-cyber-green selection:text-cyber-black">

    <!-- Matrix Digital Rain Canvas -->
    <canvas id="matrix-canvas" class="fixed inset-0 w-full h-full pointer-events-none opacity-25 z-0"></canvas>
    
    <!-- CRT Scanline Overlay -->
    <div id="scanline-layer" class="scanlines"></div>

    <!-- System Toast Notification Container -->
    <div id="toast-container" class="fixed top-4 right-4 z-[9999] flex flex-col gap-2 max-w-sm w-full pointer-events-none px-4 sm:px-0"></div>

    <!-- Top Global System Status Bar -->
    <header class="relative z-20 border-b border-cyber-border bg-cyber-dark/95 backdrop-blur-md px-4 py-2.5 flex flex-wrap items-center justify-between gap-2">
        <div class="flex items-center gap-3">
            <div class="w-8 h-8 rounded border border-cyber-green/60 bg-cyber-green/10 flex items-center justify-center shadow-neon-green">
                <i class="fa-solid fa-terminal text-cyber-green text-sm"></i>
            </div>
            <div>
                <div class="flex items-center gap-2">
                    <span class="font-display font-bold tracking-wider text-cyber-green glow-text-green text-base sm:text-lg">NETRUNNER // LMS</span>
                    <span class="text-[10px] px-1.5 py-0.5 rounded bg-cyber-green/10 border border-cyber-green/40 text-cyber-green">v4.2.9-ROOT</span>
                </div>
                <p class="text-[10px] text-emerald-500/70 hidden sm:block">ENCRYPTED CYBER-WARFARE & EXPLOIT ACADEMY</p>
            </div>
        </div>

        <div class="flex items-center gap-2 sm:gap-4 text-xs">
            <div class="hidden md:flex items-center gap-2 text-emerald-400/80 bg-cyber-black/60 px-2.5 py-1 rounded border border-cyber-border">
                <span class="w-2 h-2 rounded-full bg-cyber-green animate-pulse"></span>
                <span>NODE: <strong class="text-cyber-cyan">KANDY-01</strong></span>
                <span class="text-cyber-border">|</span>
                <span id="live-clock">00:00:00 UTC</span>
            </div>

            <!-- Toggle Matrix Effect -->
            <button onclick="toggleMatrix()" id="matrix-toggle-btn" title="Toggle Matrix Rain Background" class="px-2.5 py-1.5 rounded border border-cyber-border bg-cyber-panel hover:border-cyber-cyan text-cyber-cyan transition flex items-center gap-1.5">
                <i class="fa-solid fa-code"></i>
                <span class="hidden sm:inline">MATRIX: ON</span>
            </button>

            <!-- Active Session Controls (Injected dynamically) -->
            <div id="header-session-controls" class="flex items-center gap-2"></div>
        </div>
    </header>

    <!-- MAIN APPLICATION CONTAINER -->
    <main id="app-root" class="relative z-10 flex-1 flex flex-col">
        <!-- Views are rendered dynamically into #app-root -->
    </main>

    <!-- MODAL OVERLAY CONTAINER -->
    <div id="modal-backdrop" class="fixed inset-0 bg-black/80 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
        <div id="modal-content" class="cyber-card rounded-lg max-w-2xl w-full max-h-[90vh] overflow-y-auto border-cyber-green/50 shadow-neon-green p-5 sm:p-6 relative">
            <!-- Modal Body injected dynamically -->
        </div>
    </div>

    <!-- JavaScript Application Logic -->
    <script>
        /**
         * ============================================================================
         * 1. MATRIX DIGITAL RAIN CANVAS ENGINE
         * ============================================================================
         */
        const canvas = document.getElementById('matrix-canvas');
        const ctx = canvas.getContext('2d');
        let matrixEnabled = true;
        let matrixAnimationId = null;

        const matrixChars = 'アァカサタナハマヤャラワガザダバパイィキシチニヒミリヰギジヂビピウゥクスツヌフムユュルグズブヅプエェケセテネヘメレヱゲゼデベペオォコソトノホモヨョロヲゴゾドボポヴッン0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ$+-*/=%"\'#&_(),.;:?!\\|{}<>[]^~';
        const fontSize = 14;
        let columns = 0;
        let drops = [];

        function resizeMatrixCanvas() {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
            columns = Math.floor(canvas.width / fontSize);
            drops = [];
            for (let i = 0; i < columns; i++) {
                drops[i] = Math.random() * -100;
            }
        }

        function drawMatrix() {
            if (!matrixEnabled) return;
            ctx.fillStyle = 'rgba(5, 8, 7, 0.07)';
            ctx.fillRect(0, 0, canvas.width, canvas.height);

            ctx.fillStyle = '#00ff41';
            ctx.font = fontSize + 'px "JetBrains Mono", monospace';

            for (let i = 0; i < drops.length; i++) {
                const text = matrixChars.charAt(Math.floor(Math.random() * matrixChars.length));
                // Occasional cyan highlight character
                ctx.fillStyle = Math.random() > 0.96 ? '#00f3ff' : '#00ff41';
                ctx.fillText(text, i * fontSize, drops[i] * fontSize);

                if (drops[i] * fontSize > canvas.height && Math.random() > 0.975) {
                    drops[i] = 0;
                }
                drops[i]++;
            }
            matrixAnimationId = requestAnimationFrame(drawMatrix);
        }

        function toggleMatrix() {
            matrixEnabled = !matrixEnabled;
            const btn = document.getElementById('matrix-toggle-btn');
            if (matrixEnabled) {
                canvas.style.opacity = '0.25';
                btn.innerHTML = '<i class="fa-solid fa-code"></i><span class="hidden sm:inline">MATRIX: ON</span>';
                drawMatrix();
            } else {
                cancelAnimationFrame(matrixAnimationId);
                canvas.style.opacity = '0';
                btn.innerHTML = '<i class="fa-solid fa-code"></i><span class="hidden sm:inline">MATRIX: OFF</span>';
            }
        }

        window.addEventListener('resize', resizeMatrixCanvas);

        /**
         * ============================================================================
         * 2. STATE MANAGEMENT & LOCALSTORAGE PERSISTENCE
         * ============================================================================
         */
        const STORAGE_KEYS = {
            STUDENTS: 'netrunner_lms_students_v1',
            COURSES: 'netrunner_lms_courses_v1',
            LOGS: 'netrunner_lms_logs_v1',
            SESSION: 'netrunner_lms_session_v1'
        };

        // Pre-populated realistic courses with interactive lessons & terminal challenges
        const DEFAULT_COURSES = [
            {
                id: 'crs-101',
                title: 'Network Reconnaissance & Nmap Mastery',
                category: 'Penetration Testing',
                difficulty: 'Beginner',
                xpReward: 450,
                description: 'Master active & passive reconnaissance, SYN stealth scanning, service enumeration, and NSE scripting to map target attack surfaces.',
                lessons: [
                    {
                        id: 'les-101-1',
                        title: '01. TCP 3-Way Handshake & Stealth Scanning',
                        duration: '15 MIN',
                        content: 'Before launching exploits, an operative must map open ports without triggering IDS alerts. A SYN Stealth Scan (-sS) sends a SYN packet and awaits a SYN-ACK, immediately sending an RST packet instead of completing the handshake.',
                        codeSnippet: '# Run SYN Stealth Scan with OS & Version detection\nsudo nmap -sS -sV -O -p- 10.10.14.22 -oN recon_target.txt',
                        challengePrompt: 'Execute an Nmap SYN stealth scan (-sS) targeting IP 10.10.14.22 in the terminal below:',
                        expectedCommand: 'nmap -sS 10.10.14.22',
                        hint: 'Type: nmap -sS 10.10.14.22'
                    },
                    {
                        id: 'les-101-2',
                        title: '02. Nmap Scripting Engine (NSE) Vuln Checks',
                        duration: '25 MIN',
                        content: 'NSE allows operatives to automate vulnerability detection using Lua scripts. Categorized scripts like "vuln" or "auth" probe services for known CVEs such as EternalBlue (MS17-010).',
                        codeSnippet: '# Scan SMB service for MS17-010 vulnerability\nnmap -p 445 --script smb-vuln-ms17-010 10.10.14.22',
                        challengePrompt: 'What port does SMB (Server Message Block) typically run on? Enter the port number:',
                        expectedCommand: '445',
                        hint: 'Look at the -p flag in the code snippet above (445).'
                    },
                    {
                        id: 'les-101-3',
                        title: '03. Evading Firewalls with Fragmented Packets',
                        duration: '20 MIN',
                        content: 'Stateless packet filters can often be bypassed by splitting TCP headers across multiple tiny IP fragments using the -f flag or custom MTU sizes.',
                        codeSnippet: '# Fragment packets and spoof source MAC\nnmap -f --mtu 16 --spoof-mac 0 10.10.14.22',
                        challengePrompt: 'Enter the Nmap flag used to fragment IP packets:',
                        expectedCommand: '-f',
                        hint: 'Single dash followed by the first letter of fragment (-f).'
                    }
                ]
            },
            {
                id: 'crs-102',
                title: 'Web Exploitation: SQLi & Auth Bypass',
                category: 'Penetration Testing',
                difficulty: 'Intermediate',
                xpReward: 750,
                description: 'Weaponize malformed SQL queries to bypass authentication gates, extract database schemas via UNION-based injection, and automate dumps.',
                lessons: [
                    {
                        id: 'les-102-1',
                        title: '01. Classic Authentication Bypass Payloads',
                        duration: '20 MIN',
                        content: 'When user input is concatenated directly into a SQL query without parameterized statements, injecting a tautology forces the WHERE clause to evaluate to TRUE.',
                        codeSnippet: "SELECT * FROM users WHERE username = '' OR 1=1--' AND password = '...';",
                        challengePrompt: 'Enter the classic boolean tautology SQL injection payload (e.g. \' OR 1=1--):',
                        expectedCommand: "' OR 1=1--",
                        hint: "Type: ' OR 1=1--"
                    },
                    {
                        id: 'les-102-2',
                        title: '02. UNION-Based Schema Enumeration',
                        duration: '30 MIN',
                        content: 'The UNION operator combines the results of two SELECT queries. Both queries must return the exact same number of columns with compatible data types.',
                        codeSnippet: "' UNION SELECT null, table_name, column_name FROM information_schema.columns--",
                        challengePrompt: 'Which SQL keyword combines results from two SELECT statements?',
                        expectedCommand: 'UNION',
                        hint: '5-letter uppercase SQL keyword: UNION'
                    }
                ]
            },
            {
                id: 'crs-103',
                title: 'Applied Cryptography & Hash Cracking',
                category: 'Cryptography',
                difficulty: 'Intermediate',
                xpReward: 650,
                description: 'Analyze symmetric vs asymmetric ciphers, break weak MD5/NTLM hashes using Hashcat rule-based attacks, and inspect TLS handshakes.',
                lessons: [
                    {
                        id: 'les-103-1',
                        title: '01. Identifying Hash Signatures & Entropy',
                        duration: '15 MIN',
                        content: 'An MD5 digest always outputs a 128-bit (32 hexadecimal character) string. Due to collision vulnerabilities, MD5 is cryptographically broken.',
                        codeSnippet: '# Example MD5 Hash (32 hex chars):\n5f4dcc3b5aa765d61d8327deb882cf99  --> "password"',
                        challengePrompt: 'How many hexadecimal characters are in a standard MD5 hash?',
                        expectedCommand: '32',
                        hint: '128 bits divided by 4 bits per hex character = 32'
                    },
                    {
                        id: 'les-103-2',
                        title: '02. GPU Accelerated Dictionary Attacks',
                        duration: '25 MIN',
                        content: 'Hashcat leverages GPU parallelization to test billions of candidate passwords per second using wordlists like rockyou.txt combined with mutation rules.',
                        codeSnippet: 'hashcat -m 0 -a 0 hashes.txt /usr/share/wordlists/rockyou.txt -r best64.rule',
                        challengePrompt: 'Enter the Hashcat flag used to specify the hash mode (type):',
                        expectedCommand: '-m',
                        hint: 'Look at the first flag after hashcat (-m).'
                    }
                ]
            },
            {
                id: 'crs-104',
                title: 'Binary Exploitation & Stack Buffer Overflows',
                category: 'Reverse Engineering',
                difficulty: 'Elite',
                xpReward: 1200,
                description: 'Disassemble x86_64 ELF binaries in GDB, overwrite the Instruction Pointer (RIP/EIP), and craft NOP sled shellcode payloads.',
                lessons: [
                    {
                        id: 'les-104-1',
                        title: '01. Stack Frames & EIP/RIP Control',
                        duration: '35 MIN',
                        content: 'Unsafe C functions like strcpy() and gets() fail to verify buffer boundaries. Overflowing a local buffer overwrites the saved Return Address on the stack, hijacking control flow.',
                        codeSnippet: 'python3 -c \'print("A"*72 + "\\xef\\xbe\\xad\\xde")\' | ./vuln_binary',
                        challengePrompt: 'Which unsafe C standard library function copies strings without bounds checking?',
                        expectedCommand: 'strcpy',
                        hint: 'Starts with str and ends with cpy (strcpy).'
                    },
                    {
                        id: 'les-104-2',
                        title: '02. NOP Sleds & Shellcode Execution',
                        duration: '40 MIN',
                        content: 'In x86 assembly, opcode 0x90 represents NOP (No Operation). Prepending a sled of 0x90 bytes increases the landing zone reliability for jumping into shellcode.',
                        codeSnippet: 'nop_sled = b"\\x90" * 32\npayload = nop_sled + shellcode + return_addr',
                        challengePrompt: 'Enter the hexadecimal x86 opcode byte for a NOP instruction:',
                        expectedCommand: '0x90',
                        hint: '0x90'
                    }
                ]
            }
        ];

        // Pre-populated Students
        const DEFAULT_STUDENTS = [
            {
                id: 'usr-001',
                handle: 'neo_01',
                fullName: 'Thomas Anderson',
                email: 'neo@zion.net',
                password: 'password123',
                track: 'Penetration Testing',
                status: 'Active',
                joinedAt: '2026-11-18',
                enrolledCourses: ['crs-101', 'crs-102'],
                completedLessons: ['les-101-1', 'les-101-2', 'les-101-3', 'les-102-1']
            },
            {
                id: 'usr-002',
                handle: 'trinity_sec',
                fullName: 'Trinity Moss',
                email: 'trinity@nebuchadnezzar.io',
                password: 'password123',
                track: 'Reverse Engineering',
                status: 'Active',
                joinedAt: '2026-11-21',
                enrolledCourses: ['crs-101', 'crs-104'],
                completedLessons: ['les-101-1', 'les-104-1']
            },
            {
                id: 'usr-003',
                handle: 'cipher_ghost',
                fullName: 'Elliot Alderson',
                email: 'fsociety@proton.me',
                password: 'password123',
                track: 'Cryptography',
                status: 'Suspended',
                joinedAt: '2026-11-25',
                enrolledCourses: ['crs-103'],
                completedLessons: []
            }
        ];

        const DEFAULT_LOGS = [
            { time: '09:12:04', level: 'SYS', msg: 'Kernel v4.2.9 initialized. Firewall rules active.' },
            { time: '09:45:19', level: 'AUTH', msg: 'Operative [neo_01] completed module [03. Evading Firewalls].' },
            { time: '10:14:52', level: 'WARN', msg: 'Operative [cipher_ghost] flagged for unauthorized port sweep.' },
            { time: '11:02:10', level: 'SYS', msg: 'Encrypted SQLite/LocalStorage state synchronized.' }
        ];

        // Application State
        let state = {
            students: [],
            courses: [],
            logs: [],
            session: null, // { role: 'admin' | 'student', userId?: string, handle: string }
            authTab: 'student-login', // 'student-login' | 'student-register' | 'admin-login'
            adminView: 'overview', // 'overview' | 'students' | 'courses' | 'logs'
            studentView: 'dashboard', // 'dashboard' | 'catalog' | 'course-viewer'
            activeCourseId: null,
            activeLessonIndex: 0,
            studentSearchQuery: '',
            studentFilterStatus: 'ALL'
        };

        function loadState() {
            try {
                const storedStudents = localStorage.getItem(STORAGE_KEYS.STUDENTS);
                const storedCourses = localStorage.getItem(STORAGE_KEYS.COURSES);
                const storedLogs = localStorage.getItem(STORAGE_KEYS.LOGS);
                const storedSession = localStorage.getItem(STORAGE_KEYS.SESSION);

                state.students = storedStudents ? JSON.parse(storedStudents) : DEFAULT_STUDENTS;
                state.courses = storedCourses ? JSON.parse(storedCourses) : DEFAULT_COURSES;
                state.logs = storedLogs ? JSON.parse(storedLogs) : DEFAULT_LOGS;
                state.session = storedSession ? JSON.parse(storedSession) : null;

                // Ensure defaults are saved on first boot
                if (!storedStudents) saveStudents();
                if (!storedCourses) saveCourses();
                if (!storedLogs) saveLogs();
            } catch (e) {
                console.error('State load error:', e);
                state.students = DEFAULT_STUDENTS;
                state.courses = DEFAULT_COURSES;
                state.logs = DEFAULT_LOGS;
            }
        }

        function saveStudents() {
            localStorage.setItem(STORAGE_KEYS.STUDENTS, JSON.stringify(state.students));
        }

        function saveCourses() {
            localStorage.setItem(STORAGE_KEYS.COURSES, JSON.stringify(state.courses));
        }

        function saveLogs() {
            localStorage.setItem(STORAGE_KEYS.LOGS, JSON.stringify(state.logs));
        }

        function saveSession() {
            if (state.session) {
                localStorage.setItem(STORAGE_KEYS.SESSION, JSON.stringify(state.session));
            } else {
                localStorage.removeItem(STORAGE_KEYS.SESSION);
            }
        }

        function pushAuditLog(level, msg) {
            const now = new Date();
            const timeStr = now.toTimeString().split(' ')[0];
            state.logs.unshift({ time: timeStr, level, msg });
            if (state.logs.length > 50) state.logs.pop();
            saveLogs();
        }

        /**
         * ============================================================================
         * 3. HELPER FUNCTIONS (TOASTS, XP CALCULATION, MODAL, SANITIZATION)
         * ============================================================================
         */
        function escapeHTML(str) {
            if (!str) return '';
            return String(str)
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;')
                .replace(/'/g, '&#039;');
        }

        function showToast(message, type = 'success') {
            const container = document.getElementById('toast-container');
            const toast = document.createElement('div');
            
            const styles = {
                success: 'border-cyber-green bg-cyber-dark/95 text-cyber-green shadow-neon-green',
                error: 'border-cyber-red bg-cyber-dark/95 text-cyber-red shadow-neon-red',
                info: 'border-cyber-cyan bg-cyber-dark/95 text-cyber-cyan shadow-neon-cyan'
            };

            const icons = {
                success: 'fa-shield-check fa-check-circle',
                error: 'fa-triangle-exclamation',
                info: 'fa-terminal'
            };

            toast.className = `pointer-events-auto border ${styles[type] || styles.info} rounded px-4 py-3 text-xs font-mono flex items-start gap-3 transition-all duration-300 transform translate-x-0`;
            toast.innerHTML = `
                <i class="fa-solid ${icons[type] || icons.info} mt-0.5 text-sm"></i>
                <div class="flex-1 leading-relaxed">${escapeHTML(message)}</div>
            `;

            container.appendChild(toast);

            setTimeout(() => {
                toast.style.opacity = '0';
                toast.style.transform = 'translateX(20px)';
                setTimeout(() => toast.remove(), 300);
            }, 3800);
        }

        function calculateStudentStats(student) {
            let totalXP = 0;
            let totalEnrolledLessons = 0;
            let completedEnrolledLessons = 0;

            student.enrolledCourses.forEach(courseId => {
                const course = state.courses.find(c => c.id === courseId);
                if (course && course.lessons.length > 0) {
                    totalEnrolledLessons += course.lessons.length;
                    const doneInCourse = course.lessons.filter(l => student.completedLessons.includes(l.id)).length;
                    completedEnrolledLessons += doneInCourse;
                    
                    // Proportional XP based on lessons completed
                    const xpPerLesson = Math.round(course.xpReward / course.lessons.length);
                    totalXP += doneInCourse * xpPerLesson;
                }
            });

            const progressPct = totalEnrolledLessons === 0 
                ? 0 
                : Math.round((completedEnrolledLessons / totalEnrolledLessons) * 100);

            const level = Math.floor(totalXP / 300) + 1;
            const ranks = ['SCRIPT KIDDIE', 'PACKET SNIFFER', 'EXPLOIT DEV', 'ZERO-DAY HUNTER', 'NETRUNNER ELITE', 'CYBER OVERLORD'];
            const rank = ranks[Math.min(level - 1, ranks.length - 1)];

            return { totalXP, progressPct, level, rank, totalEnrolledLessons, completedEnrolledLessons };
        }

        function openModal(htmlContent) {
            const backdrop = document.getElementById('modal-backdrop');
            const content = document.getElementById('modal-content');
            content.innerHTML = htmlContent;
            backdrop.classList.remove('hidden');
            backdrop.classList.add('flex');
        }

        function closeModal() {
            const backdrop = document.getElementById('modal-backdrop');
            backdrop.classList.add('hidden');
            backdrop.classList.remove('flex');
        }

        // Close modal on backdrop click
        document.getElementById('modal-backdrop').addEventListener('click', (e) => {
            if (e.target.id === 'modal-backdrop') closeModal();
        });

        function copyTextToClipboard(text, btnElement) {
            const textarea = document.createElement('textarea');
            textarea.value = text;
            document.body.appendChild(textarea);
            textarea.select();
            try {
                document.execCommand('copy');
                showToast('[CLIPBOARD] Payload copied to buffer.', 'info');
                if (btnElement) {
                    const orig = btnElement.innerHTML;
                    btnElement.innerHTML = '<i class="fa-solid fa-check"></i> COPIED';
                    setTimeout(() => btnElement.innerHTML = orig, 1500);
                }
            } catch (err) {
                showToast('[ERROR] Clipboard access blocked.', 'error');
            }
            document.body.removeChild(textarea);
        }

        /**
         * ============================================================================
         * 4. AUTHENTICATION HANDLERS
         * ============================================================================
         */
        function switchAuthTab(tab) {
            state.authTab = tab;
            renderApp();
        }

        function handleAdminLogin(e) {
            e.preventDefault();
            const username = document.getElementById('admin-username').value.trim();
            const password = document.getElementById('admin-password').value;
            const feedback = document.getElementById('auth-terminal-feedback');

            if (username === 'mrx' && password === 'mrxlove123') {
                state.session = { role: 'admin', handle: 'mrx' };
                state.adminView = 'overview';
                saveSession();
                pushAuditLog('ROOT', 'Admin [mrx] authenticated via Root Console.');
                showToast('[ACCESS GRANTED] Welcome back, Root Admin mrx.', 'success');
                renderApp();
            } else {
                feedback.innerHTML = `<span class="text-cyber-red glow-text-red">[ERROR: INVALID ROOT CREDENTIALS] Unauthorized intrusion attempt logged.</span>`;
                pushAuditLog('ALERT', `Failed root login attempt using handle [${username || 'UNKNOWN'}].`);
                showToast('[ACCESS DENIED] Invalid Root Credentials.', 'error');
            }
        }

        function handleStudentLogin(e) {
            e.preventDefault();
            const identifier = document.getElementById('login-identifier').value.trim().toLowerCase();
            const password = document.getElementById('login-password').value;
            const feedback = document.getElementById('auth-terminal-feedback');

            const student = state.students.find(s => 
                (s.handle.toLowerCase() === identifier || s.email.toLowerCase() === identifier) && 
                s.password === password
            );

            if (!student) {
                feedback.innerHTML = `<span class="text-cyber-red">[ERROR: INVALID CREDENTIALS] Operative handle/email or passkey mismatch.</span>`;
                showToast('[AUTH FAILED] Invalid operative credentials.', 'error');
                return;
            }

            if (student.status === 'Suspended') {
                feedback.innerHTML = `<span class="text-cyber-amber">[ACCESS REVOKED] Your operative clearance has been suspended by Root Admin.</span>`;
                showToast('[ACCOUNT SUSPENDED] Contact Root Admin mrx.', 'error');
                return;
            }

            state.session = { role: 'student', userId: student.id, handle: student.handle };
            state.studentView = 'dashboard';
            saveSession();
            pushAuditLog('AUTH', `Operative [${student.handle}] established encrypted session.`);
            showToast(`[ACCESS GRANTED] Welcome, Operative ${student.handle}.`, 'success');
            renderApp();
        }

        function fillDemoStudent() {
            state.authTab = 'student-login';
            renderApp();
            setTimeout(() => {
                const idInput = document.getElementById('login-identifier');
                const pwInput = document.getElementById('login-password');
                if (idInput && pwInput) {
                    idInput.value = 'neo_01';
                    pwInput.value = 'password123';
                    showToast('[AUTO-FILL] Demo operative credentials loaded. Click INITIALIZE SESSION.', 'info');
                }
            }, 50);
        }

        function handleStudentRegister(e) {
            e.preventDefault();
            const fullName = document.getElementById('reg-fullname').value.trim();
            const handle = document.getElementById('reg-handle').value.trim().replace(/\s+/g, '_');
            const email = document.getElementById('reg-email').value.trim().toLowerCase();
            const password = document.getElementById('reg-password').value;
            const track = document.getElementById('reg-track').value;
            const feedback = document.getElementById('auth-terminal-feedback');

            if (!fullName || !handle || !email || !password) {
                feedback.innerHTML = `<span class="text-cyber-red">[ERROR: INCOMPLETE PAYLOAD] All registration fields are mandatory.</span>`;
                return;
            }

            if (handle.toLowerCase() === 'mrx') {
                feedback.innerHTML = `<span class="text-cyber-red">[ERROR: RESERVED IDENTIFIER] Handle 'mrx' is reserved for Root System.</span>`;
                return;
            }

            const exists = state.students.some(s => s.handle.toLowerCase() === handle.toLowerCase() || s.email === email);
            if (exists) {
                feedback.innerHTML = `<span class="text-cyber-red">[ERROR: COLLISION DETECTED] Operative handle or email already exists in database.</span>`;
                showToast('[REGISTRATION FAILED] Handle or email already registered.', 'error');
                return;
            }

            // Automatically enroll new student in starter course if available
            const starterCourse = state.courses[0] ? [state.courses[0].id] : [];

            const newStudent = {
                id: 'usr-' + Date.now(),
                handle,
                fullName,
                email,
                password,
                track,
                status: 'Active',
                joinedAt: new Date().toISOString().split('T')[0],
                enrolledCourses: starterCourse,
                completedLessons: []
            };

            state.students.unshift(newStudent);
            saveStudents();

            // Auto-login newly registered student
            state.session = { role: 'student', userId: newStudent.id, handle: newStudent.handle };
            state.studentView = 'dashboard';
            saveSession();

            pushAuditLog('NEW_USER', `New operative registered: [${newStudent.handle}] (${track}).`);
            showToast(`[OPERATIVE REGISTERED] Identity ${newStudent.handle} provisioned & logged in!`, 'success');
            renderApp();
        }

        function logout() {
            if (state.session) {
                pushAuditLog('AUTH', `Session terminated for [${state.session.handle}].`);
            }
            state.session = null;
            state.activeCourseId = null;
            saveSession();
            showToast('[SESSION TERMINATED] Connection closed securely.', 'info');
            renderApp();
        }

        /**
         * ============================================================================
         * 5. ADMIN ACTIONS (STUDENT MANAGEMENT & COURSE CRUD)
         * ============================================================================
         */
        function toggleStudentStatus(studentId) {
            const student = state.students.find(s => s.id === studentId);
            if (!student) return;
            student.status = student.status === 'Active' ? 'Suspended' : 'Active';
            saveStudents();
            pushAuditLog('ADMIN', `Admin [mrx] set operative [${student.handle}] status to ${student.status.toUpperCase()}.`);
            showToast(`Operative ${student.handle} is now ${student.status}.`, student.status === 'Active' ? 'success' : 'error');
            renderApp();
        }

        function resetStudentProgress(studentId) {
            const student = state.students.find(s => s.id === studentId);
            if (!student) return;
            student.completedLessons = [];
            saveStudents();
            pushAuditLog('ADMIN', `Admin [mrx] wiped XP & lab progress for [${student.handle}].`);
            showToast(`[WIPED] Progress reset for operative ${student.handle}.`, 'info');
            renderApp();
        }

        function deleteStudent(studentId) {
            const student = state.students.find(s => s.id === studentId);
            if (!student) return;
            
            openModal(`
                <div class="space-y-4">
                    <div class="flex items-center gap-3 text-cyber-red">
                        <i class="fa-solid fa-skull-crossbones text-2xl"></i>
                        <h3 class="text-lg font-bold tracking-wider">CONFIRM OPERATIVE PURGE</h3>
                    </div>
                    <p class="text-xs text-emerald-200 leading-relaxed">
                        Are you sure you want to permanently purge operative <strong class="text-cyber-cyan">${escapeHTML(student.handle)}</strong> (${escapeHTML(student.email)}) from the NETRUNNER mainframe? This action cannot be undone.
                    </p>
                    <div class="flex justify-end gap-3 pt-3 border-t border-cyber-border">
                        <button onclick="closeModal()" class="px-4 py-2 rounded border border-cyber-border text-xs hover:bg-cyber-panel">ABORT</button>
                        <button onclick="confirmDeleteStudent('${student.id}')" class="px-4 py-2 rounded bg-cyber-red/20 border border-cyber-red text-cyber-red text-xs font-bold hover:bg-cyber-red hover:text-black transition">
                            EXECUTE PURGE
                        </button>
                    </div>
                </div>
            `);
        }

        function confirmDeleteStudent(studentId) {
            const student = state.students.find(s => s.id === studentId);
            state.students = state.students.filter(s => s.id !== studentId);
            saveStudents();
            closeModal();
            if (student) {
                pushAuditLog('PURGE', `Admin [mrx] purged operative [${student.handle}] from database.`);
                showToast(`[PURGED] Operative ${student.handle} deleted.`, 'error');
            }
            renderApp();
        }

        function openCourseEditorModal(courseId = null) {
            const isEdit = Boolean(courseId);
            const course = isEdit ? state.courses.find(c => c.id === courseId) : {
                title: '',
                category: 'Penetration Testing',
                difficulty: 'Beginner',
                xpReward: 500,
                description: '',
                lessons: [
                    {
                        id: 'les-' + Date.now(),
                        title: '01. Initial Enumeration & Recon',
                        duration: '20 MIN',
                        content: 'Analyze the target system architecture and identify exposed entry vectors.',
                        codeSnippet: 'nmap -sV -p- target.local',
                        challengePrompt: 'Type "nmap" to initialize the scanner:',
                        expectedCommand: 'nmap',
                        hint: 'nmap'
                    }
                ]
            };

            const lessonsJSON = escapeHTML(JSON.stringify(course.lessons, null, 2));

            openModal(`
                <div class="space-y-4">
                    <div class="flex items-center justify-between border-b border-cyber-border pb-3">
                        <div class="flex items-center gap-2 text-cyber-green">
                            <i class="fa-solid fa-folder-plus"></i>
                            <h3 class="text-base font-bold tracking-wider">${isEdit ? 'EDIT TRAINING MODULE' : 'DEPLOY NEW TRAINING MODULE'}</h3>
                        </div>
                        <button onclick="closeModal()" class="text-emerald-500 hover:text-cyber-red"><i class="fa-solid fa-xmark"></i></button>
                    </div>

                    <form onsubmit="saveCourseForm(event, '${courseId || ''}')" class="space-y-3 text-xs">
                        <div>
                            <label class="block text-emerald-400 mb-1">MODULE TITLE *</label>
                            <input type="text" id="crs-title" required value="${escapeHTML(course.title)}" placeholder="e.g., Active Directory Kerberoasting" class="w-full bg-cyber-black border border-cyber-border rounded px-3 py-2 text-cyber-green focus:outline-none focus:border-cyber-green">
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                            <div>
                                <label class="block text-emerald-400 mb-1">TRACK / CATEGORY</label>
                                <select id="crs-category" class="w-full bg-cyber-black border border-cyber-border rounded px-3 py-2 text-cyber-cyan focus:outline-none focus:border-cyber-cyan">
                                    <option value="Penetration Testing" ${course.category === 'Penetration Testing' ? 'selected' : ''}>Penetration Testing</option>
                                    <option value="Cryptography" ${course.category === 'Cryptography' ? 'selected' : ''}>Cryptography</option>
                                    <option value="Network Defense" ${course.category === 'Network Defense' ? 'selected' : ''}>Network Defense</option>
                                    <option value="Reverse Engineering" ${course.category === 'Reverse Engineering' ? 'selected' : ''}>Reverse Engineering</option>
                                </select>
                            </div>
                            <div>
                                <label class="block text-emerald-400 mb-1">CLEARANCE LEVEL</label>
                                <select id="crs-difficulty" class="w-full bg-cyber-black border border-cyber-border rounded px-3 py-2 text-cyber-amber focus:outline-none focus:border-cyber-amber">
                                    <option value="Beginner" ${course.difficulty === 'Beginner' ? 'selected' : ''}>Beginner</option>
                                    <option value="Intermediate" ${course.difficulty === 'Intermediate' ? 'selected' : ''}>Intermediate</option>
                                    <option value="Elite" ${course.difficulty === 'Elite' ? 'selected' : ''}>Elite</option>
                                </select>
                            </div>
                            <div>
                                <label class="block text-emerald-400 mb-1">XP BOUNTY</label>
                                <input type="number" id="crs-xp" required min="100" max="5000" step="50" value="${course.xpReward}" class="w-full bg-cyber-black border border-cyber-border rounded px-3 py-2 text-cyber-green focus:outline-none focus:border-cyber-green">
                            </div>
                        </div>

                        <div>
                            <label class="block text-emerald-400 mb-1">BRIEFING DESCRIPTION *</label>
                            <textarea id="crs-desc" rows="2" required placeholder="Mission objectives and skills acquired..." class="w-full bg-cyber-black border border-cyber-border rounded px-3 py-2 text-emerald-100 focus:outline-none focus:border-cyber-green">${escapeHTML(course.description)}</textarea>
                        </div>

                        <div>
                            <div class="flex items-center justify-between mb-1">
                                <label class="text-emerald-400">LAB LESSONS & TERMINAL CHALLENGES (JSON ARRAY)</label>
                                <span class="text-[10px] text-cyber-cyan">Editable Lab Payload</span>
                            </div>
                            <textarea id="crs-lessons-json" rows="7" class="w-full bg-cyber-black border border-cyber-border rounded p-2.5 font-mono text-[11px] text-emerald-300 focus:outline-none focus:border-cyber-cyan">${lessonsJSON}</textarea>
                        </div>

                        <div class="flex justify-end gap-3 pt-3 border-t border-cyber-border">
                            <button type="button" onclick="closeModal()" class="px-4 py-2 rounded border border-cyber-border hover:bg-cyber-panel">CANCEL</button>
                            <button type="submit" class="px-4 py-2 rounded bg-cyber-green/20 border border-cyber-green text-cyber-green font-bold hover:bg-cyber-green hover:text-black transition shadow-neon-green">
                                ${isEdit ? 'UPDATE MODULE' : 'DEPLOY MODULE'}
                            </button>
                        </div>
                    </form>
                </div>
            `);
        }

        function saveCourseForm(e, courseId) {
            e.preventDefault();
            const title = document.getElementById('crs-title').value.trim();
            const category = document.getElementById('crs-category').value;
            const difficulty = document.getElementById('crs-difficulty').value;
            const xpReward = parseInt(document.getElementById('crs-xp').value, 10) || 500;
            const description = document.getElementById('crs-desc').value.trim();
            const lessonsRaw = document.getElementById('crs-lessons-json').value;

            let parsedLessons = [];
            try {
                parsedLessons = JSON.parse(lessonsRaw);
                if (!Array.isArray(parsedLessons) || parsedLessons.length === 0) {
                    throw new Error('Lessons must be a non-empty JSON array.');
                }
            } catch (err) {
                showToast(`[JSON SYNTAX ERROR] ${err.message}`, 'error');
                return;
            }

            if (courseId) {
                const idx = state.courses.findIndex(c => c.id === courseId);
                if (idx !== -1) {
                    state.courses[idx] = { ...state.courses[idx], title, category, difficulty, xpReward, description, lessons: parsedLessons };
                    pushAuditLog('COURSE', `Admin [mrx] updated module [${title}].`);
                    showToast(`[UPDATED] Module "${title}" recompiled.`, 'success');
                }
            } else {
                const newCourse = {
                    id: 'crs-' + Date.now(),
                    title,
                    category,
                    difficulty,
                    xpReward,
                    description,
                    lessons: parsedLessons
                };
                state.courses.unshift(newCourse);
                pushAuditLog('COURSE', `Admin [mrx] deployed new module [${title}].`);
                showToast(`[DEPLOYED] Module "${title}" is now live!`, 'success');
            }

            saveCourses();
            closeModal();
            renderApp();
        }

        function deleteCourse(courseId) {
            const course = state.courses.find(c => c.id === courseId);
            if (!course) return;
            state.courses = state.courses.filter(c => c.id !== courseId);
            // Also clean up enrollments
            state.students.forEach(s => {
                s.enrolledCourses = s.enrolledCourses.filter(id => id !== courseId);
            });
            saveCourses();
            saveStudents();
            pushAuditLog('COURSE', `Admin [mrx] decommissioned module [${course.title}].`);
            showToast(`[DECOMMISSIONED] Module "${course.title}" removed.`, 'error');
            renderApp();
        }

        /**
         * ============================================================================
         * 6. STUDENT LMS ACTIONS (ENROLLMENT & INTERACTIVE TERMINAL LABS)
         * ============================================================================
         */
        function getCurrentStudent() {
            if (!state.session || state.session.role !== 'student') return null;
            return state.students.find(s => s.id === state.session.userId);
        }

        function enrollInCourse(courseId) {
            const student = getCurrentStudent();
            const course = state.courses.find(c => c.id === courseId);
            if (!student || !course) return;

            if (!student.enrolledCourses.includes(courseId)) {
                student.enrolledCourses.push(courseId);
                saveStudents();
                pushAuditLog('ENROLL', `Operative [${student.handle}] enrolled in [${course.title}].`);
                showToast(`[ENROLLED] Access granted to ${course.title}.`, 'success');
            }
            launchCourseViewer(courseId);
        }

        function launchCourseViewer(courseId, lessonIndex = 0) {
            state.activeCourseId = courseId;
            state.activeLessonIndex = lessonIndex;
            state.studentView = 'course-viewer';
            renderApp();
        }

        function verifyLabChallenge(e, courseId, lessonId) {
            e.preventDefault();
            const student = getCurrentStudent();
            const course = state.courses.find(c => c.id === courseId);
            if (!student || !course) return;

            const lesson = course.lessons.find(l => l.id === lessonId);
            const inputEl = document.getElementById('lab-terminal-input');
            const outputEl = document.getElementById('lab-terminal-output');
            const userCmd = inputEl.value.trim();

            if (!userCmd) return;

            // Flexible matching (case-insensitive check or substring match for flags/commands)
            const expected = lesson.expectedCommand.trim().toLowerCase();
            const actual = userCmd.toLowerCase();

            if (actual === expected || actual.includes(expected)) {
                outputEl.innerHTML = `
                    <div class="text-cyber-green mt-2">
                        <div>$ ${escapeHTML(userCmd)}</div>
                        <div class="font-bold mt-1">[+] EXPLOIT / COMMAND VERIFIED! FLAG CAPTURED: FLAG{NETRUNNER_${lesson.id.toUpperCase()}}</div>
                        <div class="text-cyber-cyan text-[11px]">[+] Lab progress synchronized with Root Mainframe.</div>
                    </div>
                `;
                if (!student.completedLessons.includes(lesson.id)) {
                    student.completedLessons.push(lesson.id);
                    saveStudents();
                    pushAuditLog('LAB_CLEAR', `Operative [${student.handle}] cleared lab [${lesson.title}].`);
                    showToast(`[LAB CLEARED] +XP awarded! Progress saved.`, 'success');
                    // Re-render sidebar progress indicators while keeping output visible
                    setTimeout(() => renderApp(), 900);
                } else {
                    showToast(`[VERIFIED] Lab already completed.`, 'info');
                }
            } else {
                outputEl.innerHTML = `
                    <div class="text-cyber-red mt-2">
                        <div>$ ${escapeHTML(userCmd)}</div>
                        <div>[-] COMMAND REJECTED: Unexpected output or syntax.</div>
                        <div class="text-cyber-amber text-[11px]">[HINT] ${escapeHTML(lesson.hint)}</div>
                    </div>
                `;
                showToast('[LAB ERROR] Incorrect payload/command. Check hint.', 'error');
            }
        }

        function toggleLessonManualComplete(lessonId) {
            const student = getCurrentStudent();
            if (!student) return;
            const idx = student.completedLessons.indexOf(lessonId);
            if (idx === -1) {
                student.completedLessons.push(lessonId);
                showToast('[COMPLETED] Module marked complete.', 'success');
            } else {
                student.completedLessons.splice(idx, 1);
                showToast('[RESET] Module marked incomplete.', 'info');
            }
            saveStudents();
            renderApp();
        }

        /**
         * ============================================================================
         * 7. VIEW RENDERERS (AUTH PORTAL, ADMIN CONSOLE, STUDENT DASHBOARD)
         * ============================================================================
         */
        function renderHeaderControls() {
            const container = document.getElementById('header-session-controls');
            if (!state.session) {
                container.innerHTML = `
                    <span class="px-2.5 py-1 rounded border border-cyber-amber/40 bg-cyber-amber/10 text-cyber-amber text-[11px]">
                        <i class="fa-solid fa-lock mr-1"></i>UNAUTHENTICATED
                    </span>
                `;
                return;
            }

            const isAdmin = state.session.role === 'admin';
            container.innerHTML = `
                <div class="flex items-center gap-2">
                    <span class="px-2.5 py-1 rounded border ${isAdmin ? 'border-cyber-red/60 bg-cyber-red/10 text-cyber-red' : 'border-cyber-green/60 bg-cyber-green/10 text-cyber-green'} text-xs font-bold">
                        <i class="fa-solid ${isAdmin ? 'fa-user-secret' : 'fa-user-astronaut'} mr-1"></i>${escapeHTML(state.session.handle)}
                    </span>
                    <button onclick="logout()" class="px-2.5 py-1.5 rounded border border-cyber-red/60 bg-cyber-red/10 hover:bg-cyber-red hover:text-black text-cyber-red transition font-bold flex items-center gap-1.5">
                        <i class="fa-solid fa-power-off"></i>
                        <span class="hidden sm:inline">EXIT</span>
                    </button>
                </div>
            `;
        }

        function renderAuthPortal() {
            const tab = state.authTab;
            return `
                <div class="flex-1 flex items-center justify-center p-4 sm:p-8">
                    <div class="max-w-4xl w-full grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">
                        
                        <!-- Left Terminal Info Panel -->
                        <div class="lg:col-span-5 cyber-card rounded-lg p-6 flex flex-col justify-between border-cyber-green/40 shadow-neon-green">
                            <div class="space-y-4">
                                <div class="inline-flex items-center gap-2 px-2.5 py-1 rounded bg-cyber-green/10 border border-cyber-green/40 text-cyber-green text-xs">
                                    <span class="w-2 h-2 rounded-full bg-cyber-green animate-ping"></span>
                                    SECURE GATEWAY ACTIVE
                                </div>
                                <h1 class="text-2xl sm:text-3xl font-display font-bold text-white leading-tight">
                                    INFILTRATE. LEARN. <span class="text-cyber-green glow-text-green">DOMINATE.</span>
                                </h1>
                                <p class="text-xs text-emerald-300/80 leading-relaxed">
                                    Welcome to <strong class="text-cyber-cyan">NETRUNNER // LMS</strong>. Train in live simulated terminal environments covering Offensive Exploitation, Cryptography, and Reverse Engineering.
                                </p>

                                <div class="bg-cyber-black/90 border border-cyber-border rounded p-3.5 text-[11px] space-y-1.5 font-mono">
                                    <div class="text-emerald-500">// SYSTEM TELEMETRY</div>
                                    <div class="flex justify-between">
                                        <span class="text-emerald-400/70">REGISTERED OPERATIVES:</span>
                                        <span class="text-cyber-green font-bold">${state.students.length}</span>
                                    </div>
                                    <div class="flex justify-between">
                                        <span class="text-emerald-400/70">ACTIVE LAB MODULES:</span>
                                        <span class="text-cyber-cyan font-bold">${state.courses.length}</span>
                                    </div>
                                    <div class="flex justify-between">
                                        <span class="text-emerald-400/70">ENCRYPTION:</span>
                                        <span class="text-cyber-amber">AES-256-GCM</span>
                                    </div>
                                </div>
                            </div>

                            <div class="pt-6 mt-6 border-t border-cyber-border space-y-2">
                                <div class="text-[11px] text-emerald-400/70">QUICK TEST ACCESS:</div>
                                <button type="button" onclick="fillDemoStudent()" class="w-full py-2 px-3 rounded border border-cyber-cyan/50 bg-cyber-cyan/10 hover:bg-cyber-cyan hover:text-black text-cyber-cyan text-xs font-bold transition flex items-center justify-center gap-2">
                                    <i class="fa-solid fa-bolt"></i> AUTO-FILL DEMO STUDENT (neo_01)
                                </button>
                            </div>
                        </div>

                        <!-- Right Authentication Terminal -->
                        <div class="lg:col-span-7 cyber-card rounded-lg p-6 flex flex-col justify-between">
                            <div>
                                <!-- Terminal Window Header -->
                                <div class="flex items-center justify-between pb-4 mb-5 border-b border-cyber-border">
                                    <div class="flex items-center gap-1.5">
                                        <span class="w-3 h-3 rounded-full bg-cyber-red/80"></span>
                                        <span class="w-3 h-3 rounded-full bg-cyber-amber/80"></span>
                                        <span class="w-3 h-3 rounded-full bg-cyber-green/80"></span>
                                        <span class="ml-2 text-xs text-emerald-500">root@netrunner:~/auth$</span>
                                    </div>
                                    <span class="text-[11px] text-cyber-cyan">SSH-2.0</span>
                                </div>

                                <!-- Role / Mode Switcher Tabs -->
                                <div class="grid grid-cols-3 gap-2 mb-6 bg-cyber-black p-1 rounded border border-cyber-border text-xs">
                                    <button onclick="switchAuthTab('student-login')" class="py-2 px-2 rounded font-bold transition flex items-center justify-center gap-1.5 ${tab === 'student-login' ? 'bg-cyber-green text-black shadow-neon-green' : 'text-emerald-400 hover:text-white'}">
                                        <i class="fa-solid fa-right-to-bracket"></i>
                                        <span>STUDENT LOGIN</span>
                                    </button>
                                    <button onclick="switchAuthTab('student-register')" class="py-2 px-2 rounded font-bold transition flex items-center justify-center gap-1.5 ${tab === 'student-register' ? 'bg-cyber-cyan text-black shadow-neon-cyan' : 'text-emerald-400 hover:text-white'}">
                                        <i class="fa-solid fa-user-plus"></i>
                                        <span>REGISTER</span>
                                    </button>
                                    <button onclick="switchAuthTab('admin-login')" class="py-2 px-2 rounded font-bold transition flex items-center justify-center gap-1.5 ${tab === 'admin-login' ? 'bg-cyber-red text-black shadow-neon-red' : 'text-emerald-400 hover:text-white'}">
                                        <i class="fa-solid fa-terminal"></i>
                                        <span>ADMIN ROOT</span>
                                    </button>
                                </div>

                                <!-- Terminal Status Output Line -->
                                <div id="auth-terminal-feedback" class="mb-4 bg-cyber-black border border-cyber-border rounded px-3 py-2 text-xs font-mono">
                                    <span class="text-cyber-green">[READY]</span> Awaiting authentication handshake...<span class="cursor-blink">_</span>
                                </div>

                                <!-- TAB 1: STUDENT LOGIN -->
                                ${tab === 'student-login' ? `
                                    <form onsubmit="handleStudentLogin(event)" class="space-y-4 text-xs">
                                        <div>
                                            <label class="block text-emerald-400 mb-1.5">OPERATIVE HANDLE OR EMAIL</label>
                                            <div class="relative">
                                                <span class="absolute left-3 top-2.5 text-cyber-green">&gt;</span>
                                                <input type="text" id="login-identifier" required placeholder="neo_01 or neo@zion.net" class="w-full bg-cyber-black border border-cyber-border rounded pl-7 pr-3 py-2.5 text-cyber-green focus:outline-none focus:border-cyber-green">
                                            </div>
                                        </div>
                                        <div>
                                            <label class="block text-emerald-400 mb-1.5">ACCESS PASSKEY</label>
                                            <div class="relative">
                                                <span class="absolute left-3 top-2.5 text-cyber-green">&gt;</span>
                                                <input type="password" id="login-password" required placeholder="••••••••••••" class="w-full bg-cyber-black border border-cyber-border rounded pl-7 pr-3 py-2.5 text-cyber-green focus:outline-none focus:border-cyber-green">
                                            </div>
                                        </div>
                                        <button type="submit" class="w-full py-3 rounded bg-cyber-green/20 border border-cyber-green text-cyber-green font-bold tracking-wider hover:bg-cyber-green hover:text-black transition shadow-neon-green">
                                            INITIALIZE OPERATIVE SESSION &gt;&gt;
                                        </button>
                                    </form>
                                ` : ''}

                                <!-- TAB 2: STUDENT REGISTRATION -->
                                ${tab === 'student-register' ? `
                                    <form onsubmit="handleStudentRegister(event)" class="space-y-3.5 text-xs">
                                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                            <div>
                                                <label class="block text-cyber-cyan mb-1">OPERATIVE HANDLE (ALIAS) *</label>
                                                <input type="text" id="reg-handle" required placeholder="e.g., zero_cool" class="w-full bg-cyber-black border border-cyber-border rounded px-3 py-2 text-cyber-cyan focus:outline-none focus:border-cyber-cyan">
                                            </div>
                                            <div>
                                                <label class="block text-cyber-cyan mb-1">FULL CIVILIAN NAME *</label>
                                                <input type="text" id="reg-fullname" required placeholder="e.g., Dade Murphy" class="w-full bg-cyber-black border border-cyber-border rounded px-3 py-2 text-cyber-cyan focus:outline-none focus:border-cyber-cyan">
                                            </div>
                                        </div>
                                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                            <div>
                                                <label class="block text-cyber-cyan mb-1">ENCRYPTED COMMS (EMAIL) *</label>
                                                <input type="email" id="reg-email" required placeholder="operative@darknet.org" class="w-full bg-cyber-black border border-cyber-border rounded px-3 py-2 text-cyber-cyan focus:outline-none focus:border-cyber-cyan">
                                            </div>
                                            <div>
                                                <label class="block text-cyber-cyan mb-1">SPECIALIZATION TRACK *</label>
                                                <select id="reg-track" class="w-full bg-cyber-black border border-cyber-border rounded px-3 py-2 text-cyber-green focus:outline-none focus:border-cyber-cyan">
                                                    <option value="Penetration Testing">Penetration Testing</option>
                                                    <option value="Cryptography">Cryptography</option>
                                                    <option value="Network Defense">Network Defense</option>
                                                    <option value="Reverse Engineering">Reverse Engineering</option>
                                                </select>
                                            </div>
                                        </div>
                                        <div>
                                            <label class="block text-cyber-cyan mb-1">CREATE PASSKEY *</label>
                                            <input type="password" id="reg-password" required minlength="4" placeholder="Minimum 4 characters" class="w-full bg-cyber-black border border-cyber-border rounded px-3 py-2 text-cyber-cyan focus:outline-none focus:border-cyber-cyan">
                                        </div>
                                        <button type="submit" class="w-full py-3 rounded bg-cyber-cyan/20 border border-cyber-cyan text-cyber-cyan font-bold tracking-wider hover:bg-cyber-cyan hover:text-black transition shadow-neon-cyan">
                                            PROVISION NEW OPERATIVE ID &gt;&gt;
                                        </button>
                                    </form>
                                ` : ''}

                                <!-- TAB 3: ADMIN ROOT ACCESS -->
                                ${tab === 'admin-login' ? `
                                    <form onsubmit="handleAdminLogin(event)" class="space-y-4 text-xs">
                                        <div class="p-3 rounded border border-cyber-red/40 bg-cyber-red/10 text-cyber-red text-[11px]">
                                            <i class="fa-solid fa-triangle-exclamation mr-1"></i>
                                            <strong>RESTRICTED ZONE:</strong> Root privilege escalation requires Level-0 Overlord credentials.
                                        </div>
                                        <div>
                                            <label class="block text-cyber-red mb-1.5">ROOT IDENTIFIER</label>
                                            <div class="relative">
                                                <span class="absolute left-3 top-2.5 text-cyber-red">#</span>
                                                <input type="text" id="admin-username" required placeholder="Enter root handle..." class="w-full bg-cyber-black border border-cyber-border rounded pl-7 pr-3 py-2.5 text-cyber-red focus:outline-none focus:border-cyber-red">
                                            </div>
                                        </div>
                                        <div>
                                            <label class="block text-cyber-red mb-1.5">ROOT MASTER KEY</label>
                                            <div class="relative">
                                                <span class="absolute left-3 top-2.5 text-cyber-red">#</span>
                                                <input type="password" id="admin-password" required placeholder="Enter root passkey..." class="w-full bg-cyber-black border border-cyber-border rounded pl-7 pr-3 py-2.5 text-cyber-red focus:outline-none focus:border-cyber-red">
                                            </div>
                                        </div>
                                        <button type="submit" class="w-full py-3 rounded bg-cyber-red/20 border border-cyber-red text-cyber-red font-bold tracking-wider hover:bg-cyber-red hover:text-black transition shadow-neon-red">
                                            ESCALATE TO ROOT SHELL &gt;&gt;
                                        </button>
                                    </form>
                                ` : ''}
                            </div>

                            <div class="mt-6 pt-3 border-t border-cyber-border flex justify-between items-center text-[10px] text-emerald-500/70">
                                <span>ALL CONNECTIONS MONITORED</span>
                                <span>PERSISTENCE: LOCALSTORAGE</span>
                            </div>
                        </div>
                    </div>
                </div>
            `;
        }

        /**
         * ============================================================================
         * 8. ADMIN ROOT CONSOLE VIEW (`mrx`)
         * ============================================================================
         */
        function setAdminView(view) {
            state.adminView = view;
            renderApp();
        }

        function renderAdminConsole() {
            const totalStudents = state.students.length;
            const activeStudents = state.students.filter(s => s.status === 'Active').length;
            const totalCourses = state.courses.length;
            const totalEnrollments = state.students.reduce((acc, s) => acc + s.enrolledCourses.length, 0);

            // Filtered students
            const filteredStudents = state.students.filter(s => {
                const matchesQuery = s.handle.toLowerCase().includes(state.studentSearchQuery.toLowerCase()) ||
                                     s.fullName.toLowerCase().includes(state.studentSearchQuery.toLowerCase()) ||
                                     s.email.toLowerCase().includes(state.studentSearchQuery.toLowerCase()) ||
                                     s.track.toLowerCase().includes(state.studentSearchQuery.toLowerCase());
                const matchesStatus = state.studentFilterStatus === 'ALL' || s.status === state.studentFilterStatus;
                return matchesQuery && matchesStatus;
            });

            return `
                <div class="flex-1 flex flex-col lg:flex-row">
                    <!-- Admin Sidebar Navigation -->
                    <aside class="lg:w-64 border-b lg:border-b-0 lg:border-r border-cyber-border bg-cyber-dark/90 p-4 flex flex-col justify-between">
                        <div class="space-y-4">
                            <div class="p-3 rounded border border-cyber-red/50 bg-cyber-red/10">
                                <div class="text-[10px] text-cyber-red font-bold tracking-widest">ROOT PRIVILEGE</div>
                                <div class="text-sm font-bold text-white flex items-center gap-2 mt-0.5">
                                    <span class="w-2 h-2 rounded-full bg-cyber-red animate-ping"></span>
                                    OVERLORD: mrx
                                </div>
                            </div>

                            <nav class="flex lg:flex-col gap-1.5 overflow-x-auto pb-1 lg:pb-0 text-xs">
                                <button onclick="setAdminView('overview')" class="px-3 py-2.5 rounded text-left font-bold flex items-center gap-2.5 whitespace-nowrap transition ${state.adminView === 'overview' ? 'bg-cyber-green/20 border border-cyber-green text-cyber-green shadow-neon-green' : 'text-emerald-400 hover:bg-cyber-panel'}">
                                    <i class="fa-solid fa-chart-line w-4"></i> SYSTEM OVERVIEW
                                </button>
                                <button onclick="setAdminView('students')" class="px-3 py-2.5 rounded text-left font-bold flex items-center gap-2.5 whitespace-nowrap transition ${state.adminView === 'students' ? 'bg-cyber-green/20 border border-cyber-green text-cyber-green shadow-neon-green' : 'text-emerald-400 hover:bg-cyber-panel'}">
                                    <i class="fa-solid fa-users-gear w-4"></i> OPERATIVES (${totalStudents})
                                </button>
                                <button onclick="setAdminView('courses')" class="px-3 py-2.5 rounded text-left font-bold flex items-center gap-2.5 whitespace-nowrap transition ${state.adminView === 'courses' ? 'bg-cyber-green/20 border border-cyber-green text-cyber-green shadow-neon-green' : 'text-emerald-400 hover:bg-cyber-panel'}">
                                    <i class="fa-solid fa-book-skull w-4"></i> LAB MODULES (${totalCourses})
                                </button>
                                <button onclick="setAdminView('logs')" class="px-3 py-2.5 rounded text-left font-bold flex items-center gap-2.5 whitespace-nowrap transition ${state.adminView === 'logs' ? 'bg-cyber-green/20 border border-cyber-green text-cyber-green shadow-neon-green' : 'text-emerald-400 hover:bg-cyber-panel'}">
                                    <i class="fa-solid fa-terminal w-4"></i> AUDIT LOGS
                                </button>
                            </nav>
                        </div>

                        <div class="hidden lg:block pt-4 border-t border-cyber-border text-[11px] text-emerald-500/70 space-y-1">
                            <div>KERNEL: <span class="text-cyber-green">ONLINE</span></div>
                            <div>THREAT LEVEL: <span class="text-cyber-amber">ELEVATED</span></div>
                        </div>
                    </aside>

                    <!-- Admin Main Content Workspace -->
                    <section class="flex-1 p-4 sm:p-6 space-y-6 overflow-y-auto">
                        
                        <!-- Top Telemetry KPI Cards -->
                        <div class="grid grid-cols-1 sm:grid-cols-2 xl:grid-cols-4 gap-4">
                            <div class="cyber-card rounded-lg p-4 border-l-4 border-l-cyber-green">
                                <div class="text-[11px] text-emerald-400/80 flex justify-between">
                                    <span>REGISTERED OPERATIVES</span>
                                    <i class="fa-solid fa-user-ninja text-cyber-green"></i>
                                </div>
                                <div class="text-2xl font-display font-bold text-white mt-1">${totalStudents}</div>
                                <div class="text-[10px] text-cyber-green mt-1">${activeStudents} Active / ${totalStudents - activeStudents} Suspended</div>
                            </div>

                            <div class="cyber-card rounded-lg p-4 border-l-4 border-l-cyber-cyan">
                                <div class="text-[11px] text-emerald-400/80 flex justify-between">
                                    <span>DEPLOYED LAB MODULES</span>
                                    <i class="fa-solid fa-microchip text-cyber-cyan"></i>
                                </div>
                                <div class="text-2xl font-display font-bold text-white mt-1">${totalCourses}</div>
                                <div class="text-[10px] text-cyber-cyan mt-1">Interactive Terminal Labs</div>
                            </div>

                            <div class="cyber-card rounded-lg p-4 border-l-4 border-l-cyber-amber">
                                <div class="text-[11px] text-emerald-400/80 flex justify-between">
                                    <span>TOTAL ENROLLMENTS</span>
                                    <i class="fa-solid fa-network-wired text-cyber-amber"></i>
                                </div>
                                <div class="text-2xl font-display font-bold text-white mt-1">${totalEnrollments}</div>
                                <div class="text-[10px] text-cyber-amber mt-1">Active Neural Links</div>
                            </div>

                            <div class="cyber-card rounded-lg p-4 border-l-4 border-l-cyber-red">
                                <div class="text-[11px] text-emerald-400/80 flex justify-between">
                                    <span>MAINFRAME INTEGRITY</span>
                                    <i class="fa-solid fa-shield-halved text-cyber-red"></i>
                                </div>
                                <div class="text-2xl font-display font-bold text-cyber-green mt-1">99.98%</div>
                                <div class="text-[10px] text-emerald-400 mt-1">Zero Breaches Detected</div>
                            </div>
                        </div>

                        <!-- VIEW: OVERVIEW (Shows Quick Student Table + Live Audit Terminal) -->
                        ${state.adminView === 'overview' ? `
                            <div class="grid grid-cols-1 xl:grid-cols-3 gap-6">
                                <!-- Recent Operatives -->
                                <div class="xl:col-span-2 cyber-card rounded-lg p-5">
                                    <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
                                        <h2 class="text-sm font-bold text-cyber-green tracking-wider"><i class="fa-solid fa-users mr-2"></i>OPERATIVE ROSTER & PROGRESS</h2>
                                        <button onclick="setAdminView('students')" class="text-xs text-cyber-cyan hover:underline">MANAGE ALL &gt;&gt;</button>
                                    </div>
                                    <div class="overflow-x-auto">
                                        <table class="w-full text-left text-xs">
                                            <thead class="border-b border-cyber-border text-emerald-500">
                                                <tr>
                                                    <th class="py-2 pr-3">HANDLE</th>
                                                    <th class="py-2 px-3">TRACK</th>
                                                    <th class="py-2 px-3">PROGRESS</th>
                                                    <th class="py-2 pl-3 text-right">STATUS</th>
                                                </tr>
                                            </thead>
                                            <tbody class="divide-y divide-cyber-border/50">
                                                ${state.students.slice(0, 5).map(s => {
                                                    const stats = calculateStudentStats(s);
                                                    return `
                                                        <tr class="hover:bg-cyber-black/40">
                                                            <td class="py-2.5 pr-3">
                                                                <div class="font-bold text-white">${escapeHTML(s.handle)}</div>
                                                                <div class="text-[10px] text-emerald-500">${escapeHTML(s.email)}</div>
                                                            </td>
                                                            <td class="py-2.5 px-3 text-cyber-cyan">${escapeHTML(s.track)}</td>
                                                            <td class="py-2.5 px-3">
                                                                <div class="flex items-center gap-2">
                                                                    <div class="w-20 bg-cyber-black h-1.5 rounded-full overflow-hidden border border-cyber-border">
                                                                        <div class="bg-cyber-green h-full" style="width: ${stats.progressPct}%"></div>
                                                                    </div>
                                                                    <span class="text-[11px] text-cyber-green">${stats.progressPct}%</span>
                                                                </div>
                                                                <div class="text-[10px] text-emerald-500">LVL ${stats.level} • ${stats.totalXP} XP</div>
                                                            </td>
                                                            <td class="py-2.5 pl-3 text-right">
                                                                <span class="px-2 py-0.5 rounded text-[10px] font-bold ${s.status === 'Active' ? 'bg-cyber-green/10 text-cyber-green border border-cyber-green/40' : 'bg-cyber-red/10 text-cyber-red border border-cyber-red/40'}">
                                                                    ${s.status.toUpperCase()}
                                                                </span>
                                                            </td>
                                                        </tr>
                                                    `;
                                                }).join('')}
                                            </tbody>
                                        </table>
                                    </div>
                                </div>

                                <!-- Live Audit Terminal -->
                                <div class="cyber-card rounded-lg p-5 flex flex-col">
                                    <div class="flex items-center justify-between mb-3">
                                        <h2 class="text-sm font-bold text-cyber-cyan tracking-wider"><i class="fa-solid fa-terminal mr-2"></i>LIVE AUDIT STREAM</h2>
                                        <span class="w-2 h-2 rounded-full bg-cyber-green animate-ping"></span>
                                    </div>
                                    <div class="flex-1 bg-cyber-black border border-cyber-border rounded p-3 font-mono text-[11px] space-y-2 max-h-72 overflow-y-auto">
                                        ${state.logs.slice(0, 12).map(log => {
                                            const color = log.level === 'ALERT' || log.level === 'PURGE' ? 'text-cyber-red' : 
                                                          log.level === 'ROOT' || log.level === 'NEW_USER' ? 'text-cyber-cyan' : 'text-cyber-green';
                                            return `
                                                <div class="leading-snug border-b border-cyber-border/30 pb-1.5">
                                                    <span class="text-emerald-600">[${log.time}]</span>
                                                    <span class="${color} font-bold">[${log.level}]</span>
                                                    <span class="text-emerald-100">${escapeHTML(log.msg)}</span>
                                                </div>
                                            `;
                                        }).join('')}
                                    </div>
                                </div>
                            </div>
                        ` : ''}

                        <!-- VIEW: FULL STUDENT MANAGEMENT -->
                        ${state.adminView === 'students' ? `
                            <div class="cyber-card rounded-lg p-5 space-y-4">
                                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                                    <div>
                                        <h2 class="text-base font-bold text-cyber-green tracking-wider">OPERATIVE DATABASE MANAGEMENT</h2>
                                        <p class="text-xs text-emerald-400/70">Monitor progress, revoke access, or purge operative records.</p>
                                    </div>
                                    <div class="flex flex-wrap gap-2 text-xs">
                                        <input type="text" oninput="state.studentSearchQuery = this.value; renderApp();" value="${escapeHTML(state.studentSearchQuery)}" placeholder="Search handle, email, track..." class="bg-cyber-black border border-cyber-border rounded px-3 py-1.5 text-cyber-green focus:outline-none focus:border-cyber-green">
                                        <select onchange="state.studentFilterStatus = this.value; renderApp();" class="bg-cyber-black border border-cyber-border rounded px-3 py-1.5 text-cyber-cyan focus:outline-none">
                                            <option value="ALL" ${state.studentFilterStatus === 'ALL' ? 'selected' : ''}>ALL STATUS</option>
                                            <option value="Active" ${state.studentFilterStatus === 'Active' ? 'selected' : ''}>ACTIVE ONLY</option>
                                            <option value="Suspended" ${state.studentFilterStatus === 'Suspended' ? 'selected' : ''}>SUSPENDED ONLY</option>
                                        </select>
                                    </div>
                                </div>

                                <div class="overflow-x-auto">
                                    <table class="w-full text-left text-xs">
                                        <thead class="border-b border-cyber-border text-emerald-400 bg-cyber-black/60">
                                            <tr>
                                                <th class="p-3">OPERATIVE</th>
                                                <th class="p-3">TRACK</th>
                                                <th class="p-3">ENROLLED</th>
                                                <th class="p-3">PROGRESS & XP</th>
                                                <th class="p-3">STATUS</th>
                                                <th class="p-3 text-right">ROOT ACTIONS</th>
                                            </tr>
                                        </thead>
                                        <tbody class="divide-y divide-cyber-border/60">
                                            ${filteredStudents.length === 0 ? `
                                                <tr><td colspan="6" class="p-6 text-center text-emerald-500">No operatives matching query parameters.</td></tr>
                                            ` : filteredStudents.map(s => {
                                                const stats = calculateStudentStats(s);
                                                return `
                                                    <tr class="hover:bg-cyber-black/40 transition">
                                                        <td class="p-3">
                                                            <div class="font-bold text-white text-sm">${escapeHTML(s.handle)}</div>
                                                            <div class="text-[11px] text-emerald-400">${escapeHTML(s.fullName)} • ${escapeHTML(s.email)}</div>
                                                            <div class="text-[10px] text-emerald-600">Joined: ${s.joinedAt}</div>
                                                        </td>
                                                        <td class="p-3">
                                                            <span class="px-2 py-1 rounded bg-cyber-cyan/10 border border-cyber-cyan/30 text-cyber-cyan text-[11px]">${escapeHTML(s.track)}</span>
                                                        </td>
                                                        <td class="p-3 text-emerald-200">${s.enrolledCourses.length} Modules</td>
                                                        <td class="p-3">
                                                            <div class="flex items-center gap-2">
                                                                <div class="w-24 bg-cyber-black h-2 rounded-full overflow-hidden border border-cyber-border">
                                                                    <div class="bg-cyber-green h-full" style="width: ${stats.progressPct}%"></div>
                                                                </div>
                                                                <span class="font-bold text-cyber-green">${stats.progressPct}%</span>
                                                            </div>
                                                            <div class="text-[10px] text-emerald-400 mt-0.5">LVL ${stats.level} (${stats.totalXP} XP)</div>
                                                        </td>
                                                        <td class="p-3">
                                                            <span class="px-2 py-0.5 rounded text-[10px] font-bold ${s.status === 'Active' ? 'bg-cyber-green/10 text-cyber-green border border-cyber-green/40' : 'bg-cyber-red/10 text-cyber-red border border-cyber-red/40'}">
                                                                ${s.status.toUpperCase()}
                                                            </span>
                                                        </td>
                                                        <td class="p-3 text-right">
                                                            <div class="inline-flex items-center gap-1.5">
                                                                <button onclick="toggleStudentStatus('${s.id}')" title="${s.status === 'Active' ? 'Suspend Operative' : 'Activate Operative'}" class="px-2.5 py-1.5 rounded border ${s.status === 'Active' ? 'border-cyber-amber/50 text-cyber-amber hover:bg-cyber-amber hover:text-black' : 'border-cyber-green/50 text-cyber-green hover:bg-cyber-green hover:text-black'} transition">
                                                                    <i class="fa-solid ${s.status === 'Active' ? 'fa-ban' : 'fa-check'}"></i>
                                                                </button>
                                                                <button onclick="resetStudentProgress('${s.id}')" title="Wipe Student Progress" class="px-2.5 py-1.5 rounded border border-cyber-cyan/50 text-cyber-cyan hover:bg-cyber-cyan hover:text-black transition">
                                                                    <i class="fa-solid fa-rotate-left"></i>
                                                                </button>
                                                                <button onclick="deleteStudent('${s.id}')" title="Purge Operative" class="px-2.5 py-1.5 rounded border border-cyber-red/50 text-cyber-red hover:bg-cyber-red hover:text-black transition">
                                                                    <i class="fa-solid fa-trash"></i>
                                                                </button>
                                                            </div>
                                                        </td>
                                                    </tr>
                                                `;
                                            }).join('')}
                                        </tbody>
                                    </table>
                                </div>
                            </div>
                        ` : ''}

                        <!-- VIEW: COURSE / MODULE MANAGEMENT -->
                        ${state.adminView === 'courses' ? `
                            <div class="space-y-4">
                                <div class="flex flex-wrap items-center justify-between gap-3 cyber-card rounded-lg p-5">
                                    <div>
                                        <h2 class="text-base font-bold text-cyber-cyan tracking-wider">CURRICULUM & LAB ARSENAL</h2>
                                        <p class="text-xs text-emerald-400/70">Deploy new hacking labs, configure XP bounties, or modify terminal challenges.</p>
                                    </div>
                                    <button onclick="openCourseEditorModal()" class="px-4 py-2.5 rounded bg-cyber-green/20 border border-cyber-green text-cyber-green text-xs font-bold hover:bg-cyber-green hover:text-black transition shadow-neon-green flex items-center gap-2">
                                        <i class="fa-solid fa-plus"></i> DEPLOY NEW MODULE
                                    </button>
                                </div>

                                <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                                    ${state.courses.map(c => `
                                        <div class="cyber-card rounded-lg p-5 flex flex-col justify-between">
                                            <div>
                                                <div class="flex items-center justify-between gap-2 mb-2">
                                                    <span class="text-[10px] px-2 py-0.5 rounded bg-cyber-cyan/10 border border-cyber-cyan/40 text-cyber-cyan font-bold">${escapeHTML(c.category)}</span>
                                                    <span class="text-xs font-bold text-cyber-amber">+${c.xpReward} XP</span>
                                                </div>
                                                <h3 class="text-base font-bold text-white mb-1.5">${escapeHTML(c.title)}</h3>
                                                <p class="text-xs text-emerald-300/80 leading-relaxed mb-4">${escapeHTML(c.description)}</p>
                                            </div>
                                            <div class="pt-3 border-t border-cyber-border flex items-center justify-between text-xs">
                                                <span class="text-emerald-400"><i class="fa-solid fa-flask mr-1 text-cyber-green"></i>${c.lessons.length} Interactive Labs • ${escapeHTML(c.difficulty)}</span>
                                                <div class="flex items-center gap-2">
                                                    <button onclick="openCourseEditorModal('${c.id}')" class="px-3 py-1.5 rounded border border-cyber-cyan/50 text-cyber-cyan hover:bg-cyber-cyan hover:text-black transition">
                                                        <i class="fa-solid fa-pen-to-square"></i> EDIT
                                                    </button>
                                                    <button onclick="deleteCourse('${c.id}')" class="px-3 py-1.5 rounded border border-cyber-red/50 text-cyber-red hover:bg-cyber-red hover:text-black transition">
                                                        <i class="fa-solid fa-trash"></i>
                                                    </button>
                                                </div>
                                            </div>
                                        </div>
                                    `).join('')}
                                </div>
                            </div>
                        ` : ''}

                        <!-- VIEW: FULL AUDIT LOGS -->
                        ${state.adminView === 'logs' ? `
                            <div class="cyber-card rounded-lg p-5 space-y-4">
                                <div class="flex items-center justify-between">
                                    <h2 class="text-base font-bold text-cyber-green tracking-wider"><i class="fa-solid fa-file-code mr-2"></i>SYSTEM KERNEL & SECURITY AUDIT LOGS</h2>
                                    <button onclick="state.logs = []; saveLogs(); pushAuditLog('ROOT', 'Audit logs cleared by mrx.'); renderApp();" class="px-3 py-1.5 rounded border border-cyber-red/50 text-cyber-red text-xs hover:bg-cyber-red hover:text-black transition">
                                        PURGE LOGS
                                    </button>
                                </div>
                                <div class="bg-cyber-black border border-cyber-border rounded p-4 font-mono text-xs space-y-2 max-h-[60vh] overflow-y-auto">
                                    ${state.logs.map(log => `
                                        <div class="flex gap-3 border-b border-cyber-border/30 pb-1.5">
                                            <span class="text-emerald-600 shrink-0">${log.time}</span>
                                            <span class="text-cyber-cyan font-bold shrink-0">[${log.level}]</span>
                                            <span class="text-emerald-100">${escapeHTML(log.msg)}</span>
                                        </div>
                                    `).join('')}
                                </div>
                            </div>
                        ` : ''}
                    </section>
                </div>
            `;
        }

        /**
         * ============================================================================
         * 9. STUDENT LMS DASHBOARD & INTERACTIVE COURSE LAB VIEWER
         * ============================================================================
         */
        function setStudentView(view) {
            state.studentView = view;
            renderApp();
        }

        function renderStudentPortal() {
            const student = getCurrentStudent();
            if (!student) {
                logout();
                return '';
            }

            const stats = calculateStudentStats(student);
            const enrolledCourseObjs = state.courses.filter(c => student.enrolledCourses.includes(c.id));

            // If viewing an active course lab
            if (state.studentView === 'course-viewer' && state.activeCourseId) {
                return renderCourseLabViewer(student, state.activeCourseId, state.activeLessonIndex);
            }

            return `
                <div class="flex-1 max-w-7xl w-full mx-auto p-4 sm:p-6 space-y-6">
                    
                    <!-- Operative Profile HUD Banner -->
                    <div class="cyber-card rounded-lg p-5 sm:p-6 border-cyber-green/50 shadow-neon-green flex flex-col lg:flex-row lg:items-center justify-between gap-6">
                        <div class="flex items-start sm:items-center gap-4">
                            <div class="w-14 h-14 sm:w-16 sm:h-16 rounded-lg border-2 border-cyber-green bg-cyber-green/10 flex items-center justify-center shrink-0 shadow-neon-green">
                                <i class="fa-solid fa-user-secret text-2xl sm:text-3xl text-cyber-green"></i>
                            </div>
                            <div>
                                <div class="flex flex-wrap items-center gap-2">
                                    <h1 class="text-xl sm:text-2xl font-display font-bold text-white">${escapeHTML(student.handle)}</h1>
                                    <span class="px-2.5 py-0.5 rounded bg-cyber-cyan/10 border border-cyber-cyan/50 text-cyber-cyan text-[11px] font-bold">
                                        RANK: ${stats.rank}
                                    </span>
                                </div>
                                <p class="text-xs text-emerald-400 mt-0.5">${escapeHTML(student.fullName)} • Track: <span class="text-cyber-green">${escapeHTML(student.track)}</span></p>
                                
                                <!-- XP Progress Bar -->
                                <div class="mt-3 max-w-md">
                                    <div class="flex justify-between text-[11px] mb-1">
                                        <span class="text-cyber-green font-bold">CLEARANCE LEVEL ${stats.level}</span>
                                        <span class="text-emerald-300">${stats.totalXP} XP • ${stats.progressPct}% OVERALL COMPLETION</span>
                                    </div>
                                    <div class="w-full bg-cyber-black h-2 rounded-full overflow-hidden border border-cyber-border">
                                        <div class="bg-gradient-to-r from-cyber-green to-cyber-cyan h-full transition-all duration-500" style="width: ${stats.progressPct}%"></div>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- Student Navigation Tabs -->
                        <div class="flex flex-wrap gap-2 text-xs">
                            <button onclick="setStudentView('dashboard')" class="px-4 py-2.5 rounded font-bold transition flex items-center gap-2 ${state.studentView === 'dashboard' ? 'bg-cyber-green text-black shadow-neon-green' : 'border border-cyber-border bg-cyber-black text-emerald-400 hover:border-cyber-green'}">
                                <i class="fa-solid fa-laptop-code"></i> MY ACTIVE LABS (${enrolledCourseObjs.length})
                            </button>
                            <button onclick="setStudentView('catalog')" class="px-4 py-2.5 rounded font-bold transition flex items-center gap-2 ${state.studentView === 'catalog' ? 'bg-cyber-cyan text-black shadow-neon-cyan' : 'border border-cyber-border bg-cyber-black text-emerald-400 hover:border-cyber-cyan'}">
                                <i class="fa-solid fa-server"></i> MODULE CATALOG (${state.courses.length})
                            </button>
                        </div>
                    </div>

                    <!-- TAB 1: MY ENROLLED LABS -->
                    ${state.studentView === 'dashboard' ? `
                        <div class="space-y-4">
                            <div class="flex items-center justify-between">
                                <h2 class="text-sm font-bold text-cyber-green tracking-wider"><i class="fa-solid fa-terminal mr-2"></i>ASSIGNED TRAINING OPERATIONS</h2>
                                <button onclick="setStudentView('catalog')" class="text-xs text-cyber-cyan hover:underline">+ BROWSE MORE MODULES</button>
                            </div>

                            ${enrolledCourseObjs.length === 0 ? `
                                <div class="cyber-card rounded-lg p-10 text-center space-y-3">
                                    <i class="fa-solid fa-folder-open text-3xl text-emerald-600"></i>
                                    <div class="text-sm font-bold text-white">NO ACTIVE OPERATIONS ENROLLED</div>
                                    <p class="text-xs text-emerald-400/80 max-w-md mx-auto">Access the Module Catalog to initialize your first cyber-warfare training lab.</p>
                                    <button onclick="setStudentView('catalog')" class="px-4 py-2 rounded bg-cyber-cyan/20 border border-cyber-cyan text-cyber-cyan text-xs font-bold hover:bg-cyber-cyan hover:text-black transition">
                                        EXPLORE MODULE CATALOG
                                    </button>
                                </div>
                            ` : `
                                <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
                                    ${enrolledCourseObjs.map(course => {
                                        const doneCount = course.lessons.filter(l => student.completedLessons.includes(l.id)).length;
                                        const totalCount = course.lessons.length;
                                        const pct = totalCount === 0 ? 0 : Math.round((doneCount / totalCount) * 100);
                                        return `
                                            <div class="cyber-card rounded-lg p-5 flex flex-col justify-between border-cyber-green/30">
                                                <div>
                                                    <div class="flex items-center justify-between gap-2 mb-2">
                                                        <span class="text-[10px] px-2 py-0.5 rounded bg-cyber-green/10 border border-cyber-green/40 text-cyber-green font-bold">${escapeHTML(course.category)}</span>
                                                        <span class="text-xs font-bold text-cyber-amber">${pct === 100 ? 'COMPLETED' : `${doneCount}/${totalCount} LABS`}</span>
                                                    </div>
                                                    <h3 class="text-base font-bold text-white mb-2">${escapeHTML(course.title)}</h3>
                                                    <p class="text-xs text-emerald-300/80 leading-relaxed mb-4">${escapeHTML(course.description)}</p>
                                                </div>

                                                <div class="space-y-3 pt-3 border-t border-cyber-border">
                                                    <div>
                                                        <div class="flex justify-between text-[10px] text-emerald-400 mb-1">
                                                            <span>SYNC PROGRESS</span>
                                                            <span>${pct}%</span>
                                                        </div>
                                                        <div class="w-full bg-cyber-black h-1.5 rounded-full overflow-hidden border border-cyber-border">
                                                            <div class="bg-cyber-green h-full" style="width: ${pct}%"></div>
                                                        </div>
                                                    </div>
                                                    <button onclick="launchCourseViewer('${course.id}', 0)" class="w-full py-2.5 rounded bg-cyber-green/20 border border-cyber-green text-cyber-green text-xs font-bold hover:bg-cyber-green hover:text-black transition shadow-neon-green flex items-center justify-center gap-2">
                                                        <i class="fa-solid fa-play"></i> ${pct === 100 ? 'REVIEW LAB TERMINAL' : 'LAUNCH INTERACTIVE LAB'}
                                                    </button>
                                                </div>
                                            </div>
                                        `;
                                    }).join('')}
                                </div>
                            `}
                        </div>
                    ` : ''}

                    <!-- TAB 2: FULL MODULE CATALOG -->
                    ${state.studentView === 'catalog' ? `
                        <div class="space-y-4">
                            <h2 class="text-sm font-bold text-cyber-cyan tracking-wider"><i class="fa-solid fa-database mr-2"></i>AVAILABLE CYBER-OPERATIONS CATALOG</h2>
                            <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
                                ${state.courses.map(course => {
                                    const isEnrolled = student.enrolledCourses.includes(course.id);
                                    const diffColors = {
                                        'Beginner': 'text-cyber-green border-cyber-green/40 bg-cyber-green/10',
                                        'Intermediate': 'text-cyber-amber border-cyber-amber/40 bg-cyber-amber/10',
                                        'Elite': 'text-cyber-red border-cyber-red/40 bg-cyber-red/10'
                                    };
                                    return `
                                        <div class="cyber-card rounded-lg p-5 flex flex-col justify-between">
                                            <div>
                                                <div class="flex flex-wrap items-center justify-between gap-2 mb-2.5">
                                                    <span class="text-[10px] px-2 py-0.5 rounded bg-cyber-cyan/10 border border-cyber-cyan/40 text-cyber-cyan font-bold">${escapeHTML(course.category)}</span>
                                                    <div class="flex items-center gap-2">
                                                        <span class="text-[10px] px-2 py-0.5 rounded border ${diffColors[course.difficulty] || diffColors.Beginner} font-bold">${escapeHTML(course.difficulty).toUpperCase()}</span>
                                                        <span class="text-xs font-bold text-cyber-amber">+${course.xpReward} XP</span>
                                                    </div>
                                                </div>
                                                <h3 class="text-base font-bold text-white mb-2">${escapeHTML(course.title)}</h3>
                                                <p class="text-xs text-emerald-300/80 leading-relaxed mb-4">${escapeHTML(course.description)}</p>
                                            </div>

                                            <div class="pt-3 border-t border-cyber-border flex items-center justify-between gap-3">
                                                <span class="text-xs text-emerald-400"><i class="fa-solid fa-terminal mr-1 text-cyber-cyan"></i>${course.lessons.length} Lab Stages</span>
                                                ${isEnrolled ? `
                                                    <button onclick="launchCourseViewer('${course.id}', 0)" class="px-4 py-2 rounded bg-cyber-green/20 border border-cyber-green text-cyber-green text-xs font-bold hover:bg-cyber-green hover:text-black transition">
                                                        OPEN LAB &gt;&gt;
                                                    </button>
                                                ` : `
                                                    <button onclick="enrollInCourse('${course.id}')" class="px-4 py-2 rounded bg-cyber-cyan/20 border border-cyber-cyan text-cyber-cyan text-xs font-bold hover:bg-cyber-cyan hover:text-black transition shadow-neon-cyan">
                                                        INITIALIZE ENROLLMENT
                                                    </button>
                                                `}
                                            </div>
                                        </div>
                                    `;
                                }).join('')}
                            </div>
                        </div>
                    ` : ''}
                </div>
            `;
        }

        function renderCourseLabViewer(student, courseId, lessonIndex) {
            const course = state.courses.find(c => c.id === courseId);
            if (!course) {
                state.studentView = 'dashboard';
                return renderStudentPortal();
            }

            const safeIdx = Math.max(0, Math.min(lessonIndex, course.lessons.length - 1));
            const lesson = course.lessons[safeIdx];
            const isLessonCompleted = student.completedLessons.includes(lesson.id);

            return `
                <div class="flex-1 flex flex-col lg:flex-row">
                    <!-- Left Lesson Syllabus Sidebar -->
                    <aside class="lg:w-80 border-b lg:border-b-0 lg:border-r border-cyber-border bg-cyber-dark/95 p-4 flex flex-col justify-between">
                        <div class="space-y-4">
                            <button onclick="setStudentView('dashboard')" class="text-xs text-cyber-cyan hover:underline flex items-center gap-1.5 font-bold">
                                <i class="fa-solid fa-arrow-left"></i> RETURN TO COMMAND DECK
                            </button>

                            <div class="p-3 rounded border border-cyber-border bg-cyber-black/60">
                                <div class="text-[10px] text-cyber-cyan font-bold">${escapeHTML(course.category)}</div>
                                <h2 class="text-sm font-bold text-white mt-0.5">${escapeHTML(course.title)}</h2>
                            </div>

                            <div class="space-y-1.5">
                                <div class="text-[10px] text-emerald-500 font-bold tracking-wider px-1">LAB STAGES</div>
                                ${course.lessons.map((les, idx) => {
                                    const done = student.completedLessons.includes(les.id);
                                    const active = idx === safeIdx;
                                    return `
                                        <button onclick="launchCourseViewer('${course.id}', ${idx})" class="w-full text-left p-2.5 rounded border text-xs transition flex items-start gap-2.5 ${active ? 'bg-cyber-green/15 border-cyber-green text-white shadow-neon-green' : 'bg-cyber-black/40 border-cyber-border/60 text-emerald-300 hover:border-cyber-green/50'}">
                                            <i class="fa-solid ${done ? 'fa-circle-check text-cyber-green' : 'fa-circle text-emerald-700'} mt-0.5"></i>
                                            <div class="flex-1">
                                                <div class="font-bold leading-snug">${escapeHTML(les.title)}</div>
                                                <div class="text-[10px] text-emerald-500 mt-0.5">${escapeHTML(les.duration)}</div>
                                            </div>
                                        </button>
                                    `;
                                }).join('')}
                            </div>
                        </div>

                        <div class="hidden lg:block pt-4 border-t border-cyber-border text-[10px] text-emerald-500">
                            STATUS: <span class="text-cyber-green">SANDBOX SHELL READY</span>
                        </div>
                    </aside>

                    <!-- Right Lesson Briefing & Interactive Terminal Challenge -->
                    <section class="flex-1 p-4 sm:p-6 lg:p-8 max-w-4xl space-y-6 overflow-y-auto">
                        <div class="flex flex-wrap items-center justify-between gap-3 border-b border-cyber-border pb-4">
                            <div>
                                <span class="text-xs text-cyber-cyan font-bold">STAGE ${safeIdx + 1} OF ${course.lessons.length}</span>
                                <h1 class="text-xl sm:text-2xl font-display font-bold text-white mt-0.5">${escapeHTML(lesson.title)}</h1>
                            </div>
                            <button onclick="toggleLessonManualComplete('${lesson.id}')" class="px-3 py-1.5 rounded border text-xs font-bold transition flex items-center gap-1.5 ${isLessonCompleted ? 'border-cyber-green bg-cyber-green/20 text-cyber-green' : 'border-cyber-border bg-cyber-black text-emerald-400 hover:border-cyber-green'}">
                                <i class="fa-solid ${isLessonCompleted ? 'fa-check-double' : 'fa-check'}"></i>
                                ${isLessonCompleted ? 'CLEARED' : 'MARK COMPLETE'}
                            </button>
                        </div>

                        <!-- Briefing Content -->
                        <div class="cyber-card rounded-lg p-5 space-y-4">
                            <div class="text-xs font-bold text-cyber-green tracking-wider"><i class="fa-solid fa-file-lines mr-1.5"></i>INTEL BRIEFING</div>
                            <p class="text-xs sm:text-sm text-emerald-100 leading-relaxed">${escapeHTML(lesson.content)}</p>

                            <!-- Code / Payload Block -->
                            <div class="bg-cyber-black border border-cyber-border rounded-lg overflow-hidden">
                                <div class="flex items-center justify-between px-3 py-1.5 bg-cyber-panel border-b border-cyber-border text-[11px]">
                                    <span class="text-cyber-cyan font-bold">EXPLOIT / COMMAND REFERENCE</span>
                                    <button onclick="copyTextToClipboard(\`${escapeHTML(lesson.codeSnippet).replace(/`/g, '\\`')}\`, this)" class="text-emerald-400 hover:text-cyber-green transition flex items-center gap-1">
                                        <i class="fa-regular fa-copy"></i> COPY
                                    </button>
                                </div>
                                <pre class="p-3.5 text-xs text-cyber-green overflow-x-auto font-mono leading-relaxed">${escapeHTML(lesson.codeSnippet)}</pre>
                            </div>
                        </div>

                        <!-- Interactive Terminal Challenge Sandbox -->
                        <div class="cyber-card rounded-lg p-5 border-cyber-cyan/50 shadow-neon-cyan space-y-3">
                            <div class="flex items-center justify-between">
                                <div class="text-xs font-bold text-cyber-cyan tracking-wider">
                                    <i class="fa-solid fa-terminal mr-1.5"></i>INTERACTIVE LAB TERMINAL CHALLENGE
                                </div>
                                ${isLessonCompleted ? '<span class="text-[11px] font-bold text-cyber-green">[FLAG CAPTURED]</span>' : '<span class="text-[11px] text-cyber-amber">[AWAITING PAYLOAD]</span>'}
                            </div>

                            <p class="text-xs text-emerald-200">${escapeHTML(lesson.challengePrompt)}</p>

                            <div class="bg-cyber-black border border-cyber-border rounded p-3.5 font-mono text-xs space-y-2">
                                <div class="text-emerald-500">netrunner-sandbox@kali:~$ <span class="text-emerald-300">Execute required command to verify lab completion.</span></div>
                                
                                <form onsubmit="verifyLabChallenge(event, '${course.id}', '${lesson.id}')" class="flex flex-col sm:flex-row gap-2 pt-1">
                                    <div class="flex-1 flex items-center bg-cyber-dark border border-cyber-green/50 rounded px-3 py-2">
                                        <span class="text-cyber-green font-bold mr-2">$</span>
                                        <input type="text" id="lab-terminal-input" autocomplete="off" placeholder="Enter command or flag answer..." class="w-full bg-transparent text-cyber-green focus:outline-none">
                                    </div>
                                    <button type="submit" class="px-4 py-2 rounded bg-cyber-cyan/20 border border-cyber-cyan text-cyber-cyan font-bold hover:bg-cyber-cyan hover:text-black transition">
                                        EXECUTE
                                    </button>
                                </form>

                                <div id="lab-terminal-output" class="text-xs"></div>
                            </div>
                        </div>

                        <!-- Bottom Navigation Buttons -->
                        <div class="flex items-center justify-between pt-2">
                            <button ${safeIdx === 0 ? 'disabled' : ''} onclick="launchCourseViewer('${course.id}', ${safeIdx - 1})" class="px-4 py-2 rounded border border-cyber-border text-xs font-bold ${safeIdx === 0 ? 'opacity-40 cursor-not-allowed' : 'hover:border-cyber-green text-cyber-green'}">
                                &lt;&lt; PREV STAGE
                            </button>
                            ${safeIdx < course.lessons.length - 1 ? `
                                <button onclick="launchCourseViewer('${course.id}', ${safeIdx + 1})" class="px-4 py-2 rounded bg-cyber-green/20 border border-cyber-green text-cyber-green text-xs font-bold hover:bg-cyber-green hover:text-black transition">
                                    NEXT STAGE &gt;&gt;
                                </button>
                            ` : `
                                <button onclick="setStudentView('dashboard')" class="px-4 py-2 rounded bg-cyber-cyan/20 border border-cyber-cyan text-cyber-cyan text-xs font-bold hover:bg-cyber-cyan hover:text-black transition">
                                    FINISH &amp; RETURN TO DECK
                                </button>
                            `}
                        </div>
                    </section>
                </div>
            `;
        }

        /**
         * ============================================================================
         * 10. MAIN RENDER ORCHESTRATOR & INITIALIZATION
         * ============================================================================
         */
        function renderApp() {
            renderHeaderControls();
            const root = document.getElementById('app-root');

            if (!state.session) {
                root.innerHTML = renderAuthPortal();
            } else if (state.session.role === 'admin') {
                root.innerHTML = renderAdminConsole();
            } else {
                root.innerHTML = renderStudentPortal();
            }
        }

        function updateLiveClock() {
            const el = document.getElementById('live-clock');
            if (el) {
                const now = new Date();
                el.textContent = now.toISOString().split('T')[1].split('.')[0] + ' UTC';
            }
        }

        window.onload = function () {
            resizeMatrixCanvas();
            drawMatrix();
            loadState();
            renderApp();
            updateLiveClock();
            setInterval(updateLiveClock, 1000);
        };
    </script>
</body>
</html>
