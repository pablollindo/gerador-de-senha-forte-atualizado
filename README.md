<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>PassGen · Gerador de Senhas Fortes</title>
    <style>
        /* ===== RESET & VARIABLES ===== */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --bg-primary: #f0f4ff;
            --bg-secondary: #ffffff;
            --bg-card: #ffffff;
            --bg-input: #f9fafb;
            --bg-hover: #f5f3ff;
            --text-primary: #1a1a2e;
            --text-secondary: #6b7280;
            --text-muted: #9ca3af;
            --border-color: rgba(108, 99, 255, 0.08);
            --shadow: 0 4px 20px rgba(0, 0, 0, 0.04);
            --shadow-hover: 0 12px 40px rgba(108, 99, 255, 0.08);
            --shadow-lg: 0 20px 60px rgba(0, 0, 0, 0.08);
            --accent: #6c63ff;
            --accent-hover: #5a52d5;
            --accent-light: #ede9fe;
            --accent-gradient: linear-gradient(135deg, #6c63ff, #7c6bff, #5a52d5);
            --success: #10b981;
            --danger: #ef4444;
            --warning: #f59e0b;
            --glass: rgba(255, 255, 255, 0.85);
            --gradient: linear-gradient(135deg, #6c63ff, #4a42b8);
            --radius: 16px;
            --transition: 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
        }

        [data-theme="dark"] {
            --bg-primary: #0f0f1a;
            --bg-secondary: #1a1a2e;
            --bg-card: #1e1e3a;
            --bg-input: #2a2a4a;
            --bg-hover: #2a2a4a;
            --text-primary: #f0f0f5;
            --text-secondary: #a0a0b8;
            --text-muted: #6b6b85;
            --border-color: rgba(108, 99, 255, 0.15);
            --shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
            --shadow-hover: 0 12px 40px rgba(108, 99, 255, 0.15);
            --shadow-lg: 0 20px 60px rgba(0, 0, 0, 0.4);
            --accent-light: #2a2a4a;
            --glass: rgba(26, 26, 46, 0.85);
        }

        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            background: var(--bg-primary);
            color: var(--text-primary);
            min-height: 100vh;
            transition: background var(--transition), color var(--transition);
        }

        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: var(--bg-primary);
        }
        ::-webkit-scrollbar-thumb {
            background: var(--accent);
            border-radius: 8px;
        }

        /* ===== HEADER ===== */
        .topbar {
            background: var(--glass);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            padding: 16px 32px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 16px;
            box-shadow: 0 2px 20px rgba(0, 0, 0, 0.04);
            position: sticky;
            top: 0;
            z-index: 999;
            border-bottom: 1px solid var(--border-color);
            transition: background var(--transition);
        }

        .logo {
            font-size: 24px;
            font-weight: 700;
            color: var(--text-primary);
            display: flex;
            align-items: center;
            gap: 8px;
            text-decoration: none;
        }

        .logo span {
            color: var(--accent);
        }

        .logo .version {
            font-size: 11px;
            font-weight: 500;
            color: var(--text-muted);
            background: var(--bg-input);
            padding: 2px 10px;
            border-radius: 20px;
            margin-left: 4px;
        }

        .topbar-right {
            display: flex;
            align-items: center;
            gap: 16px;
            flex-wrap: wrap;
        }

        .theme-toggle {
            background: var(--bg-input);
            border: 1px solid var(--border-color);
            border-radius: 30px;
            padding: 8px 16px;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 14px;
            font-weight: 500;
            color: var(--text-secondary);
            transition: all var(--transition);
            font-family: inherit;
        }

        .theme-toggle:hover {
            background: var(--bg-hover);
            border-color: var(--accent);
            color: var(--text-primary);
        }

        .dropdown {
            position: relative;
            display: inline-block;
        }

        .dropdown-btn {
            background: var(--accent);
            color: white;
            padding: 10px 22px;
            border: none;
            border-radius: 14px;
            font-size: 15px;
            font-weight: 600;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 10px;
            transition: all var(--transition);
            font-family: inherit;
            box-shadow: 0 4px 16px rgba(108, 99, 255, 0.25);
        }

        .dropdown-btn:hover {
            background: var(--accent-hover);
            transform: translateY(-2px);
            box-shadow: 0 8px 24px rgba(108, 99, 255, 0.35);
        }

        .dropdown-btn .arrow {
            font-size: 14px;
            transition: transform var(--transition);
        }

        .dropdown-btn .arrow.rotated {
            transform: rotate(180deg);
        }

        .dropdown-content {
            display: none;
            position: absolute;
            right: 0;
            top: calc(100% + 12px);
            background: var(--bg-secondary);
            min-width: 260px;
            border-radius: var(--radius);
            box-shadow: 0 20px 50px rgba(0, 0, 0, 0.15);
            overflow: hidden;
            z-index: 100;
            animation: slideDown 0.3s ease;
            border: 1px solid var(--border-color);
        }

        .dropdown-content.show {
            display: block;
        }

        @keyframes slideDown {
            from {
                opacity: 0;
                transform: translateY(-12px) scale(0.97);
            }
            to {
                opacity: 1;
                transform: translateY(0) scale(1);
            }
        }

        .dropdown-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 14px 18px 10px;
            border-bottom: 1px solid var(--border-color);
            background: var(--bg-input);
        }

        .dropdown-header span {
            font-size: 12px;
            font-weight: 600;
            color: var(--text-secondary);
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        .dropdown-close {
            background: none;
            border: none;
            font-size: 18px;
            color: var(--text-muted);
            cursor: pointer;
            padding: 4px 8px;
            border-radius: 8px;
            transition: all var(--transition);
        }

        .dropdown-close:hover {
            background: var(--bg-hover);
            color: var(--text-primary);
        }

        .dropdown-content a {
            display: flex;
            align-items: center;
            gap: 12px;
            padding: 12px 18px;
            color: var(--text-primary);
            text-decoration: none;
            font-size: 14px;
            font-weight: 500;
            transition: all var(--transition);
            border-left: 3px solid transparent;
        }

        .dropdown-content a:hover {
            background: var(--bg-hover);
            border-left-color: var(--accent);
        }

        .dropdown-content a.active {
            background: var(--accent-light);
            border-left-color: var(--accent);
            color: var(--accent);
        }

        .dropdown-content a .emoji {
            font-size: 18px;
        }

        .badge-link {
            margin-left: auto;
            font-size: 10px;
            font-weight: 600;
            text-transform: uppercase;
            padding: 2px 10px;
            border-radius: 20px;
            background: var(--bg-input);
            color: var(--text-secondary);
            letter-spacing: 0.3px;
        }

        .badge-link.primary {
            background: var(--accent-light);
            color: var(--accent);
        }

        /* ===== CONTAINER ===== */
        .container {
            max-width: 1100px;
            margin: 0 auto;
            padding: 28px 24px;
        }

        /* ===== WELCOME BANNER ===== */
        .welcome-banner {
            background: var(--gradient);
            border-radius: 20px;
            padding: 32px 36px;
            color: white;
            margin-bottom: 28px;
            position: relative;
            overflow: hidden;
        }

        .welcome-banner::after {
            content: '🔐';
            position: absolute;
            right: 30px;
            top: 50%;
            transform: translateY(-50%);
            font-size: 72px;
            opacity: 0.12;
        }

        .welcome-banner .greeting {
            font-size: 14px;
            font-weight: 500;
            opacity: 0.8;
            margin-bottom: 2px;
        }

        .welcome-banner h1 {
            font-size: 28px;
            font-weight: 700;
            margin-bottom: 4px;
        }

        .welcome-banner p {
            font-size: 15px;
            opacity: 0.85;
            max-width: 500px;
            line-height: 1.6;
        }

        .welcome-banner .badge-group {
            display: flex;
            gap: 8px;
            margin-top: 12px;
            flex-wrap: wrap;
        }

        .welcome-banner .badge-group .badge {
            background: rgba(255, 255, 255, 0.12);
            padding: 4px 14px;
            border-radius: 20px;
            font-size: 12px;
            border: 1px solid rgba(255, 255, 255, 0.08);
            backdrop-filter: blur(4px);
        }

        .author-credit {
            display: inline-block;
            padding: 6px 16px;
            background: rgba(255, 255, 255, 0.12);
            border-radius: 20px;
            font-size: 13px;
            border: 1px solid rgba(255, 255, 255, 0.08);
        }

        .author-credit strong {
            font-weight: 600;
        }

        /* ===== CARD ===== */
        .card {
            background: var(--bg-card);
            border-radius: 20px;
            padding: 28px 24px;
            box-shadow: var(--shadow);
            border: 1px solid var(--border-color);
            transition: all var(--transition);
            margin-bottom: 24px;
        }

        .card:hover {
            box-shadow: var(--shadow-hover);
        }

        .card-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 18px;
            flex-wrap: wrap;
            gap: 12px;
        }

        .card-header h2 {
            font-size: 18px;
            font-weight: 600;
            color: var(--text-primary);
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .card-header .action {
            font-size: 13px;
            color: var(--accent);
            font-weight: 500;
            cursor: pointer;
            transition: all var(--transition);
            background: none;
            border: none;
            font-family: inherit;
        }

        .card-header .action:hover {
            text-decoration: underline;
            color: var(--accent-hover);
        }

        /* ===== PASSWORD SECTION ===== */
        .password-section {
            background: var(--bg-card);
            border-radius: var(--radius);
            border: 2px solid var(--border-color);
            transition: all var(--transition);
            overflow: hidden;
            position: relative;
        }

        .password-section:focus-within {
            border-color: var(--accent);
            box-shadow: 0 0 0 4px rgba(108, 99, 255, 0.08);
        }

        .password-section .password-header {
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 12px 20px 0 20px;
            gap: 12px;
        }

        .password-section .password-header .label-group {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .password-section .password-header .label-group .icon {
            font-size: 18px;
        }

        .password-section .password-header .label-group .label {
            font-size: 12px;
            font-weight: 600;
            color: var(--text-muted);
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        .password-section .password-header .badge-strength {
            font-size: 11px;
            font-weight: 600;
            padding: 4px 14px;
            border-radius: 20px;
            background: var(--bg-input);
            color: var(--text-secondary);
            border: 1px solid var(--border-color);
            transition: all var(--transition);
            display: flex;
            align-items: center;
            gap: 6px;
        }

        .password-section .password-header .badge-strength .dot {
            width: 8px;
            height: 8px;
            border-radius: 50%;
            display: inline-block;
            transition: background 0.4s ease;
        }

        .password-section .password-body {
            display: flex;
            align-items: center;
            gap: 16px;
            padding: 8px 20px 12px 20px;
            position: relative;
        }

        .password-section .password-body .password-input-wrapper {
            flex: 1;
            position: relative;
            min-width: 0;
        }

        .password-section .password-body .password-input-wrapper .password-text {
            width: 100%;
            font-size: 26px;
            font-weight: 600;
            font-family: 'Courier New', 'Fira Code', monospace;
            letter-spacing: 1.5px;
            color: var(--text-primary);
            background: transparent;
            border: none;
            outline: none;
            padding: 10px 0;
            transition: all var(--transition);
            word-break: break-all;
            line-height: 1.4;
        }

        .password-section .password-body .password-input-wrapper .password-text::selection {
            background: var(--accent);
            color: white;
        }

        .password-section .password-body .password-input-wrapper .password-text.placeholder {
            color: var(--text-muted);
            font-weight: 400;
            font-size: 20px;
            letter-spacing: 0.5px;
        }

        .password-section .password-body .password-actions {
            display: flex;
            gap: 6px;
            flex-shrink: 0;
        }

        .password-section .password-body .password-actions button {
            background: var(--bg-input);
            border: 1px solid var(--border-color);
            border-radius: 12px;
            padding: 10px 16px;
            cursor: pointer;
            font-size: 16px;
            transition: all var(--transition);
            color: var(--text-secondary);
            display: flex;
            align-items: center;
            gap: 8px;
            font-family: inherit;
            font-weight: 500;
            white-space: nowrap;
        }

        .password-section .password-body .password-actions button:hover {
            background: var(--accent-light);
            border-color: var(--accent);
            color: var(--accent);
            transform: translateY(-2px);
            box-shadow: 0 4px 12px rgba(108, 99, 255, 0.15);
        }

        .password-section .password-body .password-actions button:active {
            transform: translateY(0);
        }

        .password-section .password-body .password-actions button .btn-label {
            font-size: 13px;
        }

        .password-section .password-body .password-actions .copy-btn {
            background: var(--accent);
            border-color: var(--accent);
            color: white;
        }

        .password-section .password-body .password-actions .copy-btn:hover {
            background: var(--accent-hover);
            border-color: var(--accent-hover);
            color: white;
            box-shadow: 0 4px 16px rgba(108, 99, 255, 0.3);
        }

        .password-section .strength-bar {
            height: 4px;
            background: var(--bg-input);
            border-radius: 0;
            overflow: hidden;
            position: relative;
        }

        .password-section .strength-bar .fill {
            height: 100%;
            border-radius: 0;
            transition: width 0.8s cubic-bezier(0.34, 1.56, 0.64, 1), background 0.6s ease;
            width: 0%;
            position: relative;
        }

        .password-section .strength-bar .fill::after {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.3), transparent);
            animation: shimmer 2s infinite;
        }

        @keyframes shimmer {
            0% {
                transform: translateX(-100%);
            }
            100% {
                transform: translateX(100%);
            }
        }

        .password-section .password-footer {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 8px 20px 14px 20px;
            flex-wrap: wrap;
            gap: 8px;
        }

        .password-section .password-footer .info-group {
            display: flex;
            align-items: center;
            gap: 16px;
            flex-wrap: wrap;
        }

        .password-section .password-footer .info-group .info-item {
            display: flex;
            align-items: center;
            gap: 6px;
            font-size: 12px;
            color: var(--text-muted);
        }

        .password-section .password-footer .info-group .info-item .num {
            font-weight: 700;
            color: var(--text-secondary);
        }

        .password-section .password-footer .regenerate-hint {
            font-size: 12px;
            color: var(--text-muted);
            display: flex;
            align-items: center;
            gap: 6px;
        }

        .password-section .password-footer .regenerate-hint kbd {
            background: var(--bg-input);
            padding: 2px 8px;
            border-radius: 4px;
            font-size: 11px;
            font-family: inherit;
            border: 1px solid var(--border-color);
        }

        /* ===== CONTROLES ===== */
        .controls-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
            margin-top: 20px;
        }

        .control-group {
            display: flex;
            flex-direction: column;
            gap: 4px;
        }

        .control-group label {
            font-size: 13px;
            font-weight: 500;
            color: var(--text-secondary);
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .control-group .control-value {
            font-weight: 700;
            color: var(--accent);
            font-size: 16px;
            min-width: 28px;
        }

        .control-group input[type="range"] {
            -webkit-appearance: none;
            width: 100%;
            height: 6px;
            border-radius: 6px;
            background: var(--bg-input);
            outline: none;
            transition: all var(--transition);
        }

        .control-group input[type="range"]::-webkit-slider-thumb {
            -webkit-appearance: none;
            width: 18px;
            height: 18px;
            border-radius: 50%;
            background: var(--accent);
            cursor: pointer;
            box-shadow: 0 2px 8px rgba(108, 99, 255, 0.3);
            transition: all var(--transition);
        }

        .control-group input[type="range"]::-webkit-slider-thumb:hover {
            transform: scale(1.15);
            box-shadow: 0 4px 16px rgba(108, 99, 255, 0.4);
        }

        .control-group input[type="range"]::-moz-range-thumb {
            width: 18px;
            height: 18px;
            border-radius: 50%;
            background: var(--accent);
            cursor: pointer;
            border: none;
        }

        .control-range-labels {
            display: flex;
            justify-content: space-between;
            font-size: 11px;
            color: var(--text-muted);
        }

        /* ===== CHECKBOXES ===== */
        .checkbox-group {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
            margin-top: 16px;
        }

        .checkbox-group label {
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 13px;
            font-weight: 500;
            color: var(--text-primary);
            cursor: pointer;
            padding: 8px 12px;
            border-radius: 12px;
            background: var(--bg-input);
            border: 1px solid var(--border-color);
            transition: all var(--transition);
        }

        .checkbox-group label:hover {
            border-color: var(--accent);
            background: var(--accent-light);
        }

        .checkbox-group label input[type="checkbox"] {
            -webkit-appearance: none;
            width: 17px;
            height: 17px;
            border: 2px solid var(--text-muted);
            border-radius: 5px;
            cursor: pointer;
            transition: all var(--transition);
            flex-shrink: 0;
            position: relative;
            background: var(--bg-card);
        }

        .checkbox-group label input[type="checkbox"]:checked {
            background: var(--accent);
            border-color: var(--accent);
        }

        .checkbox-group label input[type="checkbox"]:checked::after {
            content: '✓';
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            color: white;
            font-size: 11px;
            font-weight: 700;
        }

        .checkbox-group label .emoji {
            font-size: 15px;
        }

        .checkbox-group label .hint {
            font-size: 10px;
            color: var(--text-muted);
            font-weight: 400;
        }

        .checkbox-group .full-width {
            grid-column: 1 / -1;
        }

        /* ===== BOTÕES ===== */
        .btn-group-actions {
            display: flex;
            gap: 12px;
            margin-top: 16px;
            flex-wrap: wrap;
        }

        .btn-group-actions button {
            padding: 12px 24px;
            border-radius: 14px;
            font-size: 15px;
            font-weight: 600;
            cursor: pointer;
            transition: all var(--transition);
            font-family: inherit;
            border: none;
            display: inline-flex;
            align-items: center;
            gap: 10px;
            flex: 1;
            justify-content: center;
            min-width: 180px;
        }

        .btn-group-actions .generate-btn {
            background: var(--accent-gradient);
            color: white;
            box-shadow: 0 4px 20px rgba(108, 99, 255, 0.25);
        }

        .btn-group-actions .generate-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 32px rgba(108, 99, 255, 0.35);
        }

        .btn-group-actions .generate-btn:active {
            transform: translateY(0) scale(0.98);
        }

        .btn-group-actions .export-btn {
            background: var(--bg-input);
            color: var(--text-secondary);
            border: 2px solid var(--border-color);
        }

        .btn-group-actions .export-btn:hover {
            border-color: var(--accent);
            color: var(--accent);
            background: var(--accent-light);
            transform: translateY(-2px);
            box-shadow: 0 4px 12px rgba(108, 99, 255, 0.1);
        }

        .btn-group-actions .export-btn:active {
            transform: translateY(0) scale(0.98);
        }

        /* ===== STATS GRID ===== */
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 14px;
            margin-top: 18px;
        }

        .stat-item {
            background: var(--bg-input);
            border-radius: 12px;
            padding: 14px;
            text-align: center;
            border: 1px solid var(--border-color);
            transition: all var(--transition);
        }

        .stat-item:hover {
            border-color: var(--accent);
            transform: translateY(-2px);
        }

        .stat-item .value {
            font-size: 24px;
            font-weight: 700;
            color: var(--accent);
            line-height: 1.2;
        }

        .stat-item .label {
            font-size: 11px;
            color: var(--text-secondary);
            margin-top: 2px;
        }

        /* ===== BOTTOM GRID ===== */
        .bottom-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 24px;
        }

        /* ===== HISTÓRICO (INDEX - APENAS VISUALIZAÇÃO TEMPORÁRIA) ===== */
        .history-list {
            display: flex;
            flex-direction: column;
            gap: 6px;
            max-height: 280px;
            overflow-y: auto;
            padding-right: 4px;
        }

        .history-item {
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 10px 14px;
            background: var(--bg-input);
            border-radius: 10px;
            border: 1px solid var(--border-color);
            transition: all var(--transition);
            animation: slideIn 0.3s ease;
        }

        @keyframes slideIn {
            from {
                opacity: 0;
                transform: translateX(-20px);
            }
            to {
                opacity: 1;
                transform: translateX(0);
            }
        }

        .history-item:hover {
            border-color: var(--accent);
        }

        .history-item .pass {
            font-family: 'Courier New', monospace;
            font-size: 13px;
            font-weight: 500;
            color: var(--text-primary);
            letter-spacing: 0.5px;
            word-break: break-all;
        }

        .history-item .meta {
            display: flex;
            align-items: center;
            gap: 8px;
            flex-shrink: 0;
        }

        .history-item .meta .length {
            font-size: 10px;
            color: var(--text-muted);
            background: var(--bg-card);
            padding: 2px 8px;
            border-radius: 10px;
        }

        .history-item .meta .copy-btn {
            background: none;
            border: none;
            cursor: pointer;
            font-size: 15px;
            color: var(--text-muted);
            transition: all var(--transition);
            padding: 4px;
            border-radius: 6px;
        }

        .history-item .meta .copy-btn:hover {
            color: var(--accent);
            background: var(--accent-light);
        }

        .history-empty {
            text-align: center;
            padding: 30px 0;
            color: var(--text-muted);
        }

        .history-empty .icon {
            font-size: 36px;
            display: block;
            margin-bottom: 8px;
        }

        /* ===== TIPS ===== */
        .tips-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 8px;
        }

        .tip-item {
            display: flex;
            align-items: center;
            gap: 10px;
            padding: 10px 12px;
            background: var(--bg-input);
            border-radius: 10px;
            border: 1px solid var(--border-color);
            font-size: 12px;
            color: var(--text-secondary);
        }

        .tip-item .emoji {
            font-size: 16px;
            flex-shrink: 0;
        }

        /* ===== TOAST ===== */
        .toast {
            position: fixed;
            bottom: 30px;
            right: 30px;
            background: var(--bg-card);
            color: var(--text-primary);
            padding: 14px 22px;
            border-radius: 14px;
            box-shadow: var(--shadow-lg);
            border: 1px solid var(--border-color);
            display: flex;
            align-items: center;
            gap: 12px;
            transform: translateY(120px);
            opacity: 0;
            transition: all 0.5s cubic-bezier(0.34, 1.56, 0.64, 1);
            z-index: 1000;
            max-width: 90vw;
        }

        .toast.show {
            transform: translateY(0);
            opacity: 1;
        }

        .toast .icon {
            font-size: 22px;
        }

        .toast .message {
            font-size: 14px;
            font-weight: 500;
        }

        /* ================================================================ */
        /* ===== RESPONSIVO ===== */
        /* ================================================================ */

        @media (max-width: 1024px) {
            .controls-grid {
                grid-template-columns: 1fr;
            }
            .stats-grid {
                grid-template-columns: repeat(2, 1fr);
            }
            .bottom-grid {
                grid-template-columns: 1fr;
            }
            .btn-group-actions button {
                flex: 1 1 100%;
                min-width: auto;
            }
        }

        @media (max-width: 768px) {
            .topbar {
                padding: 12px 16px;
                flex-direction: column;
                align-items: stretch;
            }

            .logo {
                justify-content: center;
            }

            .topbar-right {
                justify-content: center;
            }

            .dropdown-btn {
                width: 100%;
                justify-content: center;
            }

            .dropdown-content {
                right: auto;
                left: 0;
                width: 100%;
                min-width: auto;
            }

            .container {
                padding: 16px;
            }

            .card {
                padding: 18px 14px;
            }

            .welcome-banner {
                padding: 24px 20px;
            }

            .welcome-banner h1 {
                font-size: 22px;
            }

            .welcome-banner::after {
                font-size: 40px;
                right: 16px;
            }

            .password-section .password-body {
                flex-direction: column;
                align-items: stretch;
                padding: 6px 16px 12px 16px;
                gap: 12px;
            }

            .password-section .password-body .password-input-wrapper .password-text {
                font-size: 20px;
                text-align: center;
                letter-spacing: 1px;
                padding: 6px 0;
            }

            .password-section .password-body .password-actions {
                justify-content: center;
            }

            .password-section .password-body .password-actions button {
                padding: 8px 14px;
                font-size: 14px;
            }

            .password-section .password-body .password-actions button .btn-label {
                display: none;
            }

            .password-section .password-header {
                padding: 10px 16px 0 16px;
                flex-wrap: wrap;
            }

            .password-section .password-footer {
                flex-direction: column;
                align-items: flex-start;
                padding: 6px 16px 12px 16px;
                gap: 6px;
            }

            .password-section .password-footer .info-group {
                gap: 10px;
            }

            .password-section .password-footer .regenerate-hint {
                font-size: 11px;
            }

            .checkbox-group {
                grid-template-columns: 1fr 1fr;
            }

            .stats-grid {
                grid-template-columns: 1fr 1fr;
            }

            .tips-grid {
                grid-template-columns: 1fr;
            }

            .btn-group-actions {
                flex-direction: column;
            }
        }

        @media (max-width: 480px) {
            .checkbox-group {
                grid-template-columns: 1fr;
            }

            .password-section .password-body .password-input-wrapper .password-text {
                font-size: 17px;
            }

            .stats-grid {
                grid-template-columns: 1fr 1fr;
            }

            .password-section .password-body .password-actions button {
                padding: 6px 12px;
                font-size: 13px;
            }
        }
    </style>
