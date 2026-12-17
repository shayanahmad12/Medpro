<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MedPrep Pro | MBBS MCQs & Exam Preparation</title>
    <!-- FontAwesome 6 CDN -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <!-- Google Fonts: Inter & Plus Jakarta Sans -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap" rel="stylesheet">
    <style>
        /* CSS Variables - Light Mode Default */
        :root {
            --bg-main: #F8FAFC;
            --bg-card: #FFFFFF;
            --bg-hover: #F1F5F9;
            --bg-glass: rgba(248, 250, 252, 0.85);
            --text-primary: #0F172A;
            --text-secondary: #475569;
            --text-muted: #64748B;
            --border-color: #E2E8F0;

            /* Accent Colors */
            --primary: #0284C7;
            --primary-hover: #0369A1;
            --primary-soft: rgba(2, 132, 199, 0.1);
            --success: #10B981;
            --success-soft: rgba(16, 185, 129, 0.12);
            --error: #EF4444;
            --error-soft: rgba(239, 68, 68, 0.12);
            --warning: #F59E0B;
            --warning-soft: rgba(245, 158, 11, 0.12);

            --shadow-sm: 0 1px 3px rgba(15, 23, 42, 0.06);
            --shadow-md: 0 4px 12px rgba(15, 23, 42, 0.08);
            --shadow-lg: 0 12px 28px rgba(15, 23, 42, 0.12);
            --radius-sm: 8px;
            --radius-md: 12px;
            --radius-lg: 16px;
            --transition: all 0.25s cubic-bezier(0.4, 0, 0.2, 1);
        }

        /* Dark Mode Variables */
        [data-theme="dark"] {
            --bg-main: #0B1120;
            --bg-card: #1E293B;
            --bg-hover: #334155;
            --bg-glass: rgba(11, 17, 32, 0.85);
            --text-primary: #F8FAFC;
            --text-secondary: #CBD5E1;
            --text-muted: #94A3B8;
            --border-color: #334155;
            --primary-soft: rgba(2, 132, 199, 0.2);
            --shadow-sm: 0 1px 3px rgba(0, 0, 0, 0.3);
            --shadow-md: 0 4px 12px rgba(0, 0, 0, 0.4);
            --shadow-lg: 0 12px 28px rgba(0, 0, 0, 0.5);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: var(--bg-main);
            color: var(--text-primary);
            line-height: 1.6;
            transition: background-color 0.3s ease, color 0.3s ease;
            min-height: 100vh;
            padding-top: 72px;
        }

        h1, h2, h3, h4 {
            font-family: 'Plus Jakarta Sans', sans-serif;
            font-weight: 700;
            line-height: 1.25;
        }

        button, input, select {
            font-family: inherit;
        }

        .container {
            width: 92%;
            max-width: 1280px;
            margin: 0 auto;
            padding: 1.5rem 0 3rem;
        }

        .hidden { display: none !important; }

        /* Navbar */
        .navbar {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 72px;
            background: var(--bg-glass);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border-bottom: 1px solid var(--border-color);
            z-index: 1000;
            display: flex;
            align-items: center;
        }

        .nav-inner {
            width: 92%;
            max-width: 1280px;
            margin: 0 auto;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 1.5rem;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 0.65rem;
            font-family: 'Plus Jakarta Sans', sans-serif;
            font-size: 1.35rem;
            font-weight: 800;
            color: var(--primary);
            cursor: pointer;
            text-decoration: none;
        }

        .logo i { font-size: 1.6rem; }
        .logo span { color: var(--text-primary); }

        .search-bar {
            flex: 1;
            max-width: 420px;
            position: relative;
        }

        .search-bar i {
            position: absolute;
            left: 14px;
            top: 50%;
            transform: translateY(-50%);
            color: var(--text-muted);
        }

        .search-bar input {
            width: 100%;
            padding: 0.65rem 1rem 0.65rem 2.5rem;
            border-radius: 50px;
            border: 1px solid var(--border-color);
            background: var(--bg-card);
            color: var(--text-primary);
            font-size: 0.92rem;
            transition: var(--transition);
        }

        .search-bar input:focus {
            outline: none;
            border-color: var(--primary);
            box-shadow: 0 0 0 3px var(--primary-soft);
        }

        .nav-actions {
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .icon-btn {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            border: 1px solid var(--border-color);
            background: var(--bg-card);
            color: var(--text-primary);
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: var(--transition);
            font-size: 1rem;
        }

        .icon-btn:hover {
            border-color: var(--primary);
            color: var(--primary);
        }

        .hamburger { display: none; }

        /* Buttons */
        .btn {
            padding: 0.7rem 1.35rem;
            border-radius: var(--radius-sm);
            font-weight: 600;
            font-size: 0.95rem;
            border: none;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 0.5rem;
            transition: var(--transition);
        }

        .btn-primary {
            background: var(--primary);
            color: #fff;
        }
        .btn-primary:hover {
            background: var(--primary-hover);
            transform: translateY(-1px);
            box-shadow: var(--shadow-md);
        }

        .btn-outline {
            background: var(--bg-card);
            color: var(--text-primary);
            border: 1px solid var(--border-color);
        }
        .btn-outline:hover {
            border-color: var(--primary);
            color: var(--primary);
            background: var(--primary-soft);
        }

        .btn-warning {
            background: var(--warning-soft);
            color: var(--warning);
            border: 1px solid rgba(245, 158, 11, 0.3);
        }
        .btn-warning:hover { background: var(--warning); color: #fff; }

        .btn-sm { padding: 0.45rem 0.9rem; font-size: 0.85rem; }

        /* Hero / Dashboard */
        .hero-header {
            display: flex;
            justify-content: space-between;
            align-items: flex-end;
            flex-wrap: wrap;
            gap: 1.5rem;
            margin-bottom: 1.75rem;
        }

        .hero-header h1 { font-size: 2rem; margin-bottom: 0.35rem; }
        .hero-header p { color: var(--text-secondary); }

        .quick-actions {
            display: flex;
            flex-wrap: wrap;
            gap: 0.75rem;
        }

        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 1.25rem;
            margin-bottom: 2.5rem;
        }

        .stat-card {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: var(--radius-md);
            padding: 1.25rem 1.5rem;
            display: flex;
            align-items: center;
            gap: 1rem;
            box-shadow: var(--shadow-sm);
            transition: var(--transition);
        }

        .stat-card:hover { transform: translateY(-2px); box-shadow: var(--shadow-md); }

        .stat-icon {
            width: 50px;
            height: 50px;
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.4rem;
        }

        .stat-icon.blue { background: var(--primary-soft); color: var(--primary); }
        .stat-icon.green { background: var(--success-soft); color: var(--success); }
        .stat-icon.amber { background: var(--warning-soft); color: var(--warning); }
        .stat-icon.red { background: var(--error-soft); color: var(--error); }

        .stat-info h3 { font-size: 1.65rem; }
        .stat-info p { font-size: 0.85rem; color: var(--text-muted); font-weight: 500; }

        /* Subject Grid */
        .section-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1.25rem;
            flex-wrap: wrap;
            gap: 1rem;
        }

        .subject-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(270px, 1fr));
            gap: 1.25rem;
        }

        .subject-card {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: var(--radius-md);
            padding: 1.4rem;
            cursor: pointer;
            transition: var(--transition);
            box-shadow: var(--shadow-sm);
            display: flex;
            flex-direction: column;
            gap: 0.9rem;
        }

        .subject-card:hover {
            border-color: var(--primary);
            transform: translateY(-4px);
            box-shadow: var(--shadow-md);
        }

        .subject-top {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
        }

        .subject-icon {
            width: 44px;
            height: 44px;
            border-radius: 10px;
            background: var(--primary-soft);
            color: var(--primary);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.2rem;
        }

        .year-badge {
            font-size: 0.72rem;
            font-weight: 700;
            text-transform: uppercase;
            padding: 0.25rem 0.6rem;
            border-radius: 50px;
            background: var(--bg-hover);
            color: var(--text-secondary);
        }

        .subject-card h3 { font-size: 1.15rem; }
        .subject-meta { font-size: 0.85rem; color: var(--text-muted); }

        .progress-track {
            width: 100%;
            height: 7px;
            background: var(--bg-hover);
            border-radius: 50px;
            overflow: hidden;
        }

        .progress-fill {
            height: 100%;
            background: var(--primary);
            border-radius: 50px;
            transition: width 0.5s ease;
        }

        /* Modal */
        .modal-overlay {
            position: fixed;
            inset: 0;
            background: rgba(15, 23, 42, 0.6);
            backdrop-filter: blur(4px);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 2000;
            padding: 1rem;
        }

        .modal-box {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: var(--radius-lg);
            width: 100%;
            max-width: 480px;
            padding: 1.75rem;
            box-shadow: var(--shadow-lg);
            animation: modalPop 0.2s ease;
        }

        @keyframes modalPop {
            from { opacity: 0; transform: scale(0.95); }
            to { opacity: 1; transform: scale(1); }
        }

        .modal-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1.25rem;
        }

        .form-group { margin-bottom: 1.2rem; }
        .form-group label {
            display: block;
            font-size: 0.88rem;
            font-weight: 600;
            margin-bottom: 0.45rem;
            color: var(--text-secondary);
        }

        .form-group select {
            width: 100%;
            padding: 0.7rem;
            border-radius: var(--radius-sm);
            border: 1px solid var(--border-color);
            background: var(--bg-main);
            color: var(--text-primary);
            font-size: 0.95rem;
        }

        .mode-selector {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 0.75rem;
        }

        .mode-option {
            border: 2px solid var(--border-color);
            border-radius: var(--radius-sm);
            padding: 0.85rem;
            cursor: pointer;
            text-align: center;
            transition: var(--transition);
        }

        .mode-option.active {
            border-color: var(--primary);
            background: var(--primary-soft);
        }

        .mode-option i { font-size: 1.25rem; color: var(--primary); margin-bottom: 0.3rem; display: block; }
        .mode-option strong { display: block; font-size: 0.92rem; }
        .mode-option small { color: var(--text-muted); font-size: 0.75rem; }

        /* Quiz Engine Layout */
        .quiz-layout {
            display: grid;
            grid-template-columns: 1fr 280px;
            gap: 1.5rem;
            align-items: start;
        }

        .quiz-topbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 1rem;
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            padding: 1rem 1.25rem;
            border-radius: var(--radius-md);
            margin-bottom: 1.25rem;
        }

        .timer-pill {
            display: inline-flex;
            align-items: center;
            gap: 0.45rem;
            padding: 0.4rem 0.85rem;
            border-radius: 50px;
            background: var(--bg-hover);
            font-weight: 700;
            font-variant-numeric: tabular-nums;
            color: var(--primary);
        }

        .timer-pill.urgent { background: var(--error-soft); color: var(--error); }

        .question-card {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: var(--radius-lg);
            padding: 1.75rem;
            box-shadow: var(--shadow-sm);
        }

        .q-meta {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 0.75rem;
            margin-bottom: 1.25rem;
            padding-bottom: 1rem;
            border-bottom: 1px solid var(--border-color);
        }

        .badges { display: flex; gap: 0.5rem; flex-wrap: wrap; }

        .badge {
            font-size: 0.75rem;
            font-weight: 700;
            padding: 0.25rem 0.7rem;
            border-radius: 50px;
        }
        .badge-subject { background: var(--primary-soft); color: var(--primary); }
        .badge-easy { background: var(--success-soft); color: var(--success); }
        .badge-medium { background: var(--warning-soft); color: var(--warning); }
        .badge-hard { background: var(--error-soft); color: var(--error); }

        .q-stem {
            font-size: 1.08rem;
            line-height: 1.7;
            margin-bottom: 1.5rem;
            color: var(--text-primary);
        }

        .q-image-placeholder {
            background: var(--bg-main);
            border: 2px dashed var(--border-color);
            border-radius: var(--radius-md);
            padding: 1.5rem;
            text-align: center;
            color: var(--text-muted);
            margin-bottom: 1.5rem;
        }
        .q-image-placeholder i { font-size: 2rem; color: var(--primary); margin-bottom: 0.4rem; }

        .options-list {
            display: flex;
            flex-direction: column;
            gap: 0.85rem;
        }

        .option-row {
            display: flex;
            align-items: stretch;
            gap: 0.5rem;
        }

        .option-btn {
            flex: 1;
            display: flex;
            align-items: center;
            gap: 0.9rem;
            text-align: left;
            padding: 0.95rem 1.15rem;
            border-radius: var(--radius-sm);
            border: 1.5px solid var(--border-color);
            background: var(--bg-main);
            color: var(--text-primary);
            cursor: pointer;
            transition: var(--transition);
            font-size: 0.98rem;
        }

        .option-btn:hover:not(:disabled) {
            border-color: var(--primary);
            background: var(--primary-soft);
        }

        .option-letter {
            width: 30px;
            height: 30px;
            border-radius: 6px;
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
            font-size: 0.85rem;
            flex-shrink: 0;
        }

        .option-btn.selected {
            border-color: var(--primary);
            background: var(--primary-soft);
        }
        .option-btn.selected .option-letter {
            background: var(--primary);
            color: #fff;
            border-color: var(--primary);
        }

        .option-btn.correct {
            border-color: var(--success) !important;
            background: var(--success-soft) !important;
        }
        .option-btn.correct .option-letter {
            background: var(--success);
            color: #fff;
            border-color: var(--success);
        }

        .option-btn.incorrect {
            border-color: var(--error) !important;
            background: var(--error-soft) !important;
        }
        .option-btn.incorrect .option-letter {
            background: var(--error);
            color: #fff;
            border-color: var(--error);
        }

        .option-btn.eliminated {
            opacity: 0.45;
            text-decoration: line-through;
        }

        .strike-btn {
            width: 40px;
            border-radius: var(--radius-sm);
            border: 1px solid var(--border-color);
            background: var(--bg-card);
            color: var(--text-muted);
            cursor: pointer;
            transition: var(--transition);
        }
        .strike-btn:hover { color: var(--error); border-color: var(--error); }

        /* Explanation Box */
        .explanation-box {
            margin-top: 1.5rem;
            padding: 1.25rem;
            border-radius: var(--radius-md);
            background: var(--bg-main);
            border-left: 4px solid var(--primary);
            animation: fadeIn 0.3s ease;
        }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(6px); } to { opacity: 1; transform: translateY(0); } }

        .explanation-box h4 {
            color: var(--primary);
            margin-bottom: 0.5rem;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }
        .explanation-box p { font-size: 0.94rem; color: var(--text-secondary); line-height: 1.65; }

        .quiz-footer {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-top: 1.75rem;
            padding-top: 1.25rem;
            border-top: 1px solid var(--border-color);
            flex-wrap: wrap;
            gap: 0.75rem;
        }

        /* Palette Sidebar */
        .palette-card {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: var(--radius-lg);
            padding: 1.25rem;
            position: sticky;
            top: 90px;
        }

        .palette-grid {
            display: grid;
            grid-template-columns: repeat(5, 1fr);
            gap: 0.5rem;
            margin: 1rem 0;
        }

        .palette-num {
            aspect-ratio: 1;
            border-radius: 6px;
            border: 1px solid var(--border-color);
            background: var(--bg-main);
            color: var(--text-primary);
            font-weight: 600;
            font-size: 0.85rem;
            cursor: pointer;
            position: relative;
            transition: var(--transition);
        }
        .palette-num.current { border: 2px solid var(--primary); }
        .palette-num.answered { background: var(--primary); color: #fff; border-color: var(--primary); }
        .palette-num.correct { background: var(--success); color: #fff; border-color: var(--success); }
        .palette-num.incorrect { background: var(--error); color: #fff; border-color: var(--error); }
        .palette-num.flagged::after {
            content: '';
            position: absolute;
            top: 2px;
            right: 2px;
            width: 7px;
            height: 7px;
            border-radius: 50%;
            background: var(--warning);
        }

        .legend { font-size: 0.78rem; color: var(--text-muted); display: flex; flex-direction: column; gap: 0.35rem; }
        .legend span { display: flex; align-items: center; gap: 0.45rem; }
        .dot { width: 10px; height: 10px; border-radius: 3px; display: inline-block; }

        /* Results Screen */
        .results-card {
            background: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: var(--radius-lg);
            padding: 2.25rem;
            max-width: 820px;
            margin: 0 auto;
            box-shadow: var(--shadow-md);
        }

        .score-circle-wrap {
            display: flex;
            flex-direction: column;
            align-items: center;
            text-align: center;
            margin-bottom: 2rem;
        }

        .score-circle {
            width: 150px;
            height: 150px;
            border-radius: 50%;
            background: conic-gradient(var(--primary) calc(var(--pct) * 1%), var(--bg-hover) 0);
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 1rem;
        }

        .score-inner {
            width: 122px;
            height: 122px;
            border-radius: 50%;
            background: var(--bg-card);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
        }

        .score-inner strong { font-size: 2rem; font-family: 'Plus Jakarta Sans', sans-serif; }
        .score-inner small { color: var(--text-muted); font-size: 0.8rem; }

        .result-breakdown {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 1rem;
            margin-bottom: 2rem;
        }

        .rb-box {
            padding: 1rem;
            border-radius: var(--radius-md);
            text-align: center;
            border: 1px solid var(--border-color);
        }
        .rb-box h3 { font-size: 1.5rem; }
        .rb-box.green { background: var(--success-soft); color: var(--success); border-color: rgba(16,185,129,0.25); }
        .rb-box.red { background: var(--error-soft); color: var(--error); border-color: rgba(239,68,68,0.25); }
        .rb-box.gray { background: var(--bg-hover); color: var(--text-secondary); }

        .subject-breakdown-list { display: flex; flex-direction: column; gap: 0.9rem; margin: 1rem 0 2rem; }
        .sb-row { display: flex; flex-direction: column; gap: 0.35rem; }
        .sb-head { display: flex; justify-content: space-between; font-size: 0.9rem; font-weight: 600; }

        /* Responsive */
        @media (max-width: 920px) {
            .quiz-layout { grid-template-columns: 1fr; }
            .palette-card { position: static; }
        }

        @media (max-width: 768px) {
            .search-bar { display: none; }
            .hamburger { display: flex; }
            .mobile-menu {
                position: fixed;
                top: 72px;
                left: 0;
                width: 100%;
                background: var(--bg-card);
                border-bottom: 1px solid var(--border-color);
                padding: 1rem;
                z-index: 999;
                box-shadow: var(--shadow-md);
            }
            .mobile-menu .search-bar { display: block; max-width: 100%; margin-bottom: 0.75rem; }
            .result-breakdown { grid-template-columns: 1fr; }
        }
    </style>
</head>
<body>

    <!-- Navbar -->
    <nav class="navbar">
        <div class="nav-inner">
            <div class="logo" onclick="showView('dashboard')">
                <i class="fa-solid fa-stethoscope"></i>
                <span>MedPrep <strong>Pro</strong></span>
            </div>

            <div class="search-bar">
                <i class="fa-solid fa-magnifying-glass"></i>
                <input type="text" id="subjectSearch" placeholder="Search MBBS subjects or modules...">
            </div>

            <div class="nav-actions">
                <button class="icon-btn" id="themeToggle" title="Toggle Light/Dark Mode">
                    <i class="fa-solid fa-moon"></i>
                </button>
                <button class="icon-btn hamburger" id="hamburgerBtn" title="Menu">
                    <i class="fa-solid fa-bars"></i>
                </button>
            </div>
        </div>
    </nav>

    <!-- Mobile Dropdown Menu -->
    <div class="mobile-menu hidden" id="mobileMenu">
        <div class="search-bar">
            <i class="fa-solid fa-magnifying-glass"></i>
            <input type="text" id="mobileSearch" placeholder="Search MBBS subjects...">
        </div>
        <div style="display:flex; gap:0.5rem; flex-wrap:wrap;">
            <button class="btn btn-primary btn-sm" onclick="openConfigModal('ALL'); toggleMobileMenu()">Random Quiz</button>
            <button class="btn btn-warning btn-sm" onclick="startBookmarksQuiz(); toggleMobileMenu()">Bookmarks</button>
        </div>
    </div>

    <!-- Main Content Container -->
    <main class="container">

        <!-- VIEW 1: DASHBOARD -->
        <section id="dashboardView">
            <div class="hero-header">
                <div>
                    <h1>MBBS Exam Preparation</h1>
                    <p>Master high-yield clinical vignettes, track your accuracy, and ace your professional exams.</p>
                </div>
                <div class="quick-actions">
                    <button class="btn btn-primary" onclick="openConfigModal('ALL')">
                        <i class="fa-solid fa-shuffle"></i> Start Random Quiz
                    </button>
                    <button class="btn btn-outline hidden" id="continueSessionBtn" onclick="continueLastSession()">
                        <i class="fa-solid fa-play"></i> Continue Last Session
                    </button>
                    <button class="btn btn-warning" onclick="startBookmarksQuiz()">
                        <i class="fa-solid fa-bookmark"></i> Review Bookmarks
                    </button>
                </div>
            </div>

            <!-- Stats Overview -->
            <div class="stats-grid">
                <div class="stat-card">
                    <div class="stat-icon blue"><i class="fa-solid fa-list-check"></i></div>
                    <div class="stat-info">
                        <h3 id="statAttempted">0</h3>
                        <p>Total MCQs Attempted</p>
                    </div>
                </div>
                <div class="stat-card">
                    <div class="stat-icon green"><i class="fa-solid fa-bullseye"></i></div>
                    <div class="stat-info">
                        <h3 id="statAccuracy">0%</h3>
                        <p>Overall Accuracy</p>
                    </div>
                </div>
                <div class="stat-card">
                    <div class="stat-icon amber"><i class="fa-solid fa-fire"></i></div>
                    <div class="stat-info">
                        <h3 id="statStreak">1 Day</h3>
                        <p>Current Study Streak</p>
                    </div>
                </div>
                <div class="stat-card">
                    <div class="stat-icon red"><i class="fa-solid fa-bookmark"></i></div>
                    <div class="stat-info">
                        <h3 id="statBookmarks">0</h3>
                        <p>Bookmarked Questions</p>
                    </div>
                </div>
            </div>

            <!-- Subject Grid -->
            <div class="section-header">
                <h2><i class="fa-solid fa-layer-group" style="color:var(--primary)"></i> Subjects & Modules</h2>
                <span style="font-size:0.88rem; color:var(--text-muted);" id="subjectCountLabel">12 Subjects Available</span>
            </div>
            <div class="subject-grid" id="subjectGrid"></div>
        </section>

        <!-- VIEW 2: QUIZ ENGINE -->
        <section id="quizView" class="hidden">
            <div class="quiz-topbar">
                <div style="display:flex; align-items:center; gap:0.75rem;">
                    <button class="btn btn-outline btn-sm" onclick="confirmExitQuiz()">
                        <i class="fa-solid fa-arrow-left"></i> Dashboard
                    </button>
                    <strong id="quizModeLabel">Tutor Mode</strong>
                </div>
                <div style="display:flex; align-items:center; gap:0.75rem;">
                    <span class="timer-pill hidden" id="timerPill"><i class="fa-regular fa-clock"></i> <span id="timerText">00:00</span></span>
                    <button class="btn btn-primary btn-sm" onclick="finishQuiz()">Finish Quiz</button>
                </div>
            </div>

            <div class="quiz-layout">
                <!-- Question Card -->
                <div class="question-card">
                    <div class="q-meta">
                        <div class="badges">
                            <span class="badge badge-subject" id="qSubjectBadge">Subject</span>
                            <span class="badge badge-medium" id="qDifficultyBadge">Medium</span>
                            <span style="font-weight:700; font-size:0.85rem; color:var(--text-muted);" id="qProgressText">Question 1 of 10</span>
                        </div>
                        <button class="btn btn-outline btn-sm" id="bookmarkBtn" onclick="toggleBookmark()">
                            <i class="fa-regular fa-bookmark"></i> Bookmark
                        </button>
                    </div>

                    <div class="q-stem" id="qStem">Loading question...</div>

                    <div class="q-image-placeholder hidden" id="qImageBox">
                        <i class="fa-solid fa-x-ray"></i>
                        <p id="qImageCaption">Clinical / Radiology Slide Placeholder</p>
                    </div>

                    <div class="options-list" id="optionsList"></div>

                    <div class="explanation-box hidden" id="explanationBox">
                        <h4><i class="fa-solid fa-circle-info"></i> Clinical Explanation</h4>
                        <p id="explanationText"></p>
                    </div>

                    <div class="quiz-footer">
                        <button class="btn btn-outline" id="prevBtn" onclick="navigateQuestion(-1)">
                            <i class="fa-solid fa-chevron-left"></i> Previous
                        </button>
                        <small style="color:var(--text-muted);">Shortcuts: <strong>A–D</strong> to answer, <strong>Enter</strong> for Next</small>
                        <button class="btn btn-primary" id="nextBtn" onclick="navigateQuestion(1)">
                            Next <i class="fa-solid fa-chevron-right"></i>
                        </button>
                    </div>
                </div>

                <!-- Question Palette Sidebar -->
                <aside class="palette-card">
                    <h4>Question Palette</h4>
                    <div class="palette-grid" id="paletteGrid"></div>
                    <div class="legend">
                        <span><i class="dot" style="background:var(--primary)"></i> Answered</span>
                        <span><i class="dot" style="background:var(--success)"></i> Correct</span>
                        <span><i class="dot" style="background:var(--error)"></i> Incorrect</span>
                        <span><i class="dot" style="background:var(--warning)"></i> Bookmarked</span>
                    </div>
                </aside>
            </div>
        </section>

        <!-- VIEW 3: RESULTS SCREEN -->
        <section id="resultsView" class="hidden">
            <div class="results-card">
                <div class="score-circle-wrap">
                    <div class="score-circle" id="scoreCircle" style="--pct: 0;">
                        <div class="score-inner">
                            <strong id="scorePct">0%</strong>
                            <small>Final Score</small>
                        </div>
                    </div>
                    <h2 id="scoreHeading">Great Effort!</h2>
                    <p style="color:var(--text-muted);" id="scoreSubtext">Here is your detailed performance breakdown.</p>
                </div>

                <div class="result-breakdown">
                    <div class="rb-box green">
                        <h3 id="resCorrect">0</h3>
                        <small>Correct</small>
                    </div>
                    <div class="rb-box red">
                        <h3 id="resIncorrect">0</h3>
                        <small>Incorrect</small>
                    </div>
                    <div class="rb-box gray">
                        <h3 id="resSkipped">0</h3>
                        <small>Skipped</small>
                    </div>
                </div>

                <h3>Subject-wise Accuracy</h3>
                <div class="subject-breakdown-list" id="subjectBreakdown"></div>

                <div style="display:flex; justify-content:center; flex-wrap:wrap; gap:0.85rem;">
                    <button class="btn btn-warning hidden" id="reviewIncorrectBtn" onclick="reviewIncorrectOnly()">
                        <i class="fa-solid fa-rotate-left"></i> Review Incorrect Only
                    </button>
                    <button class="btn btn-primary" onclick="retakeQuiz()">
                        <i class="fa-solid fa-arrows-rotate"></i> Retake Quiz
                    </button>
                    <button class="btn btn-outline" onclick="showView('dashboard')">
                        <i class="fa-solid fa-house"></i> Return to Dashboard
                    </button>
                </div>
            </div>
        </section>

    </main>

    <!-- Quiz Configuration Modal -->
    <div class="modal-overlay hidden" id="configModal">
        <div class="modal-box">
            <div class="modal-header">
                <h3 id="modalTitle">Configure Quiz</h3>
                <button class="icon-btn" onclick="closeConfigModal()"><i class="fa-solid fa-xmark"></i></button>
            </div>

            <div class="form-group">
                <label>Quiz Mode</label>
                <div class="mode-selector">
                    <div class="mode-option active" data-mode="tutor" onclick="selectMode('tutor')">
                        <i class="fa-solid fa-book-open-reader"></i>
                        <strong>Tutor Mode</strong>
                        <small>Instant feedback</small>
                    </div>
                    <div class="mode-option" data-mode="exam" onclick="selectMode('exam')">
                        <i class="fa-solid fa-stopwatch"></i>
                        <strong>Exam Mode</strong>
                        <small>Timed, end results</small>
                    </div>
                </div>
            </div>

            <div class="form-group">
                <label for="configCount">Number of Questions</label>
                <select id="configCount">
                    <option value="5">5 Questions</option>
                    <option value="10" selected>10 Questions</option>
                    <option value="all">All Available</option>
                </select>
            </div>

            <div class="form-group">
                <label for="configDifficulty">Difficulty Filter</label>
                <select id="configDifficulty">
                    <option value="ALL">All Difficulties</option>
                    <option value="Easy">Easy</option>