</head>
<body>

    <!-- ===== TOPBAR ===== -->
    <header class="topbar">
        <a href="index.html" class="logo">
            Pass<span>Gen</span>
            <span class="version">v2.0</span>
        </a>

        <div class="topbar-right">
            <button class="theme-toggle" id="themeToggle" aria-label="Alternar tema">
                <span id="themeIcon">🌙</span>
                <span id="themeLabel">Escuro</span>
            </button>

            <div class="dropdown">
                <button class="dropdown-btn" id="dropdownBtn">
                    📚 Navegar
                    <span class="arrow" id="arrowIcon">▾</span>
                </button>
                <div class="dropdown-content" id="dropdownContent">
                    <div class="dropdown-header">
                        <span>📖 Navegue pelas páginas</span>
                        <button class="dropdown-close" id="dropdownClose" title="Fechar menu">✕</button>
                    </div>
                    <a href="index.html" class="active">
                        <span class="emoji">🔐</span> Gerador
                        <span class="badge-link primary">Principal</span>
                    </a>
                    <a href="exportarkeys.html">
                        <span class="emoji">📤</span> Exportar Chaves
                        <span class="badge-link">Seleção</span>
                    </a>
                    <a href="sobre.html">
                        <span class="emoji">ℹ️</span> Sobre
                        <span class="badge-link">Info</span>
                    </a>
                    <a href="dicas.html">
                        <span class="emoji">💡</span> Dicas
                        <span class="badge-link">Segurança</span>
                    </a>
                    <a href="historico.html">
                        <span class="emoji">📜</span> Histórico
                        <span class="badge-link">Últimas</span>
                    </a>
                    <a href="contato.html">
                        <span class="emoji">📧</span> Contato
                        <span class="badge-link">Suporte</span>
                    </a>
                </div>
            </div>
        </div>
    </header>

    <!-- ===== CONTAINER ===== -->
    <div class="container">

        <!-- ===== WELCOME BANNER ===== -->
        <div class="welcome-banner">
            <div class="greeting">🔐 Bem-vindo ao</div>
            <h1>PassGen - Gerador de Senhas Fortes</h1>
            <p>Crie senhas seguras e personalizáveis com máxima proteção contra ataques.</p>
            <div class="badge-group">
                <span class="badge">🛡️ 256 bits de entropia</span>
                <span class="badge">⚡ Geração instantânea</span>
                <span class="badge">🔒 100% local</span>
            </div>
            <div style="margin-top:12px;">
                <span class="author-credit">
                    Feito por <strong>Pablo Gonçalves Santos</strong> com 🧠 DeepSeek
                </span>
            </div>
        </div>

        <!-- ===== GERADOR PRINCIPAL ===== -->
        <div class="card">
            <div class="card-header">
                <h2>🔐 Gerar Senha</h2>
                <button class="action" id="generateBtn">🔄 Gerar nova</button>
            </div>

            <!-- ============================================================ -->
            <!-- ===== PASSWORD DISPLAY ===== -->
            <!-- ============================================================ -->
            <div class="password-section">
                <div class="password-header">
                    <div class="label-group">
                        <span class="icon">🔑</span>
                        <span class="label">Sua senha</span>
                    </div>
                    <span class="badge-strength" id="strengthBadge">
                        <span class="dot" id="strengthDot" style="background:#9ca3af;"></span>
                        <span id="strengthLabel">Aguardando</span>
                    </span>
                </div>

                <div class="password-body">
                    <div class="password-input-wrapper">
                        <input
                            type="text"
                            class="password-text placeholder"
                            id="passwordOutput"
                            readonly
                            value="Clique em Gerar"
                        />
                    </div>
                    <div class="password-actions">
                        <button id="refreshBtn" title="Gerar nova senha">
                            🔄 <span class="btn-label">Gerar</span>
                        </button>
                        <button class="copy-btn" id="copyBtn" title="Copiar senha">
                            📋 <span class="btn-label">Copiar</span>
                        </button>
                    </div>
                </div>

                <div class="strength-bar">
                    <div class="fill" id="strengthFill" style="width:0%;"></div>
                </div>

                <div class="password-footer">
                    <div class="info-group">
                        <span class="info-item">
                            📏 <span class="num" id="displayLength">0</span> caracteres
                        </span>
                        <span class="info-item">
                            🔢 <span class="num" id="displayEntropy">0</span> bits
                        </span>
                        <span class="info-item">
                            💪 <span id="displayStrength">--</span>
                        </span>
                    </div>
                    <span class="regenerate-hint">
                        ⌨️ <kbd>Ctrl</kbd> + <kbd>G</kbd> para gerar
                    </span>
                </div>
            </div>

            <!-- ===== CONTROLES ===== -->
            <div class="controls-grid">
                <div class="control-group">
                    <label>
                        📏 Comprimento
                        <span class="control-value" id="lengthDisplay">16</span>
                    </label>
                    <input type="range" id="lengthSlider" min="4" max="64" value="16" />
                    <div class="control-range-labels">
                        <span>4</span>
                        <span>64</span>
                    </div>
                </div>

                <div class="control-group">
                    <label>
                        🔢 Quantidade
                        <span class="control-value" id="countDisplay">1</span>
                    </label>
                    <input type="range" id="countSlider" min="1" max="15" value="1" />
                    <div class="control-range-labels">
                        <span>1</span>
                        <span>15</span>
                    </div>
                </div>
            </div>

            <!-- ===== CHECKBOXES ===== -->
            <div class="checkbox-group">
                <label>
                    <input type="checkbox" id="chkUppercase" checked />
                    <span class="emoji">🔤</span> Maiúsculas
                    <span class="hint">A-Z</span>
                </label>
                <label>
                    <input type="checkbox" id="chkLowercase" checked />
                    <span class="emoji">🔡</span> Minúsculas
                    <span class="hint">a-z</span>
                </label>
                <label>
                    <input type="checkbox" id="chkNumbers" checked />
                    <span class="emoji">🔢</span> Números
                    <span class="hint">0-9</span>
                </label>
                <label>
                    <input type="checkbox" id="chkSymbols" checked />
                    <span class="emoji">🔣</span> Símbolos
                    <span class="hint">!@#$%^&*</span>
                </label>
                <label class="full-width">
                    <input type="checkbox" id="chkAmbiguous" />
                    <span class="emoji">🚫</span> Evitar caracteres ambíguos
                    <span class="hint">excluir O,0,I,l,1</span>
                </label>
            </div>

            <!-- ===== BOTÕES: GERAR E EXPORTAR ===== -->
            <div class="btn-group-actions">
                <button class="generate-btn" id="generateMainBtn">
                    <span>⚡</span> Gerar Senha(s)
                </button>
                <button class="export-btn" id="exportBtn">
                    <span>📤</span> Ir para Exportar Chaves
                </button>
            </div>

            <!-- ===== STATS ===== -->
            <div class="stats-grid" id="statsGrid">
                <div class="stat-item">
                    <div class="value" id="statEntropy">--</div>
                    <div class="label">🛡️ Entropia (bits)</div>
                </div>
                <div class="stat-item">
                    <div class="value" id="statChars">--</div>
                    <div class="label">📏 Caracteres</div>
                </div>
                <div class="stat-item">
                    <div class="value" id="statPossibilities">--</div>
                    <div class="label">🔢 Combinações</div>
                </div>
                <div class="stat-item">
                    <div class="value" id="statStrength">--</div>
                    <div class="label">💪 Força</div>
                </div>
            </div>
        </div>

        <!-- ===== BOTTOM GRID ===== -->
        <div class="bottom-grid">

            <!-- HISTÓRICO (INDEX - TEMPORÁRIO) -->
            <div class="card">
                <div class="card-header">
                    <h2>📜 Últimas Geradas</h2>
                    <button class="action" id="clearHistoryBtn">Limpar</button>
                </div>
                <div class="history-list" id="historyList">
                    <div class="history-empty">
                        <span class="icon">📭</span>
                        Nenhuma senha gerada ainda
                    </div>
                </div>
            </div>

            <!-- DICAS -->
            <div class="card">
                <div class="card-header">
                    <h2>💡 Dicas Rápidas</h2>
                    <a href="dicas.html" class="action">Ver todas →</a>
                </div>
                <div class="tips-grid">
                    <div class="tip-item">
                        <span class="emoji">🔑</span>
                        Use 16+ caracteres
                    </div>
                    <div class="tip-item">
                        <span class="emoji">🔄</span>
                        Não reutilize senhas
                    </div>
                    <div class="tip-item">
                        <span class="emoji">🔐</span>
                        Ative 2FA
                    </div>
                    <div class="tip-item">
                        <span class="emoji">📱</span>
                        Use gerenciador
                    </div>
                    <div class="tip-item">
                        <span class="emoji">⚠️</span>
                        Evite dados pessoais
                    </div>
                    <div class="tip-item">
                        <span class="emoji">🔄</span>
                        Troque regularmente
                    </div>
                </div>
            </div>

        </div>

    </div>

    <!-- ===== TOAST ===== -->
    <div class="toast" id="toast">
        <span class="icon" id="toastIcon">✅</span>
        <span class="message" id="toastMessage">Copiado!</span>
    </div>

    <!-- ===== SCRIPT ===== -->
    <script>
        // ===== TEMA =====
        const themeToggle = document.getElementById('themeToggle');
        const themeIcon = document.getElementById('themeIcon');
        const themeLabel = document.getElementById('themeLabel');

        function getTheme() {
            return document.documentElement.getAttribute('data-theme') || 'light';
        }

        function setTheme(theme) {
            document.documentElement.setAttribute('data-theme', theme);
            localStorage.setItem('theme', theme);
            themeIcon.textContent = theme === 'dark' ? '☀️' : '🌙';
            themeLabel.textContent = theme === 'dark' ? 'Claro' : 'Escuro';
        }

        themeToggle.addEventListener('click', () => {
            const current = getTheme();
            setTheme(current === 'dark' ? 'light' : 'dark');
        });

        const savedTheme = localStorage.getItem('theme');
        if (savedTheme) setTheme(savedTheme);
        else if (window.matchMedia('(prefers-color-scheme: dark)').matches) setTheme('dark');

        // ===== DROPDOWN =====
        const dropdownBtn = document.getElementById('dropdownBtn');
        const dropdownContent = document.getElementById('dropdownContent');
        const dropdownClose = document.getElementById('dropdownClose');
        const arrowIcon = document.getElementById('arrowIcon');

        dropdownBtn.addEventListener('click', function(e) {
            e.stopPropagation();
            dropdownContent.classList.toggle('show');
            arrowIcon.classList.toggle('rotated');
        });

        dropdownClose.addEventListener('click', function(e) {
            e.stopPropagation();
            dropdownContent.classList.remove('show');
            arrowIcon.classList.remove('rotated');
        });

        document.addEventListener('click', function(event) {
            const dropdown = document.querySelector('.dropdown');
            if (!dropdown.contains(event.target)) {
                dropdownContent.classList.remove('show');
                arrowIcon.classList.remove('rotated');
            }
        });

        // ===== TOAST =====
        const toast = document.getElementById('toast');
        const toastIcon = document.getElementById('toastIcon');
        const toastMessage = document.getElementById('toastMessage');
        let toastTimeout = null;

        function showToast(icon, message) {
            toastIcon.textContent = icon;
            toastMessage.textContent = message;
            toast.classList.add('show');
            clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => toast.classList.remove('show'), 2500);
        }

        // ===== GERADOR =====
        const passwordOutput = document.getElementById('passwordOutput');
        const lengthSlider = document.getElementById('lengthSlider');
        const lengthDisplay = document.getElementById('lengthDisplay');
        const countSlider = document.getElementById('countSlider');
        const countDisplay = document.getElementById('countDisplay');
        const chkUppercase = document.getElementById('chkUppercase');
        const chkLowercase = document.getElementById('chkLowercase');
        const chkNumbers = document.getElementById('chkNumbers');
        const chkSymbols = document.getElementById('chkSymbols');
        const chkAmbiguous = document.getElementById('chkAmbiguous');
        const generateBtn = document.getElementById('generateBtn');
        const refreshBtn = document.getElementById('refreshBtn');
        const generateMainBtn = document.getElementById('generateMainBtn');
        const copyBtn = document.getElementById('copyBtn');
        const clearHistoryBtn = document.getElementById('clearHistoryBtn');
        const historyList = document.getElementById('historyList');
        const exportBtn = document.getElementById('exportBtn');

        // Strength elements
        const strengthFill = document.getElementById('strengthFill');
        const strengthBadge = document.getElementById('strengthBadge');
        const strengthDot = document.getElementById('strengthDot');
        const strengthLabel = document.getElementById('strengthLabel');

        // Footer stats
        const displayLength = document.getElementById('displayLength');
        const displayEntropy = document.getElementById('displayEntropy');
        const displayStrength = document.getElementById('displayStrength');

        // Stats grid
        const statEntropy = document.getElementById('statEntropy');
        const statChars = document.getElementById('statChars');
        const statPossibilities = document.getElementById('statPossibilities');
        const statStrength = document.getElementById('statStrength');

        const AMBIGUOUS = ['O', '0', 'I', 'l', '1'];

        // ===== CHAVES DE ARMAZENAMENTO SEPARADAS =====
        const STORAGE_INDEX = 'passgen_index_history'; // Apenas Index (temporário)
        const STORAGE_PERMANENT = 'passgen_history';   // Histórico e Exportar (permanente)

        function getCharSets() {
            let sets = [];
            if (chkUppercase.checked) sets.push('ABCDEFGHIJKLMNOPQRSTUVWXYZ');
            if (chkLowercase.checked) sets.push('abcdefghijklmnopqrstuvwxyz');
            if (chkNumbers.checked) sets.push('0123456789');
            if (chkSymbols.checked) sets.push('!@#$%^&*()-_=+[]{}|;:,.<>?/~`');
            return sets;
        }

        function getCharPool() {
            let pool = getCharSets().join('');
            if (chkAmbiguous.checked) {
                AMBIGUOUS.forEach(char => {
                    pool = pool.replaceAll(char, '');
                });
            }
            return pool;
        }

        function generatePassword(length) {
            const pool = getCharPool();
            if (!pool) return 'Selecione pelo menos uma opção';

            let password = '';
            const poolLength = pool.length;
            const array = new Uint32Array(length);
            crypto.getRandomValues(array);

            for (let i = 0; i < length; i++) {
                password += pool[array[i] % poolLength];
            }
            return password;
        }

        function generatePasswords(count, length) {
            const passwords = [];
            for (let i = 0; i < count; i++) {
                passwords.push(generatePassword(length));
            }
            return passwords;
        }

        function calculateEntropy(password) {
            const pool = getCharPool();
            if (!pool || !password || password.includes('Selecione')) return 0;
            const poolSize = pool.length;
            return Math.log2(Math.pow(poolSize, password.length));
        }

        function getStrengthData(entropy) {
            if (entropy < 30) return { label: 'Muito Fraca', color: '#ef4444', emoji: '💀' };
            if (entropy < 50) return { label: 'Fraca', color: '#f59e0b', emoji: '😕' };
            if (entropy < 70) return { label: 'Média', color: '#fbbf24', emoji: '😐' };
            if (entropy < 90) return { label: 'Forte', color: '#10b981', emoji: '💪' };
            return { label: 'Muito Forte', color: '#06b6d4', emoji: '🛡️' };
        }

        function getPossibilities(password) {
            const pool = getCharPool();
            if (!pool || !password || password.includes('Selecione')) return 0;
            return Math.pow(pool.length, password.length);
        }

        function formatNumber(num) {
            if (num > 1e15) return num.toExponential(2);
            return num.toLocaleString('pt-BR');
        }

        function updateUI(password) {
            const entropy = calculateEntropy(password);
            const chars = password.length;
            const possibilities = getPossibilities(password);
            const strength = getStrengthData(entropy);

            if (!password || password.includes('Selecione')) {
                passwordOutput.value = 'Selecione pelo menos uma opção';
                passwordOutput.className = 'password-text placeholder';
            } else {
                passwordOutput.value = password;
                passwordOutput.className = 'password-text';
            }

            const pct = entropy > 0 ? Math.min((entropy / 128) * 100, 100) : 0;
            strengthFill.style.width = pct + '%';
            strengthFill.style.background = strength.color;

            strengthDot.style.background = entropy > 0 ? strength.color : '#9ca3af';
            strengthLabel.textContent = entropy > 0 ? `${strength.emoji} ${strength.label}` : 'Aguardando';

            displayLength.textContent = chars || '0';
            displayEntropy.textContent = entropy > 0 ? entropy.toFixed(1) : '0';
            displayStrength.textContent = entropy > 0 ? strength.label : '--';

            statEntropy.textContent = entropy > 0 ? entropy.toFixed(1) : '--';
            statChars.textContent = chars || '--';
            statPossibilities.textContent = possibilities > 0 ? formatNumber(possibilities) : '--';
            statStrength.textContent = entropy > 0 ? strength.label : '--';
        }

        // ===== FUNÇÕES DO HISTÓRICO DO INDEX (TEMPORÁRIO) =====
        function getIndexHistory() {
            try {
                return JSON.parse(localStorage.getItem(STORAGE_INDEX) || '[]');
            } catch {
                return [];
            }
        }

        function saveIndexHistory(history) {
            localStorage.setItem(STORAGE_INDEX, JSON.stringify(history));
        }

        function addToIndexHistory(password) {
            if (!password || password.includes('Selecione')) return;
            let history = getIndexHistory();
            history = history.filter(p => p !== password);
            history.unshift(password);
            if (history.length > 15) history = history.slice(0, 15);
            saveIndexHistory(history);
            renderIndexHistory();
        }

        // ===== FUNÇÕES DO HISTÓRICO PERMANENTE (BACKUP) =====
        function addToPermanentHistory(password) {
            if (!password || password.includes('Selecione')) return;
            let history = JSON.parse(localStorage.getItem(STORAGE_PERMANENT) || '[]');
            history = history.filter(p => p !== password);
            history.unshift(password);
            if (history.length > 20) history = history.slice(0, 20);
            localStorage.setItem(STORAGE_PERMANENT, JSON.stringify(history));
        }

        function renderIndexHistory() {
            const history = getIndexHistory();

            if (history.length === 0) {
                historyList.innerHTML = `
                    <div class="history-empty">
                        <span class="icon">📭</span>
                        Nenhuma senha gerada ainda
                    </div>
                `;
                return;
            }

            historyList.innerHTML = history.map((pass, index) => `
                <div class="history-item" style="animation-delay: ${index * 0.05}s">
                    <span class="pass">${pass}</span>
                    <div class="meta">
                        <span class="length">${pass.length} chars</span>
                        <button class="copy-btn" onclick="copyHistory('${pass.replace(/'/g, "\\'")}')" title="Copiar">📋</button>
                    </div>
                </div>
            `).join('');
        }

        window.copyHistory = function(password) {
            navigator.clipboard.writeText(password).then(() => {
                showToast('✅', 'Senha copiada!');
            }).catch(() => {
                showToast('❌', 'Erro ao copiar');
            });
        };

        // ===== LIMPAR APENAS O INDEX (NÃO AFETA O BACKUP) =====
        function clearIndexHistory() {
            if (confirm('Tem certeza que deseja limpar o histórico do Index? Isso NÃO afeta o histórico permanente.')) {
                localStorage.removeItem(STORAGE_INDEX);
                renderIndexHistory();
                showToast('🗑️', 'Histórico do Index limpo! O backup permanece intacto.');
            }
        }

        // ===== GERAR E ADICIONAR AOS DOIS HISTÓRICOS =====
        function generateAndDisplay() {
            const length = parseInt(lengthSlider.value);
            const count = parseInt(countSlider.value);

            if (count === 1) {
                const password = generatePassword(length);
                updateUI(password);
                // Adiciona ao Index (temporário)
                addToIndexHistory(password);
                // Adiciona ao backup permanente
                addToPermanentHistory(password);
                if (!password.includes('Selecione')) {
                    showToast('🔐', 'Senha gerada com sucesso!');
                } else {
                    showToast('⚠️', 'Selecione pelo menos um tipo de caractere');
                }
            } else {
                const passwords = generatePasswords(count, length);
                if (passwords.some(p => p.includes('Selecione'))) {
                    updateUI('Selecione pelo menos uma opção');
                    showToast('⚠️', 'Selecione pelo menos um tipo de caractere');
                    return;
                }
                updateUI(passwords[0]);
                // Adiciona todas ao Index (temporário)
                passwords.forEach(p => addToIndexHistory(p));
                // Adiciona todas ao backup permanente
                passwords.forEach(p => addToPermanentHistory(p));
                showToast('🔐', `${count} senhas geradas!`);
            }

            generateBtn.style.transform = 'scale(0.95)';
            setTimeout(() => generateBtn.style.transform = '', 200);
        }

        // ===== REDIRECIONAR PARA EXPORTAR CHAVES =====
        function redirectToExport() {
            const history = JSON.parse(localStorage.getItem(STORAGE_PERMANENT) || '[]');
            if (history.length === 0) {
                showToast('⚠️', 'Nenhuma senha para exportar. Gere algumas primeiro!');
                return;
            }
            window.location.href = 'exportarkeys.html';
        }

        // ===== INICIALIZAÇÃO =====
        function init() {
            renderIndexHistory();

            const history = JSON.parse(localStorage.getItem(STORAGE_PERMANENT) || '[]');
            if (history.length > 0) {
                updateUI(history[0]);
            } else {
                const length = parseInt(lengthSlider.value);
                const password = generatePassword(length);
                updateUI(password);
            }
        }

        // ===== EVENTOS =====
        lengthSlider.addEventListener('input', function() {
            lengthDisplay.textContent = this.value;
            const current = passwordOutput.value;
            if (current && !current.includes('Clique') && !current.includes('Selecione')) {
                const length = parseInt(this.value);
                const password = generatePassword(length);
                updateUI(password);
            }
        });

        countSlider.addEventListener('input', function() {
            countDisplay.textContent = this.value;
        });

        document.querySelectorAll('.checkbox-group input[type="checkbox"]').forEach(cb => {
            cb.addEventListener('change', () => {
                const current = passwordOutput.value;
                if (current && !current.includes('Clique') && !current.includes('Selecione')) {
                    const length = parseInt(lengthSlider.value);
                    const password = generatePassword(length);
                    updateUI(password);
                }
            });
        });

        generateBtn.addEventListener('click', generateAndDisplay);
        refreshBtn.addEventListener('click', generateAndDisplay);
        generateMainBtn.addEventListener('click', generateAndDisplay);
        exportBtn.addEventListener('click', redirectToExport);

        copyBtn.addEventListener('click', function() {
            const text = passwordOutput.value;
            if (!text || text === 'Clique em Gerar' || text.includes('Selecione')) {
                showToast('⚠️', 'Nada para copiar');
                return;
            }
            navigator.clipboard.writeText(text).then(() => {
                showToast('✅', 'Senha copiada!');
            }).catch(() => {
                passwordOutput.select();
                document.execCommand('copy');
                showToast('✅', 'Senha copiada!');
            });
        });

        clearHistoryBtn.addEventListener('click', clearIndexHistory);

        // ===== KEYBOARD SHORTCUT =====
        document.addEventListener('keydown', function(e) {
            if ((e.ctrlKey || e.metaKey) && e.key === 'g') {
                e.preventDefault();
                generateAndDisplay();
            }
        });

        // ===== INICIALIZAÇÃO =====
        init();

        console.log('🔐 Index: Histórico temporário:', localStorage.getItem(STORAGE_INDEX));
        console.log('🔐 Backup permanente:', localStorage.getItem(STORAGE_PERMANENT));
    </script>

</body>
</html>
