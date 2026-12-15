<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
    <title>Unit 9: Form and Function · Pathways 2 R&amp;W</title>
    <style>
        :root {
            --pink-main: #f1c0e8;
            --pink-bar: #f6d8f0;
            --pink-bar-border: #e9bddf;
            --pink-soft: #fdf4fc;
            --pink-tint: #fae8f7;
            --pink-border: #e5a4d9;
            --pink-deep: #9d2b84;
            --pink-btn: #c039a2;
            --pink-btn-hover: #a62b8b;
            --blue-hover-bg: #dbeafe;
            --blue-hover-border: #1d4ed8;
            --blue-hover-text: #1e3a8a;
            --blue-hover-shadow: rgba(29, 78, 216, 0.28);
            --bg: #ffffff;
            --surface-elevated: #ffffff;
            --card: #ffffff;
            --text: #2d1428;
            --subtext: #54284b;
            --muted: #6e4c67;
            --border: #edd3e8;
            --ok: #15803d;
            --ok-bg: #f0fdf4;
            --no: #be123c;
            --no-bg: #fff1f2;
        }

        body.dark-theme {
            --pink-main: #4a2243;
            --pink-bar: rgba(35, 23, 34, 0.88);
            --pink-bar-border: #472842;
            --pink-soft: rgba(30, 25, 34, 0.86);
            --pink-tint: #281b26;
            --pink-border: #7c3f70;
            --pink-deep: #f4a8e4;
            --pink-btn: #a82e8e;
            --pink-btn-hover: #8f2378;
            --blue-hover-bg: #1e3a8a;
            --blue-hover-border: #60a5fa;
            --blue-hover-text: #eff6ff;
            --blue-hover-shadow: rgba(37, 99, 235, 0.36);
            --bg: #0f1018;
            --surface-elevated: rgba(23, 23, 31, 0.88);
            --card: rgba(27, 27, 36, 0.88);
            --text: #f4eef6;
            --subtext: #d8bfd6;
            --muted: #b79ab5;
            --border: #332734;
            --ok: #4ade80;
            --ok-bg: rgba(19, 40, 27, 0.9);
            --no: #fb7185;
            --no-bg: rgba(43, 20, 26, 0.9);
        }

        * {
            box-sizing: border-box;
            -webkit-tap-highlight-color: rgba(29, 78, 216, 0.16);
        }

        body {
            margin: 0;
            font-family: Arial, Tahoma, "Segoe UI", sans-serif;
            font-size: 16.5px;
            line-height: 1.65;
            background: var(--bg);
            color: var(--text);
            overflow-x: hidden;
            transition: background 0.22s ease, color 0.22s ease, font-size 0.18s ease;
        }

        #meteor-canvas {
            position: fixed;
            inset: 0;
            width: 100%;
            height: 100%;
            z-index: 0;
            pointer-events: none;
            opacity: 0;
            transition: opacity 0.35s ease;
        }

        body.dark-theme #meteor-canvas {
            opacity: 1;
        }

        body:not(.dark-theme) #meteor-canvas {
            display: none;
        }

        #ice-trail-canvas {
            position: fixed;
            inset: 0;
            width: 100%;
            height: 100%;
            z-index: 20;
            pointer-events: none;
        }

        #cute-sparkle-layer {
            position: fixed;
            inset: 0;
            z-index: 25;
            pointer-events: none;
            overflow: hidden;
        }

        .cute-sparkle {
            position: absolute;
            font-size: 16px;
            line-height: 1;
            user-select: none;
            transform: translate(-50%, -50%) scale(0.7);
            animation: cutePopFloat 0.95s cubic-bezier(0.22, 1, 0.36, 1) forwards;
        }

        @keyframes cutePopFloat {
            0% {
                opacity: 0;
                transform: translate(-50%, -40%) scale(0.6) rotate(0deg);
            }

            25% {
                opacity: 1;
                transform: translate(calc(-50% + var(--dx, 0px) * 0.4), calc(-50% - 14px)) scale(1.12) rotate(12deg);
            }

            100% {
                opacity: 0;
                transform: translate(calc(-50% + var(--dx, 0px)), calc(-50% - 46px)) scale(0.85) rotate(-14deg);
            }
        }

        header,
        .teacher-ribbon,
        #prog,
        .nav-band,
        main,
        footer.global-footer {
            position: relative;
            z-index: 1;
        }

        body.projector-zoom {
            font-size: 19.5px;
        }

            body.projector-zoom .card h3 {
                font-size: 21px;
            }

            body.projector-zoom .sec-title-row h2 {
                font-size: 25.5px;
            }

        header {
            position: sticky;
            top: 0;
            z-index: 30;
            background: var(--pink-bar);
            color: var(--text);
            border-bottom: 2px solid var(--pink-bar-border);
            padding: 12px 18px;
            box-shadow: 0 4px 16px rgba(157, 43, 132, 0.09);
            backdrop-filter: blur(6px);
            -webkit-backdrop-filter: blur(6px);
        }

        .wrap-inner {
            max-width: 1060px;
            margin: auto;
        }

        .header-flex {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            align-items: center;
            justify-content: space-between;
        }

        .brand {
            display: flex;
            align-items: center;
            gap: 12px;
            min-width: 0;
            flex: 1 1 260px;
        }

        .unit-tag {
            background: var(--pink-main);
            color: var(--text);
            border: 1.5px solid var(--pink-deep);
            font-weight: 700;
            font-size: 13px;
            padding: 7px 12px;
            border-radius: 8px;
            letter-spacing: 0.05em;
            flex-shrink: 0;
        }

        header h1 {
            font-size: 17.5px;
            font-weight: 700;
            margin: 0;
            color: var(--text);
            line-height: 1.3;
        }

        header small {
            display: block;
            color: var(--subtext);
            font-size: 12.5px;
            font-weight: 400;
        }

        .controls {
            display: flex;
            align-items: center;
            gap: 8px;
            flex-wrap: wrap;
        }

        .timer-pill {
            display: inline-flex;
            align-items: center;
            background: var(--surface-elevated);
            border: 1.5px solid var(--pink-border);
            border-radius: 10px;
            padding: 3px 6px 3px 12px;
            min-height: 38px;
            box-shadow: 0 3px 8px rgba(157, 43, 132, 0.1);
            gap: 7px;
        }

        .timer-dot {
            width: 7px;
            height: 7px;
            border-radius: 999px;
            background: var(--pink-border);
            flex-shrink: 0;
            transition: background 0.2s ease, transform 0.2s ease;
        }

        .timer-pill.running .timer-dot {
            background: var(--blue-hover-border);
            transform: scale(1.18);
        }

        #tm {
            font-variant-numeric: tabular-nums;
            font-weight: 700;
            font-size: 14.5px;
            color: var(--text);
            letter-spacing: 0.03em;
            padding-right: 4px;
        }

        .timer-actions {
            display: inline-flex;
            align-items: center;
            gap: 4px;
            padding-left: 7px;
            border-left: 1px dashed var(--pink-border);
        }

        .timer-btn {
            width: 30px;
            height: 30px;
            min-height: 30px;
            padding: 0;
            border-radius: 7px;
            border: 1px solid transparent;
            background: var(--pink-soft);
            color: var(--pink-deep);
            box-shadow: none;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            font-size: 12.5px;
            line-height: 1;
        }

        button {
            font-family: Arial, Tahoma, "Segoe UI", sans-serif;
            font-size: 14px;
            font-weight: 700;
            border-radius: 8px;
            padding: 8px 14px;
            min-height: 38px;
            cursor: pointer;
            touch-action: manipulation;
            box-shadow: 0 3px 8px rgba(157, 43, 132, 0.12);
            transition: transform 0.22s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.22s cubic-bezier(0.22, 1, 0.36, 1), background 0.18s, border-color 0.18s, color 0.18s;
        }

            button:active {
                transform: translateY(-2px);
            }

        @media (hover: hover) {
            button:hover {
                transform: translateY(-5px);
                background: var(--blue-hover-bg);
                border-color: var(--blue-hover-border);
                color: var(--blue-hover-text);
                box-shadow: 0 10px 20px -4px var(--blue-hover-shadow), 0 4px 8px -2px rgba(29, 78, 216, 0.14);
            }

            .timer-btn:hover {
                transform: translateY(-3px);
                background: var(--blue-hover-bg);
                border-color: var(--blue-hover-border);
                color: var(--blue-hover-text);
                box-shadow: 0 6px 12px var(--blue-hover-shadow);
            }

            button:active {
                transform: translateY(-2px);
            }
        }

        .btn-sys {
            background: var(--surface-elevated);
            border: 1.5px solid var(--pink-border);
            color: var(--pink-deep);
        }

            .btn-sys.active-tool {
                background: var(--pink-main);
                color: var(--text);
                border-color: var(--pink-deep);
            }

        .btn-danger {
            background: var(--surface-elevated);
            border: 1.5px solid var(--no);
            color: var(--no);
        }

        .btn-danger-solid {
            background: var(--no);
            border: 1.5px solid transparent;
            color: #ffffff;
            box-shadow: 0 6px 14px rgba(190, 18, 60, 0.25);
        }

        .btn-icon {
            width: 38px;
            height: 38px;
            min-height: 38px;
            padding: 0;
            display: inline-flex;
            align-items: center;
            justify-content: center;
        }

            .btn-icon svg {
                width: 18px;
                height: 18px;
                fill: currentColor;
                flex-shrink: 0;
            }

        body.dark-theme .btn-sys.active-dark {
            background: var(--pink-main);
            color: var(--text);
            border-color: var(--pink-deep);
        }

        .btn-mini {
            padding: 5px 10px;
            min-height: 32px;
            font-size: 13px;
            border-radius: 7px;
        }

        .btn-pri {
            background: var(--pink-btn);
            border: 1.5px solid transparent;
            color: #ffffff;
            box-shadow: 0 6px 14px rgba(192, 57, 162, 0.28);
        }

        .teacher-ribbon {
            display: none;
            background: var(--pink-soft);
            border-bottom: 1.5px dashed var(--pink-border);
            padding: 9px 18px;
        }

        body:not(.student) .teacher-ribbon {
            display: block;
        }

        .teacher-ribbon-inner {
            display: flex;
            align-items: center;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 10px;
            font-size: 13.5px;
            color: var(--subtext);
        }

        .teacher-badge {
            font-weight: 700;
            color: var(--pink-deep);
        }

        #prog {
            height: 5px;
            background: var(--pink-tint);
            border-bottom: 1px solid var(--border);
        }

        #bar {
            height: 100%;
            width: 0;
            background: linear-gradient(90deg, #f1c0e8, #c039a2);
            transition: width 0.3s ease;
        }

        .nav-band {
            background: var(--surface-elevated);
            border-bottom: 1.5px solid var(--border);
            padding: 14px 18px;
        }

        nav {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 10px;
        }

            nav button {
                background: var(--card);
                border: 1.5px solid var(--border);
                color: var(--text);
                text-align: left;
                padding: 11px 14px;
                border-radius: 10px;
                display: flex;
                flex-direction: column;
                gap: 3px;
            }

                nav button span {
                    font-size: 14px;
                    line-height: 1.35;
                }

                nav button small {
                    font-size: 11px;
                    text-transform: uppercase;
                    letter-spacing: 0.05em;
                    color: var(--muted);
                    font-weight: 700;
                }

        @media (hover: hover) {
            nav button:hover small {
                color: var(--blue-hover-text);
            }
        }

        nav button.on {
            background: var(--pink-main);
            color: var(--text);
            border-color: var(--pink-deep);
            box-shadow: 0 6px 16px rgba(157, 43, 132, 0.22);
        }

            nav button.on small {
                color: var(--pink-deep);
            }

        .sec {
            display: none;
            padding: 24px 18px 28px;
            animation: fadeSlideIn 0.26s cubic-bezier(0.22, 1, 0.36, 1);
        }

            .sec.on {
                display: block;
            }

        @keyframes fadeSlideIn {
            from {
                opacity: 0;
                transform: translateY(8px);
            }

            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .sec-title-row {
            display: flex;
            align-items: center;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 10px;
            margin-bottom: 20px;
            padding-bottom: 10px;
            border-bottom: 1.5px dashed var(--border);
        }

            .sec-title-row h2 {
                margin: 0;
                font-size: 22px;
                font-weight: 700;
                color: var(--text);
            }

        .badge-time {
            padding: 5px 14px;
            border-radius: 999px;
            font-size: 13px;
            font-weight: 700;
            background: var(--pink-main);
            color: var(--text);
            border: 1.5px solid var(--pink-border);
        }

        .card {
            background: var(--card);
            border-radius: 14px;
            padding: 22px;
            margin-bottom: 20px;
            border: 1.5px solid var(--border);
            border-left: 6px solid var(--pink-deep);
            box-shadow: 0 6px 18px rgba(157, 43, 132, 0.05);
        }

            .card h3 {
                margin: 0 0 6px;
                font-size: 18px;
                font-weight: 700;
                color: var(--pink-deep);
            }

        .inst {
            margin: 0 0 16px;
            font-size: 14.5px;
            color: var(--muted);
        }

        .passage-box {
            padding: 16px 18px;
            border-radius: 12px;
            background: var(--pink-soft);
            border: 1.5px dashed var(--pink-border);
            margin-bottom: 14px;
            line-height: 1.78;
        }

            .passage-box h4 {
                margin: 0 0 8px;
                color: var(--pink-deep);
                font-size: 16.5px;
            }

            .passage-box p {
                margin: 8px 0;
            }

        .v-hl {
            border-bottom: 2px dashed var(--pink-deep);
            color: var(--pink-deep);
            font-weight: 700;
            cursor: help;
            padding: 0 2px;
            border-radius: 4px;
            transition: background 0.16s ease;
        }

            .v-hl:hover {
                background: var(--pink-main);
            }

        .fc-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
            gap: 12px;
            margin-bottom: 10px;
        }

        .fc {
            perspective: 900px;
            height: 195px;
            cursor: pointer;
            user-select: none;
        }

        .fc-inner {
            position: relative;
            width: 100%;
            height: 100%;
            transition: transform 0.48s cubic-bezier(0.22, 1, 0.36, 1);
            transform-style: preserve-3d;
        }

        .fc.flip .fc-inner {
            transform: rotateY(180deg);
        }

        @media (hover: hover) {
            .fc:hover .fc-front,
            .fc:hover .fc-back {
                border-color: var(--blue-hover-border);
                box-shadow: 0 10px 20px -4px var(--blue-hover-shadow);
            }
        }

        .fc-front,
        .fc-back {
            position: absolute;
            inset: 0;
            backface-visibility: hidden;
            -webkit-backface-visibility: hidden;
            border-radius: 12px;
            padding: 14px;
            border: 1.5px solid var(--pink-border);
            background: var(--surface-elevated);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            transition: border-color 0.2s, box-shadow 0.2s;
        }

        .fc-back {
            transform: rotateY(180deg);
            background: var(--pink-soft);
            justify-content: flex-start;
            align-items: flex-start;
            text-align: left;
            font-size: 13.5px;
            line-height: 1.45;
            overflow-y: auto;
        }

        .fc-word {
            font-size: 19px;
            font-weight: 700;
            color: var(--pink-deep);
        }

        .fc-ipa {
            font-size: 13.5px;
            color: var(--muted);
            margin-top: 2px;
        }

        .fc-pos {
            font-size: 12px;
            font-weight: 700;
            color: var(--subtext);
            background: var(--pink-tint);
            padding: 2px 8px;
            border-radius: 999px;
            margin-top: 5px;
        }

        .fc-spk {
            margin-top: 8px;
            width: 34px;
            height: 34px;
            min-height: 34px;
            padding: 0;
            border-radius: 999px;
            border: 1.5px solid var(--pink-border);
            background: var(--pink-soft);
            color: var(--pink-deep);
            display: inline-flex;
            align-items: center;
            justify-content: center;
            font-size: 15px;
            box-shadow: none;
        }

        .fc-syn {
            color: var(--pink-deep);
            font-weight: 700;
            margin: 4px 0;
        }

        .ext-table {
            width: 100%;
            border-collapse: collapse;
            margin: 12px 0;
            font-size: 14.5px;
        }

            .ext-table th,
            .ext-table td {
                border: 1.5px solid var(--border);
                padding: 10px 12px;
                text-align: left;
                vertical-align: top;
            }

            .ext-table th {
                background: var(--pink-soft);
                color: var(--pink-deep);
                font-weight: 700;
            }

        .lab-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 12px;
            margin: 12px 0;
        }

        .lab-field {
            display: flex;
            flex-direction: column;
            gap: 5px;
            font-size: 13.5px;
            font-weight: 700;
            color: var(--subtext);
        }

        .lab-out {
            padding: 14px 16px;
            border-radius: 10px;
            background: var(--pink-soft);
            border: 1.5px dashed var(--pink-deep);
            font-size: 15.5px;
            margin-top: 10px;
        }

        ol.items {
            padding-left: 22px;
            margin: 0;
        }

            ol.items li {
                padding: 13px 14px;
                margin: 10px 0;
                border-radius: 10px;
                background: var(--surface-elevated);
                border: 1.5px solid var(--border);
                overflow-wrap: break-word;
                transition: background 0.18s ease, border-color 0.18s ease;
            }

                ol.items li.ok {
                    border-color: var(--ok);
                    background: var(--ok-bg);
                }

                ol.items li.bad {
                    border-color: var(--no);
                    background: var(--no-bg);
                }

        .dd-box {
            position: relative;
            display: inline-flex;
            vertical-align: middle;
            margin: 4px 6px;
            z-index: 5;
            max-width: 100%;
        }

            .dd-box.open {
                z-index: 50;
            }

        .dd-trigger {
            display: inline-flex;
            align-items: center;
            justify-content: space-between;
            gap: 10px;
            min-width: 185px;
            max-width: min(460px, calc(100vw - 56px));
            min-height: 38px;
            height: auto;
            padding: 7px 12px;
            border-radius: 8px;
            background: var(--pink-soft);
            color: var(--text);
            border: 1.5px dashed var(--pink-deep);
            box-shadow: 0 3px 8px rgba(157, 43, 132, 0.1);
            font-family: Arial, Tahoma, "Segoe UI", sans-serif;
            font-size: 15px;
            line-height: 1.4;
            font-weight: 700;
            cursor: pointer;
            touch-action: manipulation;
            text-align: left;
        }

            .dd-trigger.has-val {
                border-style: solid;
                background: var(--pink-main);
                border-color: var(--pink-deep);
                color: var(--text);
            }

        @media (hover: hover) {
            .dd-trigger:hover {
                transform: translateY(-5px);
                background: var(--blue-hover-bg);
                border-color: var(--blue-hover-border);
                color: var(--blue-hover-text);
                box-shadow: 0 10px 20px -4px var(--blue-hover-shadow);
            }

                .dd-trigger:hover .dd-caret {
                    color: var(--blue-hover-border);
                }
        }

        .dd-text {
            overflow-wrap: break-word;
            word-break: break-word;
        }

        .dd-caret {
            font-size: 11px;
            color: var(--pink-deep);
            flex-shrink: 0;
            transition: transform 0.2s ease, color 0.18s ease;
        }

        .dd-box.open .dd-caret {
            transform: rotate(180deg);
        }

        .dd-panel {
            position: absolute;
            top: calc(100% + 6px);
            left: 0;
            min-width: max(100%, 240px);
            width: max-content;
            max-width: min(460px, calc(100vw - 36px));
            max-height: 390px;
            overflow-y: auto;
            -webkit-overflow-scrolling: touch;
            background: var(--card);
            border: 1.5px dashed var(--pink-deep);
            border-radius: 10px;
            padding: 6px 8px;
            box-shadow: 0 14px 28px rgba(0, 0, 0, 0.28);
            display: none;
            flex-direction: column;
            animation: panelPop 0.14s ease;
        }

        .dd-box.drop-up .dd-panel {
            top: auto;
            bottom: calc(100% + 6px);
        }

        .dd-box.open .dd-panel {
            display: flex;
        }

        @keyframes panelPop {
            from {
                opacity: 0;
                transform: translateY(-3px);
            }

            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .dd-choice {
            display: flex;
            align-items: center;
            justify-content: flex-start;
            min-height: auto;
            height: auto;
            padding: 9px 11px;
            border-radius: 6px;
            background: var(--card);
            border: none;
            border-bottom: 1px dashed var(--pink-border);
            color: var(--text);
            font-family: Arial, Tahoma, "Segoe UI", sans-serif;
            font-size: 14.5px;
            line-height: 1.45;
            font-weight: 700;
            cursor: pointer;
            touch-action: manipulation;
            text-align: left;
            white-space: normal;
            overflow-wrap: break-word;
            box-shadow: none;
            transition: background 0.12s, color 0.12s;
        }

            .dd-choice:last-child {
                border-bottom: none;
            }

            .dd-choice:hover {
                background: var(--blue-hover-bg);
                color: var(--blue-hover-text);
                transform: none;
                box-shadow: none;
            }

            .dd-choice.active {
                background: var(--pink-main);
                color: var(--text);
            }

        li input[type="text"],
        .pin-input {
            min-height: 38px;
            text-align: center;
            border-radius: 8px;
            padding: 6px 10px;
            font-family: Arial, Tahoma, "Segoe UI", sans-serif;
            font-size: 15px;
            font-weight: 700;
            background: var(--card);
            color: var(--text);
            border: 1.5px solid var(--pink-border);
        }

        li input[type="text"] {
            width: min(16em, 100%);
            margin: 4px;
        }

        .pin-input {
            width: 100%;
            letter-spacing: 0.25em;
        }

            li input[type="text"]:focus,
            .pin-input:focus,
            textarea:focus {
                outline: none;
                border-color: var(--blue-hover-border);
                box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.25);
            }

        .pin-error {
            margin: -10px 0 14px;
            font-size: 13px;
            font-weight: 700;
            color: var(--no);
            min-height: 18px;
        }

        .bank {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            padding: 13px;
            border-radius: 10px;
            background: var(--pink-soft);
            border: 1.5px dashed var(--pink-border);
            margin-bottom: 14px;
        }

        .chip {
            padding: 7px 14px;
            min-height: 36px;
            display: inline-flex;
            align-items: center;
            border-radius: 8px;
            font-size: 14px;
            font-weight: 700;
            cursor: pointer;
            user-select: none;
            touch-action: manipulation;
            background: var(--card);
            color: var(--text);
            border: 1.5px solid var(--pink-border);
            box-shadow: 0 3px 8px rgba(157, 43, 132, 0.12);
            transition: transform 0.2s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.2s cubic-bezier(0.22, 1, 0.36, 1), background 0.18s, border-color 0.18s, color 0.18s;
        }

        @media (hover: hover) {
            .chip:hover {
                transform: translateY(-5px);
                background: var(--blue-hover-bg);
                border-color: var(--blue-hover-border);
                color: var(--blue-hover-text);
                box-shadow: 0 10px 18px var(--blue-hover-shadow);
            }
        }

        .chip.sel {
            background: var(--pink-main);
            border-color: var(--pink-deep);
            color: var(--text);
        }

        .slot {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            min-width: 10em;
            min-height: 34px;
            text-align: center;
            padding: 4px 10px;
            border: 1.5px dashed var(--pink-deep);
            border-radius: 8px;
            background: var(--card);
            color: var(--muted);
            font-size: 14px;
            font-weight: 700;
            cursor: pointer;
            touch-action: manipulation;
            margin: 0 6px 4px 0;
            transition: transform 0.2s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.2s cubic-bezier(0.22, 1, 0.36, 1), background 0.18s, border-color 0.18s, color 0.18s;
        }

        @media (hover: hover) {
            .slot:hover {
                transform: translateY(-4px);
                background: var(--blue-hover-bg);
                border-color: var(--blue-hover-border);
                color: var(--blue-hover-text);
                box-shadow: 0 8px 16px var(--blue-hover-shadow);
            }
        }

        .slot.f {
            border-style: solid;
            background: var(--pink-main);
            color: var(--text);
        }

        .q {
            font-weight: 700;
            margin-bottom: 8px;
        }

        .chs label {
            display: flex;
            align-items: center;
            gap: 10px;
            padding: 10px 12px;
            min-height: 42px;
            margin: 6px 0;
            border-radius: 8px;
            background: var(--card);
            border: 1.5px solid var(--border);
            cursor: pointer;
            font-size: 15px;
            touch-action: manipulation;
            transition: transform 0.2s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.2s cubic-bezier(0.22, 1, 0.36, 1), background 0.18s, border-color 0.18s, color 0.18s;
        }

        @media (hover: hover) {
            .chs label:hover {
                transform: translateY(-4px);
                border-color: var(--blue-hover-border);
                background: var(--blue-hover-bg);
                color: var(--blue-hover-text);
                box-shadow: 0 8px 16px var(--blue-hover-shadow);
            }
        }

        textarea {
            width: 100%;
            min-height: 108px;
            border-radius: 10px;
            padding: 12px 14px;
            resize: vertical;
            font-family: Arial, Tahoma, "Segoe UI", sans-serif;
            font-size: 15px;
            background: var(--surface-elevated);
            color: var(--text);
            border: 1.5px solid var(--pink-border);
        }

        .ee {
            font-size: 13.5px;
            margin-top: 8px;
            padding-top: 7px;
            border-top: 1px dashed var(--pink-border);
            color: var(--muted);
        }

        .row {
            display: flex;
            align-items: center;
            justify-content: space-between;
            flex-wrap: wrap;
            margin-top: 16px;
            gap: 10px;
        }

        .btn-group {
            display: flex;
            gap: 8px;
            flex-wrap: wrap;
        }

        .sc {
            font-weight: 700;
            font-size: 15px;
            color: var(--pink-deep);
        }

        .tn {
            border: 1.5px dashed var(--pink-deep);
            border-radius: 10px;
            padding: 14px 18px;
            margin-bottom: 20px;
            background: var(--pink-soft);
            font-size: 14.5px;
        }

            .tn summary {
                cursor: pointer;
                font-weight: 700;
                color: var(--pink-deep);
            }

            .tn p {
                margin: 8px 0 0;
            }

        body.student .tn,
        body.student .tchr {
            display: none;
        }

        body.student li.bad .tchr.show-wrong {
            display: block;
        }

        .foot-flex {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 12px;
            margin-top: 24px;
        }

        .global-footer {
            padding: 18px 18px 48px;
        }

        .global-footer-box {
            display: flex;
            align-items: center;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 12px;
            padding: 16px 20px;
            border-radius: 12px;
            border: 1.5px dashed var(--pink-border);
            background: var(--pink-soft);
        }

        .global-footer-info {
            font-size: 13.5px;
            color: var(--muted);
        }

        .modal-backdrop {
            position: fixed;
            inset: 0;
            z-index: 100;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 18px;
            background: rgba(18, 12, 20, 0.52);
            backdrop-filter: blur(4px);
            -webkit-backdrop-filter: blur(4px);
            opacity: 0;
            visibility: hidden;
            transition: opacity 0.24s cubic-bezier(0.22, 1, 0.36, 1), visibility 0.24s cubic-bezier(0.22, 1, 0.36, 1);
        }

            .modal-backdrop.open {
                opacity: 1;
                visibility: visible;
            }

        .modal-card {
            width: min(440px, 100%);
            background: var(--card);
            color: var(--text);
            border: 1.5px solid var(--pink-border);
            border-left: 6px solid var(--no);
            border-radius: 16px;
            padding: 22px 24px;
            box-shadow: 0 24px 48px rgba(0, 0, 0, 0.28);
            transform: translateY(14px) scale(0.97);
            transition: transform 0.26s cubic-bezier(0.22, 1, 0.36, 1);
        }

            .modal-card.pin-card {
                border-left-color: var(--pink-deep);
            }

        .modal-backdrop.open .modal-card {
            transform: translateY(0) scale(1);
        }

        .modal-title {
            margin: 0 0 8px;
            font-size: 18px;
            font-weight: 700;
            color: var(--text);
        }

        .modal-desc {
            margin: 0 0 16px;
            font-size: 14.5px;
            line-height: 1.6;
            color: var(--muted);
        }

        .modal-actions {
            display: flex;
            justify-content: flex-end;
            gap: 10px;
            flex-wrap: wrap;
        }

        .toast-notice {
            position: fixed;
            right: 20px;
            bottom: 22px;
            z-index: 110;
            padding: 11px 16px;
            border-radius: 10px;
            background: var(--pink-main);
            color: var(--text);
            border: 1.5px solid var(--pink-deep);
            font-size: 14px;
            font-weight: 700;
            box-shadow: 0 12px 26px rgba(0, 0, 0, 0.22);
            opacity: 0;
            transform: translateY(14px);
            pointer-events: none;
            transition: opacity 0.24s cubic-bezier(0.22, 1, 0.36, 1), transform 0.24s cubic-bezier(0.22, 1, 0.36, 1);
        }

            .toast-notice.show {
                opacity: 1;
                transform: translateY(0);
            }

        .vtip-float {
            position: fixed;
            z-index: 95;
            background: var(--card);
            color: var(--text);
            border: 1.5px dashed var(--pink-deep);
            padding: 8px 12px;
            border-radius: 10px;
            max-width: 280px;
            font-size: 13.5px;
            font-weight: 700;
            box-shadow: 0 10px 22px rgba(0, 0, 0, 0.2);
            display: none;
            pointer-events: none;
        }

        @media (prefers-reduced-motion: reduce) {
            #meteor-canvas,
            #ice-trail-canvas,
            .cute-sparkle,
            .modal-backdrop,
            .modal-card,
            .toast-notice,
            .sec,
            .fc-inner {
                animation: none;
                transition: none;
            }
        }

        @media (max-width: 860px) {
            nav {
                grid-template-columns: repeat(2, 1fr);
                gap: 8px;
            }
        }

        @media (max-width: 640px) {
            .card {
                padding: 18px 16px;
            }

            .dd-box {
                display: flex;
                margin: 8px 0;
            }

            .dd-trigger {
                width: 100%;
                max-width: 100%;
            }

            .dd-panel {
                left: 0;
                right: 0;
                width: 100%;
                max-width: 100%;
            }
        }
    </style>
</head>
<body class="student">
    <canvas id="meteor-canvas" aria-hidden="true"></canvas>
    <canvas id="ice-trail-canvas" aria-hidden="true"></canvas>
    <div id="cute-sparkle-layer" aria-hidden="true"></div>
    <div id="vtip" class="vtip-float"></div>

    <header>
        <div class="wrap-inner header-flex">
            <div class="brand">
                <span class="unit-tag">🪶 UNIT 9</span>
                <div>
                    <h1>Form and Function · Pathways 2 R&amp;W</h1>
                    <small>✨ Explore the Theme, Reading 1 (Feathers), Flying Reptiles &amp; Biomimicry</small>
                </div>
            </div>

            <div class="controls">
                <div id="timer-box" class="timer-pill">
                    <span class="timer-dot" aria-hidden="true"></span>
                    <span id="tm">00:00</span>
                    <span class="timer-actions">
                        <button id="t1" class="timer-btn" type="button" title="Start / Pause" aria-label="Start or pause timer">▶</button>
                        <button id="t2" class="timer-btn" type="button" title="Reset timer" aria-label="Reset timer">↻</button>
                    </span>
                </div>

                <button id="dark-btn" class="btn-sys btn-icon" type="button" title="Switch to dark mode" aria-label="Switch to dark mode"></button>
                <button id="mode" class="btn-pri" type="button">🔒 Teacher Mode</button>
            </div>
        </div>
    </header>

    <div class="teacher-ribbon">
        <div class="wrap-inner teacher-ribbon-inner">
            <div><span class="teacher-badge">👩‍🏫 TEACHER MODE:</span> Classroom notes, answer keys, and quick-reveal controls are active.</div>
            <div class="btn-group">
                <button id="zoom-btn" class="btn-sys btn-mini" type="button">🔍 Projector Zoom: Off</button>
                <button id="reveal-all-btn" class="btn-sys btn-mini" type="button">✅ Reveal Section Answers</button>
            </div>
        </div>
    </div>

    <div id="prog"><div id="bar"></div></div>

    <div class="nav-band">
        <div class="wrap-inner">
            <nav id="nav"></nav>
        </div>
    </div>

    <main id="main"></main>

    <footer class="global-footer">
        <div class="wrap-inner">
            <div class="global-footer-box">
                <div class="global-footer-info">
                    🎲 Choices are shuffled and progress is saved automatically.
                </div>
                <button id="reset-all-btn" class="btn-danger" type="button">🗑️ Reset All</button>
            </div>
        </div>
    </footer>

    <div id="pin-modal" class="modal-backdrop" role="dialog" aria-modal="true" aria-labelledby="pin-modal-title" aria-describedby="pin-modal-desc">
        <div class="modal-card pin-card">
            <h2 id="pin-modal-title" class="modal-title">🔐 Enter Teacher PIN</h2>
            <p id="pin-modal-desc" class="modal-desc">
                Enter the PIN code to unlock <strong>Teacher Mode</strong>.
            </p>
            <input id="pin-input" class="pin-input" type="password" inputmode="numeric" maxlength="12" placeholder="••••" autocomplete="off">
            <div id="pin-error" class="pin-error" role="alert"></div>
            <div class="modal-actions">
                <button id="cancel-pin-btn" class="btn-sys" type="button">Cancel</button>
                <button id="confirm-pin-btn" class="btn-pri" type="button">🔓 Unlock</button>
            </div>
        </div>
    </div>

    <div id="reset-modal" class="modal-backdrop" role="dialog" aria-modal="true" aria-labelledby="reset-modal-title" aria-describedby="reset-modal-desc">
        <div class="modal-card">
            <h2 id="reset-modal-title" class="modal-title">⚠️ Reset all exercises?</h2>
            <p id="reset-modal-desc" class="modal-desc">
                This will clear all saved answers, reshuffle option order, and reset the timer back to <strong>00:00</strong>.
            </p>
            <div class="modal-actions">
                <button id="cancel-reset-btn" class="btn-sys" type="button">Cancel</button>
                <button id="confirm-reset-btn" class="btn-danger-solid" type="button">🗑️ Reset Everything</button>
            </div>
        </div>
    </div>

    <div id="toast" class="toast-notice" role="status" aria-live="polite"></div>

    <script>
            const STORAGE_KEY = "pathways2_unit9_en_aligned_v1";
            const TEACHER_PIN = "1234";
            let memoryFallback = {};

            const MOON_ICON = `<svg viewBox="0 0 24 24" aria-hidden="true"><path d="M20.354 15.354A9 9 0 0 1 8.646 3.646 9.003 9.003 0 0 0 12 21a9.003 9.003 0 0 0 8.354-5.646Z"/></svg>`;
            const SUN_ICON = `<svg viewBox="0 0 24 24" aria-hidden="true"><circle cx="12" cy="12" r="4.5"/><path d="M12 2.5v2.5M12 19v2.5M4.93 4.93l1.77 1.77M17.3 17.3l1.77 1.77M2.5 12H5M19 12h2.5M4.93 19.07l1.77-1.77M17.3 6.7l1.77-1.77" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" fill="none"/></svg>`;

            const VOCAB_CARDS = [
              { w: "evolve", ipa: "/ɪˈvɑːlv/", pos: "v.", def: "to develop gradually, often into a better or more advanced state", syn: "develop, adapt over time", ex: "Over millions of years, certain reptiles evolved feather-like structures." },
              { w: "characteristic", ipa: "/ˌkærəktəˈrɪstɪk/", pos: "n.", def: "a feature or quality that makes a person, thing, or group different from others", syn: "trait, feature, attribute", ex: "Hollow bones are a key characteristic of modern flying birds." },
              { w: "theory", ipa: "/ˈθɪəri/", pos: "n.", def: "an idea or set of ideas that is intended to explain something", syn: "hypothesis, explanation", ex: "One theory suggests feathers first kept prehistoric animals warm." },
              { w: "evidence", ipa: "/ˈevɪdəns/", pos: "n.", def: "anything that you see, experience, read, or are told that helps prove something", syn: "proof, data, indicators", ex: "Fossil imprints provide strong evidence of pigment sacs in ancient feathers." },
              { w: "layer", ipa: "/ˈleɪər/", pos: "n.", def: "a quantity of material that covers something or is between two other things", syn: "coat, covering, stratum", ex: "Down feathers trap a warm layer of air close to a bird's skin." },
              { w: "display", ipa: "/dɪˈspleɪ/", pos: "n.", def: "an arrangement of things or a show meant to be seen by others", syn: "exhibition, showcase", ex: "Male birds of paradise perform colorful feather displays to attract mates." },
              { w: "attract", ipa: "/əˈtrækt/", pos: "v.", def: "to draw interest, attention, or a mate through appearance or behavior", syn: "draw, appeal to, lure", ex: "Bright tail patterns help a peacock attract a partner." },
              { w: "flexible", ipa: "/ˈfleksəbl/", pos: "adj.", def: "able to bend easily without breaking", syn: "bendable, supple, adaptable", ex: "Flight feathers are stiff on one edge and flexible on the other." },
              { w: "clue", ipa: "/kluː/", pos: "n.", def: "a piece of information that helps you find the answer to a problem or mystery", syn: "hint, sign, indicator", ex: "A movable wrist bone gave scientists a clue about early wing folding." },
              { w: "advantage", ipa: "/ədˈvæntɪdʒ/", pos: "n.", def: "a benefit or gain that improves chances of survival or success", syn: "benefit, edge, asset", ex: "Gliding gives forest animals an advantage when escaping predators." },
              { w: "escape", ipa: "/ɪˈskeɪp/", pos: "v.", def: "to succeed in getting away from something or someone", syn: "evade, flee, get away", ex: "Flying fish launch out of the water to escape larger predators." },
              { w: "prey", ipa: "/preɪ/", pos: "n.", def: "an animal that is hunted by other animals for food", syn: "quarry, hunted animal", ex: "Small forest lizards are common prey for tree snakes and hawks." }
            ];

            const SECTIONS = [
              {
                id: "part1",
                step: "🌿 Part 1",
                title: "Think, Discuss & Explore the Theme",
                min: "20 min",
                cards: [
                  {
                    id: "c_p1_warmup",
                    title: "💭 1.1 Think & Discuss: Form and Function",
                    inst: "Discuss the opening questions with a partner and write your notes below.",
                    type: "essay",
                    placeholder: "1. Why do some animals have fur, skin, or scales?\n2. What man-made objects or machines were inspired by nature?",
                    sample: "Sample ideas: 1. Fur keeps animals warm and provides camouflage; scales protect against abrasion and water loss. 2. Bullet train noses inspired by kingfisher beaks; wings inspired by bird aerodynamics."
                  },
                  {
                    id: "c_p1_explore",
                    title: "🦎 1.2 Explore the Theme: Animal Adaptation",
                    inst: "Classify each adaptation as a Physical adaptation or a Behavioral adaptation.",
                    type: "select",
                    items: [
                      { q: "1. A desert plant that can store its own water inside thick stems → ___", opts: ["-- Select adaptation type --", "Physical adaptation", "Behavioral adaptation"], ans: "Physical adaptation", exp: "Water-storing tissue is a structural body feature (physical adaptation)." },
                      { q: "2. Gray whales migrating thousands of miles to warm waters and feeding grounds → ___", opts: ["-- Select adaptation type --", "Physical adaptation", "Behavioral adaptation"], ans: "Behavioral adaptation", exp: "Seasonal migration is an inherited behavior (behavioral adaptation)." },
                      { q: "3. A species blending in with its surroundings using camouflage → ___", opts: ["-- Select adaptation type --", "Physical adaptation", "Behavioral adaptation"], ans: "Physical adaptation", exp: "Camouflage coloration/body pattern is a physical adaptation for avoiding predators." }
                    ]
                  },
                  {
                    id: "c_p1_vocab",
                    title: "🔤 1.3 Words in Blue: Definition Match",
                    inst: "Type the correct target word (evolve / theory / characteristics) to match each definition.",
                    type: "fill",
                    items: [
                      { q: "1. (v.) To develop gradually, often into a better or more advanced state: ___", ans: ["evolve"], exp: "evolve (v.): to develop gradually over generations." },
                      { q: "2. (n.) An idea or set of ideas that is intended to explain something: ___", ans: ["theory"], exp: "theory (n.): an idea or explanation based on evidence." },
                      { q: "3. (n., pl.) Features or qualities that make a person, thing, or group different from others: ___", ans: ["characteristics"], exp: "characteristics (n.): distinguishing traits or features." }
                    ]
                  }
                ],
                note: "Review 'Animal adaptation': inherited mutations can become normal characteristics of a species, divided into physical adaptations (body traits) and behavioral adaptations (actions/instincts)."
              },
              {
                id: "part2",
                step: "📖 Part 2",
                title: "Reading 1: What Are Feathers For?",
                min: "35 min",
                flashcards: VOCAB_CARDS,
                passage: {
                  title: "📜 Reading 1: What Are Feathers For? (Pathways 2, Unit 9)",
                  paragraphs: [
                    "<b>A.</b> Paleontologists have found fossils of a 125-million-year-old theropod dinosaur with a thin <span class='v-hl' data-tip='layer (n.): a covering or sheet of material'>layer</span> of hair-like filaments on its back—<span class='v-hl' data-tip='evidence (n.): facts or signs that help prove something'>evidence</span> of primitive feathers that <span class='v-hl' data-tip='evolve (v.): develop gradually over generations'>evolved</span> long before modern birds.",
                    "<b>B. Insulation:</b> Some paleontologists speculate that feathers began as insulation. Fossils of theropods with front limbs spread over nests suggest they kept young warm, just as modern birds keep a soft layer of down feathers close to their bodies.",
                    "<b>C. Attraction:</b> Another <span class='v-hl' data-tip='theory (n.): an explanation intended to explain something'>theory</span> is that feathers evolved for <span class='v-hl' data-tip='display (n.): an arrangement or show meant to be seen'>display</span>. Peacocks spread colorful tails to <span class='v-hl' data-tip='attract (v.): draw attention or a mate'>attract</span> mates, and fossilized pigment sacs called <i>melanosomes</i> show ancient feathers had color too.",
                    "<b>D. Flight:</b> Modern flight feathers are <span class='v-hl' data-tip='flexible (adj.): able to bend easily without breaking'>flexible</span> on one side and stiff on the other, helping create lift. While 150-million-year-old <i>Anchiornis</i> had symmetrical feathers and probably could not fly, a movable wrist bone gave it a key <span class='v-hl' data-tip='advantage (n.): a benefit or gain'>advantage</span> for folding its arms—a <span class='v-hl' data-tip='characteristic (n.): a distinguishing feature'>characteristic</span> shared with modern birds."
                  ]
                },
                cards: [
                  {
                    id: "c_p2_subheads",
                    title: "🧭 2.1 Predicting & Skimming Subheads",
                    inst: "Match each subhead from the reading with how feathers serve that function.",
                    type: "select",
                    items: [
                      { q: "1. Subhead 'Insulation' → ___", opts: ["-- Select function --", "Trap body heat to keep animals warm", "Use bright colors or patterns to draw mates", "Shape and arrange feathers for lift and gliding"], ans: "Trap body heat to keep animals warm", exp: "Insulation keeps body heat in, as seen with down feathers or theropods covering nests." },
                      { q: "2. Subhead 'Attraction' → ___", opts: ["-- Select function --", "Trap body heat to keep animals warm", "Use bright colors or patterns to draw mates", "Shape and arrange feathers for lift and gliding"], ans: "Use bright colors or patterns to draw mates", exp: "Attraction involves visual displays and color (such as melanosomes and tail displays) to attract mates." },
                      { q: "3. Subhead 'Flight' → ___", opts: ["-- Select function --", "Trap body heat to keep animals warm", "Use bright colors or patterns to draw mates", "Shape and arrange feathers for lift and gliding"], ans: "Shape and arrange feathers for lift and gliding", exp: "Flight relates to wing/feather structure, lift, and folding/gliding mechanics." }
                    ]
                  },
                  {
                    id: "c_p2_chips",
                    title: "🧩 2.2 Building Vocabulary (Exercise A)",
                    inst: "Pick a word from the bank, then tap a blank slot to place it (one extra word is included).",
                    type: "chips",
                    chips: ["evidence", "layer", "flexible", "advantage", "clue", "display", "attract"],
                    items: [
                      { q: "1. Fossils provide ___ that primitive feathers existed millions of years ago.", slot: "evidence" },
                      { q: "2. A soft ___ of feathers helps birds stay warm in cold weather.", slot: "layer" },
                      { q: "3. Flight feathers are stiff on one side and ___ on the other.", slot: "flexible" },
                      { q: "4. Bright colors and patterns help male birds ___ a mate.", slot: "attract" },
                      { q: "5. A small wrist bone gave scientists a ___ about how early wings folded.", slot: "clue" },
                      { q: "6. Gliding gives forest animals an ___ when escaping predators.", slot: "advantage" }
                    ]
                  },
                  {
                    id: "c_p2_comp",
                    title: "🎯 2.3 Understanding the Reading",
                    inst: "Select the best answer for each comprehension question.",
                    type: "mcq",
                    items: [
                      {
                        q: "1. What is the main idea of the reading passage?",
                        opts: [
                          "Feathers mainly evolved for warmth rather than flight.",
                          "Feathers evolved because they perform several functions, including insulation, attraction, and flight.",
                          "Only modern birds have feathers with distinct colors and shapes."
                        ],
                        ans: 1,
                        exp: "The passage explains that feathers evolved for multiple functions—insulation, attraction, and flight."
                      },
                      {
                        q: "2. What did melanosomes in theropod fossils show?",
                        opts: [
                          "Ancient feathers contained pigment sacs that gave them color.",
                          "Theropods could fly nonstop across oceans.",
                          "Fossil feathers were made of solid metal."
                        ],
                        ans: 0,
                        exp: "Melanosomes are microscopic pigment sacs that give feathers their color."
                      },
                      {
                        q: "3. Why could Anchiornis probably not fly well?",
                        opts: [
                          "Its feathers were symmetrical on both sides rather than asymmetrical for lift.",
                          "It had no feathers on its arms or tail.",
                          "It lived exclusively underwater."
                        ],
                        ans: 0,
                        exp: "Asymmetrical feathers help generate lift in modern flying birds."
                      }
                    ]
                  },
                  {
                    id: "c_p2_theory",
                    title: "🔎 2.4 Reading Skill: Theories vs. Facts",
                    inst: "Decide whether each statement is a Fact or a Theory.",
                    type: "select",
                    items: [
                      { q: "1. Fossils of a 125-million-year-old theropod show a thin layer of filaments on its back. → ___", opts: ["-- Select --", "Fact", "Theory"], ans: "Fact", exp: "Directly observed in physical fossil specimens." },
                      { q: "2. Some paleontologists speculate that feathers began as a kind of insulation. → ___", opts: ["-- Select --", "Fact", "Theory"], ans: "Theory", exp: "Uses the hedging verb 'speculate' to present an explanatory hypothesis." },
                      { q: "3. Researchers suggest that Microraptor gui may have glided from tree to tree. → ___", opts: ["-- Select --", "Fact", "Theory"], ans: "Theory", exp: "Uses 'suggest' and 'may have' to state a theory." },
                      { q: "4. Melanosomes are microscopic pigment sacs that give feathers their color. → ___", opts: ["-- Select --", "Fact", "Theory"], ans: "Fact", exp: "Established biological fact." }
                    ]
                  }
                ],
                note: "Highlight hedging/theory clues (speculate, suggest, theorize, believe, may/might, probably) versus direct fossil evidence/facts."
              },
              {
                id: "part3",
                step: "🎬 Part 3",
                title: "Video: Flying Reptiles",
                min: "25 min",
                passage: {
                  title: "🦎 Before Viewing: Gliding Animals",
                  paragraphs: [
                    "Several animals without wings travel through the air by gliding. <b>Flying squirrels</b> stretch a flap of skin between their front and back paws like a parachute and use their tails to steer. <b>Flying fish</b> beat their tails rapidly to <span class='v-hl' data-tip='launch (v.): send something into the air'>launch</span> out of the water and spread wide fins to <span class='v-hl' data-tip='escape (v.): get away from something or someone'>escape</span> predators.",
                    "In rainforests, gliding is also seen in the <b>Draco lizard</b> and the <b>paradise tree snake</b>, which hunts <span class='v-hl' data-tip='prey (n.): an animal hunted for food'>prey</span> among the trees."
                  ]
                },
                cards: [
                  {
                    id: "c_p3_vocab",
                    title: "🔤 3.1 Before Viewing: Vocabulary in Context",
                    inst: "Type the correct word (escape / launch / prey) for each definition.",
                    type: "fill",
                    items: [
                      { q: "1. (v.) To succeed in getting away from something or someone: ___", ans: ["escape"], exp: "escape (v.): to get away safely from danger." },
                      { q: "2. (v.) To send something into the air: ___", ans: ["launch"], exp: "launch (v.): to propel or leap into the air." },
                      { q: "3. (n.) An animal that is hunted by other animals for food: ___", ans: ["prey"], exp: "prey (n.): an animal hunted by predators." }
                    ]
                  },
                  {
                    id: "c_p3_while",
                    title: "📺 3.2 While Viewing: True or False",
                    inst: "Select True or False for each statement about the paradise tree snake and Draco lizard.",
                    type: "select",
                    items: [
                      { q: "1. The paradise tree snake hangs from a tree in a 'J' shape before taking off. → ___", opts: ["-- Select --", "True", "False"], ans: "True", exp: "The snake forms a J-shape before launching into mid-air." },
                      { q: "2. The snake flattens its body to about twice its normal width to glide. → ___", opts: ["-- Select --", "True", "False"], ans: "True", exp: "Flattening its body creates a wider gliding surface." },
                      { q: "3. The snake cannot steer or turn while gliding through the air. → ___", opts: ["-- Select --", "True", "False"], ans: "False", exp: "It moves its body in mid-air to steer and turn." },
                      { q: "4. The paradise tree snake is prey for the Draco lizard. → ___", opts: ["-- Select --", "True", "False"], ans: "False", exp: "The snake hunts the Draco lizard; the lizard glides to escape." },
                      { q: "5. A Draco lizard can glide between trees up to 100 meters apart. → ___", opts: ["-- Select --", "True", "False"], ans: "True", exp: "Draco lizards can cover distances up to 100 meters in a glide." }
                    ]
                  },
                  {
                    id: "c_p3_after",
                    title: "💡 3.3 After Viewing: Comprehension & Critical Thinking",
                    inst: "Answer the post-viewing questions below.",
                    type: "essay",
                    placeholder: "1. How far can the tree snake and Draco lizard travel through the air?\n2. What shape does the snake use to take off and to steer, and what does '...the snake doesn't seem put off by this display' mean?",
                    sample: "Sample response: 1. Draco lizards can glide up to about 100 meters. 2. The snake forms a J-shape to launch and waves its flattened body to steer; 'not put off' means not discouraged or deterred by the lizard's display."
                  }
                ],
                note: "Check students' grasp of 'put off' (discouraged/deterred) and how body shape (J-shape launch, flattened body, gliding distance) supports the unit theme of form and function."
              },
              {
                id: "part4",
                step: "🔬 Part 4",
                title: "Extension: Biomimicry",
                min: "20 min",
                biomimicry: true,
                cards: [
                  {
                    id: "c_p4_check",
                    title: "⚙️ 4.1 Extension Check: Nature-Inspired Designs",
                    inst: "Match each natural form/adaptation with the human technology it inspired.",
                    type: "select",
                    items: [
                      { q: "1. Streamlined kingfisher beak that dives with minimal splash → ___", opts: ["-- Select invention --", "Shinkansen bullet train nose", "Velcro hook-and-loop fastener", "Passive cooling building"], ans: "Shinkansen bullet train nose", exp: "Inspired by the kingfisher beak to reduce tunnel-boom noise and drag." },
                      { q: "2. Tiny hooks on burdock seeds that catch onto fur → ___", opts: ["-- Select invention --", "Shinkansen bullet train nose", "Velcro hook-and-loop fastener", "Passive cooling building"], ans: "Velcro hook-and-loop fastener", exp: "Inspired by burdock burrs hooking onto fur." },
                      { q: "3. Self-ventilating shafts in African termite mounds → ___", opts: ["-- Select invention --", "Shinkansen bullet train nose", "Velcro hook-and-loop fastener", "Passive cooling building"], ans: "Passive cooling building", exp: "Inspired by natural airflow channels in termite mounds." }
                    ]
                  },
                  {
                    id: "c_p4_project",
                    title: "🚀 4.2 Mini Biomimicry Pitch",
                    inst: "Draft a brief idea connecting an organism's form and function to a human design.",
                    type: "essay",
                    placeholder: "- Organism & natural adaptation (form & function): ...\n- Human problem & proposed design: ...",
                    sample: "Sample pitch: Use shark-skin riblet patterns or lotus-leaf textures to reduce drag and water/dirt buildup on surfaces."
                  }
                ],
                note: "Links directly to Think & Discuss Question 2 ('What man-made objects or machines were inspired by nature?')."
              }
            ];

            const navEl = document.getElementById("nav");
            const mainEl = document.getElementById("main");
            const barEl = document.getElementById("bar");
            const tmEl = document.getElementById("tm");
            const timerBoxEl = document.getElementById("timer-box");
            const darkBtn = document.getElementById("dark-btn");
            const zoomBtn = document.getElementById("zoom-btn");
            const revealAllBtn = document.getElementById("reveal-all-btn");
            const resetAllBtn = document.getElementById("reset-all-btn");
            const pinModal = document.getElementById("pin-modal");
            const pinInput = document.getElementById("pin-input");
            const pinError = document.getElementById("pin-error");
            const cancelPinBtn = document.getElementById("cancel-pin-btn");
            const confirmPinBtn = document.getElementById("confirm-pin-btn");
            const resetModal = document.getElementById("reset-modal");
            const cancelResetBtn = document.getElementById("cancel-reset-btn");
            const confirmResetBtn = document.getElementById("confirm-reset-btn");
            const toastEl = document.getElementById("toast");
            const vtipEl = document.getElementById("vtip");
            const sparkleLayer = document.getElementById("cute-sparkle-layer");
            const meteorCanvas = document.getElementById("meteor-canvas");
            const meteorCtx = meteorCanvas ? meteorCanvas.getContext("2d") : null;
            const iceCanvas = document.getElementById("ice-trail-canvas");
            const iceCtx = iceCanvas ? iceCanvas.getContext("2d") : null;
            const prefersReducedMotion = window.matchMedia("(prefers-reduced-motion: reduce)");

            let activeSec = SECTIONS[0].id;
            let selectedChip = null;
            let seconds = 0;
            let timerId = null;
            let isDarkTheme = false;
            let isProjectorZoom = false;
            let toastTimer = null;

            let meteorRafId = null;
            let meteors = [];
            let nextMeteorAt = 0;
            let canvasW = 0;
            let canvasH = 0;

            let iceRafId = null;
            let iceRibbon = [];
            let iceCrystals = [];
            let lastIceSpawnX = null;
            let lastIceSpawnY = null;

            function speakWord(word) {
              if (!("speechSynthesis" in window)) return;
              const u = new SpeechSynthesisUtterance(word);
              u.lang = "en-US";
              speechSynthesis.cancel();
              speechSynthesis.speak(u);
            }

            function spawnCuteSparkles(x, y, glyphs = ["❄️", "✨", "🩵", "🌸"]) {
              if (prefersReducedMotion.matches || !sparkleLayer) return;
              const count = 6;
              for (let i = 0; i < count; i++) {
                const el = document.createElement("span");
                el.className = "cute-sparkle";
                el.textContent = glyphs[i % glyphs.length];
                const ox = (Math.random() - 0.5) * 34;
                const oy = (Math.random() - 0.5) * 18;
                const dx = (Math.random() - 0.5) * 44;
                el.style.left = `${x + ox}px`;
                el.style.top = `${y + oy}px`;
                el.style.setProperty("--dx", `${dx.toFixed(1)}px`);
                sparkleLayer.appendChild(el);
                el.addEventListener("animationend", () => el.remove(), { once: true });
              }
            }

            function resizeIceCanvas() {
              if (!iceCanvas || !iceCtx) return;
              const dpr = Math.min(window.devicePixelRatio || 1, 2);
              iceCanvas.width = Math.floor(window.innerWidth * dpr);
              iceCanvas.height = Math.floor(window.innerHeight * dpr);
              iceCtx.setTransform(dpr, 0, 0, dpr, 0, 0);
            }

            function spawnIceAt(x, y) {
              if (prefersReducedMotion.matches || !iceCtx) return;
              const now = performance.now();
              iceRibbon.push({ x, y, t: now, maxAge: 420 });
              if (iceRibbon.length > 36) iceRibbon.shift();

              if (lastIceSpawnX === null || Math.hypot(x - lastIceSpawnX, y - lastIceSpawnY) >= 14) {
                lastIceSpawnX = x;
                lastIceSpawnY = y;
                const count = 2 + Math.floor(Math.random() * 2);
                for (let i = 0; i < count; i++) {
                  const ang = Math.random() * Math.PI * 2;
                  const spd = 0.35 + Math.random() * 1.15;
                  iceCrystals.push({
                    x: x + (Math.random() - 0.5) * 10,
                    y: y + (Math.random() - 0.5) * 10,
                    vx: Math.cos(ang) * spd,
                    vy: Math.sin(ang) * spd - 0.25,
                    size: 3.5 + Math.random() * 5.5,
                    rot: Math.random() * Math.PI,
                    vRot: (Math.random() - 0.5) * 0.08,
                    alpha: 0.75 + Math.random() * 0.25,
                    decay: 0.018 + Math.random() * 0.014,
                    kind: Math.random() < 0.5 ? "shard" : "flake"
                  });
                }
                if (iceCrystals.length > 90) iceCrystals.splice(0, iceCrystals.length - 90);
              }

              if (!iceRafId) {
                iceRafId = requestAnimationFrame(stepIceTrail);
              }
            }

            function drawIceCrystal(c) {
              iceCtx.save();
              iceCtx.translate(c.x, c.y);
              iceCtx.rotate(c.rot);
              iceCtx.globalAlpha = Math.max(0, c.alpha);

              const strokeCol = isDarkTheme ? "rgba(186, 230, 253, 0.92)" : "rgba(2, 132, 199, 0.85)";
              const fillCol = isDarkTheme ? "rgba(125, 211, 252, 0.34)" : "rgba(186, 230, 253, 0.52)";

              iceCtx.strokeStyle = strokeCol;
              iceCtx.fillStyle = fillCol;
              iceCtx.lineWidth = 1.25;

              if (c.kind === "shard") {
                iceCtx.beginPath();
                iceCtx.moveTo(0, -c.size * 1.35);
                iceCtx.lineTo(c.size * 0.75, 0);
                iceCtx.lineTo(0, c.size * 1.35);
                iceCtx.lineTo(-c.size * 0.75, 0);
                iceCtx.closePath();
                iceCtx.fill();
                iceCtx.stroke();
              } else {
                for (let k = 0; k < 3; k++) {
                  const a = (k * Math.PI) / 3;
                  const dx = Math.cos(a) * c.size;
                  const dy = Math.sin(a) * c.size;
                  iceCtx.beginPath();
                  iceCtx.moveTo(-dx, -dy);
                  iceCtx.lineTo(dx, dy);
                  iceCtx.stroke();
                }
              }
              iceCtx.restore();
            }

            function stepIceTrail(now) {
              if (prefersReducedMotion.matches || !iceCtx) {
                iceRafId = null;
                return;
              }

              iceCtx.clearRect(0, 0, window.innerWidth, window.innerHeight);

              iceRibbon = iceRibbon.filter(pt => now - pt.t < pt.maxAge);
              if (iceRibbon.length > 1) {
                for (let i = 1; i < iceRibbon.length; i++) {
                  const p0 = iceRibbon[i - 1];
                  const p1 = iceRibbon[i];
                  const ageRatio = 1 - (now - p1.t) / p1.maxAge;
                  if (ageRatio <= 0) continue;

                  iceCtx.beginPath();
                  iceCtx.moveTo(p0.x, p0.y);
                  iceCtx.lineTo(p1.x, p1.y);
                  iceCtx.strokeStyle = isDarkTheme
                    ? `rgba(125, 211, 252, ${(ageRatio * 0.48).toFixed(3)})`
                    : `rgba(56, 189, 248, ${(ageRatio * 0.42).toFixed(3)})`;
                  iceCtx.lineWidth = Math.max(1.5, ageRatio * 7.5);
                  iceCtx.lineCap = "round";
                  iceCtx.stroke();
                }
              }

              for (let i = iceCrystals.length - 1; i >= 0; i--) {
                const c = iceCrystals[i];
                c.x += c.vx;
                c.y += c.vy;
                c.rot += c.vRot;
                c.alpha -= c.decay;
                if (c.alpha <= 0) {
                  iceCrystals.splice(i, 1);
                  continue;
                }
                drawIceCrystal(c);
              }

              if (iceRibbon.length > 0 || iceCrystals.length > 0) {
                iceRafId = requestAnimationFrame(stepIceTrail);
              } else {
                iceRafId = null;
              }
            }

            window.addEventListener("pointermove", (e) => {
              spawnIceAt(e.clientX, e.clientY);
            }, { passive: true });

            window.addEventListener("pointerdown", (e) => {
              spawnIceAt(e.clientX, e.clientY);
            }, { passive: true });

            function resizeMeteorCanvas() {
              if (!meteorCanvas || !meteorCtx) return;
              const dpr = Math.min(window.devicePixelRatio || 1, 2);
              canvasW = window.innerWidth;
              canvasH = window.innerHeight;
              meteorCanvas.width = Math.floor(canvasW * dpr);
              meteorCanvas.height = Math.floor(canvasH * dpr);
              meteorCtx.setTransform(dpr, 0, 0, dpr, 0, 0);
            }

            function spawnMeteor(now) {
              const angle = (36 + Math.random() * 12) * (Math.PI / 180);
              const speed = 5.2 + Math.random() * 4.2;
              const startX = -160 + Math.random() * (canvasW * 0.96);
              const startY = -30 - Math.random() * 140;
              const len = 70 + Math.random() * 80;
              const hueRoll = Math.random();
              const headColor = hueRoll < 0.28 ? "244, 168, 228" : "255, 255, 255";

              meteors.push({
                x: startX,
                y: startY,
                vx: Math.cos(angle) * speed,
                vy: Math.sin(angle) * speed,
                len,
                alpha: 0.55 + Math.random() * 0.4,
                width: 1.2 + Math.random() * 1.1,
                rgb: headColor
              });

              nextMeteorAt = now + 380 + Math.random() * 850;
            }

            function stepMeteors(now) {
              if (!isDarkTheme || prefersReducedMotion.matches || !meteorCtx) {
                meteorRafId = null;
                return;
              }

              meteorCtx.clearRect(0, 0, canvasW, canvasH);

              if (now >= nextMeteorAt && meteors.length < 13) {
                spawnMeteor(now);
              }

              for (let i = meteors.length - 1; i >= 0; i--) {
                const m = meteors[i];
                m.x += m.vx;
                m.y += m.vy;

                const mag = Math.hypot(m.vx, m.vy) || 1;
                const tailX = m.x - (m.vx / mag) * m.len;
                const tailY = m.y - (m.vy / mag) * m.len;

                const grad = meteorCtx.createLinearGradient(m.x, m.y, tailX, tailY);
                grad.addColorStop(0, `rgba(${m.rgb}, ${m.alpha})`);
                grad.addColorStop(0.35, `rgba(244, 168, 228, ${(m.alpha * 0.35).toFixed(3)})`);
                grad.addColorStop(1, `rgba(${m.rgb}, 0)`);

                meteorCtx.beginPath();
                meteorCtx.moveTo(tailX, tailY);
                meteorCtx.lineTo(m.x, m.y);
                meteorCtx.strokeStyle = grad;
                meteorCtx.lineWidth = m.width;
                meteorCtx.lineCap = "round";
                meteorCtx.stroke();

                meteorCtx.beginPath();
                meteorCtx.arc(m.x, m.y, m.width * 1.15, 0, Math.PI * 2);
                meteorCtx.fillStyle = `rgba(${m.rgb}, ${Math.min(1, m.alpha + 0.15)})`;
                meteorCtx.fill();

                if (m.y - m.len > canvasH + 60 || m.x - m.len > canvasW + 80) {
                  meteors.splice(i, 1);
                }
              }

              meteorRafId = requestAnimationFrame(stepMeteors);
            }

            function syncMeteorEffect() {
              if (!meteorCanvas || !meteorCtx) return;
              if (isDarkTheme && !prefersReducedMotion.matches) {
                resizeMeteorCanvas();
                if (meteors.length === 0) {
                  const now = performance.now();
                  for (let k = 0; k < 4; k++) {
                    spawnMeteor(now + k * 140);
                  }
                  nextMeteorAt = now + 320;
                }
                if (!meteorRafId) {
                  meteorRafId = requestAnimationFrame(stepMeteors);
                }
              } else {
                if (meteorRafId) {
                  cancelAnimationFrame(meteorRafId);
                  meteorRafId = null;
                }
                meteors = [];
                meteorCtx.clearRect(0, 0, canvasW, canvasH);
              }
            }

            window.addEventListener("resize", () => {
              resizeIceCanvas();
              if (isDarkTheme && !prefersReducedMotion.matches) {
                resizeMeteorCanvas();
              }
            });

            prefersReducedMotion.addEventListener("change", () => {
              syncMeteorEffect();
              if (prefersReducedMotion.matches && iceCtx) {
                iceCtx.clearRect(0, 0, window.innerWidth, window.innerHeight);
                iceRibbon = [];
                iceCrystals = [];
              }
            });

            function shuffleArray(arr) {
              const copy = arr.slice();
              for (let i = copy.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [copy[i], copy[j]] = [copy[j], copy[i]];
              }
              return copy;
            }

            function buildShuffledOrders() {
              const orders = {};
              SECTIONS.forEach(sec => {
                sec.cards.forEach(card => {
                  if (card.type === "chips") {
                    orders[card.id] = { chips: shuffleArray(card.chips) };
                  } else if (card.type === "select") {
                    orders[card.id] = {
                      selectOpts: card.items.map(it => shuffleArray(it.opts.slice(1)))
                    };
                  } else if (card.type === "mcq") {
                    orders[card.id] = {
                      mcqOpts: card.items.map(it =>
                        shuffleArray(it.opts.map((text, idx) => ({ text, isAns: idx === it.ans })))
                      )
                    };
                  }
                });
              });
              return orders;
            }

            let shuffleOrders = {};

            function showToast(msg) {
              toastEl.textContent = msg;
              toastEl.classList.add("show");
              if (toastTimer) clearTimeout(toastTimer);
              toastTimer = setTimeout(() => {
                toastEl.classList.remove("show");
              }, 2400);
            }

            const modeBtn = document.getElementById("mode");

            function openPinModal() {
              pinInput.value = "";
              pinError.textContent = "";
              pinModal.classList.add("open");
              pinInput.focus();
            }

            function closePinModal() {
              pinModal.classList.remove("open");
              pinInput.value = "";
              pinError.textContent = "";
            }

            function submitPin() {
              if (pinInput.value.trim() === TEACHER_PIN) {
                closePinModal();
                document.body.classList.remove("student");
                modeBtn.textContent = "🔓 Teacher Mode";
                showToast("🔓 Teacher Mode unlocked.");
              } else {
                pinError.textContent = "Incorrect PIN. Try again.";
                pinInput.select();
              }
            }

            function openResetModal() {
              resetModal.classList.add("open");
              cancelResetBtn.focus();
            }

            function closeResetModal() {
              resetModal.classList.remove("open");
            }

            function normalizeText(str) {
              return str.trim().toLowerCase().replace(/\s+/g, " ").replace(/[.,!?;:]+$/g, "");
            }

            function applyDarkTheme(enabled) {
              isDarkTheme = Boolean(enabled);
              document.body.classList.toggle("dark-theme", isDarkTheme);
              darkBtn.classList.toggle("active-dark", isDarkTheme);
              darkBtn.innerHTML = isDarkTheme ? SUN_ICON : MOON_ICON;
              const label = isDarkTheme ? "Switch to light mode" : "Switch to dark mode";
              darkBtn.setAttribute("title", label);
              darkBtn.setAttribute("aria-label", label);
              syncMeteorEffect();
            }

            function applyProjectorZoom(enabled) {
              isProjectorZoom = Boolean(enabled);
              document.body.classList.toggle("projector-zoom", isProjectorZoom);
              zoomBtn.classList.toggle("active-tool", isProjectorZoom);
              zoomBtn.textContent = isProjectorZoom ? "🔍 Projector Zoom: On" : "🔍 Projector Zoom: Off";
            }

            function clearCardAnswers(cEl) {
              const ol = cEl.querySelector("ol.items");
              if (!ol) return;

              ol.querySelectorAll(":scope > li").forEach(li => {
                li.classList.remove("ok", "bad");
                const expEl = li.querySelector(".ee.tchr");
                if (expEl) expEl.classList.remove("show-wrong");

                const box = li.querySelector(".dd-box");
                if (box) {
                  box.dataset.val = "";
                  box.classList.remove("open", "drop-up");
                  const trigger = box.querySelector(".dd-trigger");
                  trigger.classList.remove("has-val");
                  trigger.querySelector(".dd-text").textContent = box.dataset.placeholder || "-- Select --";
                  box.querySelectorAll(".dd-choice").forEach(c => c.classList.remove("active"));
                }

                const inp = li.querySelector("input[type='text']");
                if (inp) inp.value = "";

                li.querySelectorAll("input[type='radio']").forEach(r => { r.checked = false; });

                const slot = li.querySelector(".slot");
                if (slot) {
                  slot.dataset.val = "";
                  slot.textContent = "Tap to fill";
                  slot.classList.remove("f");
                }
              });

              const sc = cEl.querySelector(".sc");
              if (sc) sc.textContent = "";
            }

            function revealCardAnswers(cEl) {
              const ol = cEl.querySelector("ol.items");
              if (!ol) return;

              ol.querySelectorAll(":scope > li").forEach(li => {
                li.classList.remove("bad");
                li.classList.add("ok");

                const box = li.querySelector(".dd-box");
                if (box && box.dataset.ans) {
                  box.dataset.val = box.dataset.ans;
                  const trigger = li.querySelector(".dd-trigger");
                  trigger.classList.add("has-val");
                  trigger.querySelector(".dd-text").textContent = box.dataset.ans;
                  box.querySelectorAll(".dd-choice").forEach(c => {
                    c.classList.toggle("active", c.textContent === box.dataset.ans);
                  });
                }

                const inp = li.querySelector("input[type='text']");
                if (inp && inp.dataset.rawAns) {
                  inp.value = inp.dataset.rawAns;
                }

                const rightRadio = li.querySelector("input[type='radio'][value='1']");
                if (rightRadio) {
                  rightRadio.checked = true;
                }

                const slot = li.querySelector(".slot");
                if (slot && slot.dataset.ans) {
                  slot.dataset.val = slot.dataset.ans;
                  slot.textContent = slot.dataset.ans;
                  slot.classList.add("f");
                }
              });

              const sc = cEl.querySelector(".sc");
              if (sc) {
                const total = ol.querySelectorAll(":scope > li").length;
                sc.textContent = `✅ Answers shown (${total}/${total})`;
              }
              saveState();
            }

            function loadState() {
              try {
                const raw = localStorage.getItem(STORAGE_KEY);
                if (raw) return JSON.parse(raw);
              } catch {}
              return memoryFallback;
            }

            function saveState() {
              const state = {
                activeSec,
                seconds,
                isDarkTheme,
                isProjectorZoom,
                shuffleOrders,
                cards: {}
              };
              document.querySelectorAll(".card[data-card-id]").forEach(cardEl => {
                const cid = cardEl.dataset.cardId;
                const cState = {};

                const selVals = [...cardEl.querySelectorAll(".dd-box")].map(b => b.dataset.val || "");
                if (selVals.length) cState.select = selVals;

                const inpVals = [...cardEl.querySelectorAll("input[type='text']")].map(i => i.value);
                if (inpVals.length) cState.fill = inpVals;

                const mcqGroups = [...cardEl.querySelectorAll(".chs")].map(chs => {
                  const checked = chs.querySelector("input[type='radio']:checked");
                  return checked ? checked.value : null;
                });
                if (mcqGroups.length) cState.mcq = mcqGroups;

                const slotVals = [...cardEl.querySelectorAll(".slot")].map(s => s.dataset.val || "");
                if (slotVals.length) cState.slots = slotVals;

                const ta = cardEl.querySelector("textarea");
                if (ta) cState.essay = ta.value;

                state.cards[cid] = cState;
              });
              memoryFallback = state;
              try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
              } catch {}
            }

            function formatTime(sec) {
              const m = String(Math.floor(sec / 60)).padStart(2, "0");
              const s = String(sec % 60).padStart(2, "0");
              return `${m}:${s}`;
            }

            const saved = loadState();
            if (saved.activeSec && SECTIONS.some(s => s.id === saved.activeSec)) activeSec = saved.activeSec;
            if (typeof saved.seconds === "number") {
              seconds = saved.seconds;
              tmEl.textContent = formatTime(seconds);
            }
            shuffleOrders = (saved.shuffleOrders && Object.keys(saved.shuffleOrders).length)
              ? saved.shuffleOrders
              : buildShuffledOrders();
            applyDarkTheme(Boolean(saved.isDarkTheme));
            applyProjectorZoom(Boolean(saved.isProjectorZoom));

            darkBtn.addEventListener("click", () => {
              applyDarkTheme(!isDarkTheme);
              saveState();
            });

            zoomBtn.addEventListener("click", () => {
              applyProjectorZoom(!isProjectorZoom);
              saveState();
            });

            revealAllBtn.addEventListener("click", () => {
              const secEl = document.getElementById("sec-" + activeSec);
              if (!secEl) return;
              secEl.querySelectorAll(".card").forEach(cardEl => revealCardAnswers(cardEl));
              showToast("✅ Revealed answers for this section.");
            });

            cancelPinBtn.addEventListener("click", closePinModal);
            confirmPinBtn.addEventListener("click", submitPin);
            pinInput.addEventListener("input", () => {
              pinError.textContent = "";
            });
            pinInput.addEventListener("keydown", (e) => {
              if (e.key === "Enter") {
                e.preventDefault();
                submitPin();
              }
            });
            pinModal.addEventListener("click", (e) => {
              if (e.target === pinModal) closePinModal();
            });

            resetAllBtn.addEventListener("click", openResetModal);
            cancelResetBtn.addEventListener("click", closeResetModal);

            resetModal.addEventListener("click", (e) => {
              if (e.target === resetModal) closeResetModal();
            });

            document.addEventListener("keydown", (e) => {
              if (e.key === "Escape") {
                if (pinModal.classList.contains("open")) closePinModal();
                if (resetModal.classList.contains("open")) closeResetModal();
              }
            });

            confirmResetBtn.addEventListener("click", () => {
              closeResetModal();

              if (timerId) {
                clearInterval(timerId);
                timerId = null;
                timerBoxEl.classList.remove("running");
                document.getElementById("t1").textContent = "▶";
              }

              seconds = 0;
              tmEl.textContent = "00:00";
              selectedChip = null;
              activeSec = SECTIONS[0].id;
              shuffleOrders = buildShuffledOrders();
              memoryFallback = {};
              try {
                localStorage.removeItem(STORAGE_KEY);
              } catch {}

              render();
              saveState();
              updateView();
              showToast("🔄 Reset and reshuffled all exercises.");
            });

            document.addEventListener("click", (e) => {
              if (!e.target.closest(".dd-box")) {
                document.querySelectorAll(".dd-box.open").forEach(b => {
                  b.classList.remove("open", "drop-up");
                });
              }
            });

            document.getElementById("t1").addEventListener("click", (e) => {
              if (timerId) {
                clearInterval(timerId);
                timerId = null;
                timerBoxEl.classList.remove("running");
                e.target.textContent = "▶";
              } else {
                timerId = setInterval(() => {
                  seconds++;
                  tmEl.textContent = formatTime(seconds);
                  saveState();
                }, 1000);
                timerBoxEl.classList.add("running");
                e.target.textContent = "❚❚";
              }
            });

            document.getElementById("t2").addEventListener("click", () => {
              seconds = 0;
              tmEl.textContent = "00:00";
              saveState();
            });

            modeBtn.addEventListener("click", () => {
              const isStudent = document.body.classList.contains("student");
              if (isStudent) {
                openPinModal();
              } else {
                document.body.classList.add("student");
                modeBtn.textContent = "🔒 Teacher Mode";
                applyProjectorZoom(false);
                document.querySelectorAll(".card[data-card-id]").forEach(cardEl => {
                  clearCardAnswers(cardEl);
                });
                saveState();
                showToast("🎒 Returned to Student Mode and cleared answers.");
              }
            });

            function createDashedDropmenu(placeholderText, shuffledChoices, ans, initialVal, onSelectCallback) {
              const box = document.createElement("span");
              box.className = "dd-box";
              box.dataset.ans = ans || "";
              box.dataset.val = initialVal || "";
              box.dataset.placeholder = placeholderText;

              const trigger = document.createElement("button");
              trigger.type = "button";
              trigger.className = "dd-trigger" + (initialVal ? " has-val" : "");
              trigger.innerHTML = `<span class="dd-text">${initialVal || placeholderText}</span><span class="dd-caret">▾</span>`;

              const panel = document.createElement("div");
              panel.className = "dd-panel";

              shuffledChoices.forEach((opt) => {
                const choice = document.createElement("button");
                choice.type = "button";
                choice.className = "dd-choice" + (opt === initialVal ? " active" : "");
                choice.textContent = opt;

                choice.addEventListener("click", (ev) => {
                  ev.preventDefault();
                  ev.stopPropagation();
                  panel.querySelectorAll(".dd-choice").forEach(c => c.classList.remove("active"));
                  choice.classList.add("active");
                  box.dataset.val = opt;
                  trigger.querySelector(".dd-text").textContent = opt;
                  trigger.classList.add("has-val");
                  box.classList.remove("open", "drop-up");
                  if (onSelectCallback) onSelectCallback(opt);
                  saveState();
                });

                panel.appendChild(choice);
              });

              trigger.addEventListener("click", (ev) => {
                ev.preventDefault();
                ev.stopPropagation();
                const willOpen = !box.classList.contains("open");
                document.querySelectorAll(".dd-box.open").forEach(b => {
                  b.classList.remove("open", "drop-up");
                });
                if (willOpen) {
                  const rect = trigger.getBoundingClientRect();
                  const spaceBelow = window.innerHeight - rect.bottom;
                  if (spaceBelow < 400 && rect.top > 320) {
                    box.classList.add("drop-up");
                  }
                  box.classList.add("open");
                }
              });

              box.append(trigger, panel);
              return box;
            }

            function bindVocabTooltips(rootEl) {
              rootEl.querySelectorAll(".v-hl").forEach(el => {
                el.addEventListener("mouseenter", (e) => {
                  vtipEl.textContent = el.dataset.tip || "";
                  vtipEl.style.display = "block";
                  vtipEl.style.left = Math.min(window.innerWidth - 295, e.clientX + 12) + "px";
                  vtipEl.style.top = (e.clientY + 14) + "px";
                });
                el.addEventListener("mouseleave", () => {
                  vtipEl.style.display = "none";
                });
              });
            }

            function buildBiomimicryCard() {
              const card = document.createElement("div");
              card.className = "card";
              card.innerHTML = `
                <h3>🧬 Biomimicry: Form and Function in Design</h3>
                <p class="inst">Compare how natural structures and functions inspire real-world engineering solutions.</p>
                <table class="ext-table">
                  <thead>
                    <tr>
                      <th>Organism (Form)</th>
                      <th>Natural Function</th>
                      <th>Human Innovation</th>
                    </tr>
                  </thead>
                  <tbody>
                    <tr>
                      <td><b>Kingfisher</b></td>
                      <td>Streamlined beak slices into water with minimal splash or turbulence.</td>
                      <td><b>Shinkansen Bullet Train Nose:</b> Reduces tunnel-boom noise and air resistance.</td>
                    </tr>
                    <tr>
                      <td><b>Bird Feathers &amp; Wings</b></td>
                      <td>Lightweight asymmetrical structure that adjusts smoothly under airflow.</td>
                      <td><b>Aircraft Winglets &amp; Airfoils:</b> Lowers drag and improves flight efficiency.</td>
                    </tr>
                    <tr>
                      <td><b>Shark Skin</b></td>
                      <td>Tiny tooth-like riblets channel water flow and resist bacterial buildup.</td>
                      <td><b>Swimsuits &amp; Antimicrobial Coatings:</b> Cuts drag and slows fouling.</td>
                    </tr>
                    <tr>
                      <td><b>Burdock Burrs</b></td>
                      <td>Tiny hooks cling to animal fur to spread seeds.</td>
                      <td><b>Velcro Fasteners:</b> Hook-and-loop fastening in everyday gear.</td>
                    </tr>
                  </tbody>
                </table>
              `;

              const labBox = document.createElement("div");
              labBox.className = "passage-box";
              labBox.innerHTML = `<h4>🧪 Interactive Biomimicry Design Lab</h4><p class="inst" style="margin-bottom:10px">Pair an engineering need, a natural model, and a design principle:</p>`;

              const grid = document.createElement("div");
              grid.className = "lab-grid";

              const stateLab = {
                prob: "reducing noise and drag on high-speed trains",
                org: "a streamlined kingfisher beak diving into water",
                prin: "aerodynamic shaping to smooth pressure changes"
              };

              const outDiv = document.createElement("div");
              outDiv.className = "lab-out";

              function refreshLab() {
                outDiv.innerHTML = `✨ <b>Biomimicry Concept:</b> To address <u>${stateLab.prob}</u>, the design team models <u>${stateLab.org}</u>, applying <u>${stateLab.prin}</u>.`;
              }

              const f1 = document.createElement("div");
              f1.className = "lab-field";
              f1.innerHTML = `<span>1. Engineering challenge:</span>`;
              f1.appendChild(createDashedDropmenu(
                stateLab.prob,
                [
                  "reducing noise and drag on high-speed trains",
                  "creating reversible grip without chemical glue",
                  "cooling buildings passively with natural airflow"
                ],
                "",
                stateLab.prob,
                (v) => { stateLab.prob = v; refreshLab(); }
              ));

              const f2 = document.createElement("div");
              f2.className = "lab-field";
              f2.innerHTML = `<span>2. Natural inspiration:</span>`;
              f2.appendChild(createDashedDropmenu(
                stateLab.org,
                [
                  "a streamlined kingfisher beak diving into water",
                  "gecko toe pads covered in microscopic setae",
                  "ventilated air shafts inside termite mounds"
                ],
                "",
                stateLab.org,
                (v) => { stateLab.org = v; refreshLab(); }
              ));

              const f3 = document.createElement("div");
              f3.className = "lab-field";
              f3.innerHTML = `<span>3. Design principle:</span>`;
              f3.appendChild(createDashedDropmenu(
                stateLab.prin,
                [
                  "aerodynamic shaping to smooth pressure changes",
                  "micro-scale surface contact and van der Waals forces",
                  "passive convection and thermal airflow balance"
                ],
                "",
                stateLab.prin,
                (v) => { stateLab.prin = v; refreshLab(); }
              ));

              grid.append(f1, f2, f3);
              labBox.append(grid, outDiv);
              card.appendChild(labBox);
              refreshLab();
              return card;
            }

            function render() {
              const currentSaved = loadState().cards || {};
              navEl.innerHTML = "";
              mainEl.innerHTML = "";

              SECTIONS.forEach((sec, idx) => {
                const b = document.createElement("button");
                b.type = "button";
                b.innerHTML = `<small>${sec.step}</small><span>${sec.title}</span>`;
                if (sec.id === activeSec) b.classList.add("on");
                b.addEventListener("click", () => {
                  activeSec = sec.id;
                  saveState();
                  updateView();
                });
                navEl.appendChild(b);

                const sEl = document.createElement("section");
                sEl.className = "sec" + (sec.id === activeSec ? " on" : "");
                sEl.id = "sec-" + sec.id;

                const wrap = document.createElement("div");
                wrap.className = "wrap-inner";
                wrap.innerHTML = `
                  <div class="sec-title-row">
                    <h2>${sec.step}: ${sec.title}</h2>
                    <span class="badge-time">⏱ ${sec.min}</span>
                  </div>
                `;

                if (sec.flashcards) {
                  const fcCard = document.createElement("div");
                  fcCard.className = "card";
                  fcCard.innerHTML = `<h3>🃏 Vocabulary Flashcards (12 Key Words)</h3><p class="inst">Click any card to flip for definition, related terms, and sample sentence. Click 🔊 to hear pronunciation.</p>`;
                  const grid = document.createElement("div");
                  grid.className = "fc-grid";
                  sec.flashcards.forEach(item => {
                    const fc = document.createElement("div");
                    fc.className = "fc";
                    fc.innerHTML = `
                      <div class="fc-inner">
                        <div class="fc-front">
                          <div class="fc-word">${item.w}</div>
                          <div class="fc-ipa">${item.ipa}</div>
                          <div class="fc-pos">${item.pos}</div>
                          <button type="button" class="fc-spk" title="Listen" aria-label="Listen">🔊</button>
                        </div>
                        <div class="fc-back">
                          <div><b>${item.w}</b> (${item.pos})</div>
                          <div class="fc-syn">Related: ${item.syn}</div>
                          <div>${item.def}</div>
                          <div style="margin-top:6px;color:var(--muted);font-style:italic">"${item.ex}"</div>
                        </div>
                      </div>
                    `;
                    fc.addEventListener("click", () => fc.classList.toggle("flip"));
                    fc.querySelector(".fc-spk").addEventListener("click", (ev) => {
                      ev.stopPropagation();
                      speakWord(item.w);
                    });
                    grid.appendChild(fc);
                  });
                  fcCard.appendChild(grid);
                  wrap.appendChild(fcCard);
                }

                if (sec.passage) {
                  const pCard = document.createElement("div");
                  pCard.className = "card";
                  const pBox = document.createElement("div");
                  pBox.className = "passage-box";
                  pBox.innerHTML = `<h4>${sec.passage.title}</h4>` + sec.passage.paragraphs.map(p => `<p>${p}</p>`).join("");
                  pCard.appendChild(pBox);
                  bindVocabTooltips(pCard);
                  wrap.appendChild(pCard);
                }

                if (sec.biomimicry) {
                  wrap.appendChild(buildBiomimicryCard());
                }

                sec.cards.forEach((card) => {
                  const cSaved = currentSaved[card.id] || {};
                  const cOrder = shuffleOrders[card.id] || {};
                  const cEl = document.createElement("div");
                  cEl.className = "card";
                  cEl.dataset.cardId = card.id;
                  cEl.innerHTML = `<h3>${card.title}</h3><p class="inst">${card.inst}</p>`;

                  if (card.type === "chips") {
                    const chipWrap = document.createElement("div");
                    chipWrap.className = "bank";
                    const chipList = cOrder.chips || card.chips;
                    chipList.forEach((ch) => {
                      const sp = document.createElement("span");
                      sp.className = "chip";
                      sp.textContent = ch;
                      sp.addEventListener("click", () => {
                        if (selectedChip === ch) {
                          sp.classList.remove("sel");
                          selectedChip = null;
                        } else {
                          chipWrap.querySelectorAll(".chip").forEach(x => x.classList.remove("sel"));
                          sp.classList.add("sel");
                          selectedChip = ch;
                        }
                      });
                      chipWrap.appendChild(sp);
                    });
                    cEl.appendChild(chipWrap);
                  }

                  if (card.type === "essay") {
                    const ta = document.createElement("textarea");
                    ta.placeholder = card.placeholder || "";
                    ta.value = cSaved.essay || "";
                    ta.addEventListener("input", saveState);
                    cEl.appendChild(ta);

                    if (card.sample) {
                      const smp = document.createElement("div");
                      smp.className = "ee tchr";
                      smp.textContent = "💡 " + card.sample;
                      cEl.appendChild(smp);
                    }

                    const row = document.createElement("div");
                    row.className = "row";
                    const btnGroup = document.createElement("div");
                    btnGroup.className = "btn-group";

                    const btnResetCard = document.createElement("button");
                    btnResetCard.type = "button";
                    btnResetCard.className = "btn-sys btn-mini";
                    btnResetCard.textContent = "🧹 Clear";
                    btnResetCard.addEventListener("click", () => {
                      ta.value = "";
                      saveState();
                    });
                    btnGroup.appendChild(btnResetCard);

                    row.appendChild(btnGroup);
                    cEl.appendChild(row);
                  } else {
                    const ol = document.createElement("ol");
                    ol.className = "items";

                    card.items.forEach((it, itemIdx) => {
                      const li = document.createElement("li");

                      if (card.type === "select") {
                        const parts = it.q.split("___");
                        const initVal = (cSaved.select && cSaved.select[itemIdx]) || "";
                        const placeholderText = it.opts[0] || "-- Select --";
                        const shuffledChoices = (cOrder.selectOpts && cOrder.selectOpts[itemIdx]) || it.opts.slice(1);
                        const box = createDashedDropmenu(placeholderText, shuffledChoices, it.ans, initVal);
                        li.append(parts[0] || "", box, parts[1] || "");
                      } else if (card.type === "fill") {
                        const parts = it.q.split("___");
                        const inp = document.createElement("input");
                        inp.type = "text";
                        inp.placeholder = "...";
                        inp.value = (cSaved.fill && cSaved.fill[itemIdx]) || "";
                        inp.dataset.rawAns = it.ans[0] || "";
                        inp.dataset.ans = JSON.stringify(it.ans.map(a => normalizeText(a)));
                        inp.addEventListener("input", saveState);
                        li.append(parts[0] || "", inp, parts[1] || "");
                      } else if (card.type === "mcq") {
                        const qDiv = document.createElement("div");
                        qDiv.className = "q";
                        qDiv.textContent = it.q;
                        const chs = document.createElement("div");
                        chs.className = "chs";
                        const name = `mcq_${card.id}_${itemIdx}`;
                        const savedVal = cSaved.mcq ? cSaved.mcq[itemIdx] : null;
                        const optList = (cOrder.mcqOpts && cOrder.mcqOpts[itemIdx])
                          ? cOrder.mcqOpts[itemIdx]
                          : it.opts.map((text, idx) => ({ text, isAns: idx === it.ans }));
                        optList.forEach((optObj, i) => {
                          const lbl = document.createElement("label");
                          const r = document.createElement("input");
                          r.type = "radio";
                          r.name = name;
                          r.value = optObj.isAns ? "1" : "0";
                          r.dataset.ans = "1";
                          if (savedVal !== null && String(savedVal) === String(i)) r.checked = true;
                          r.addEventListener("change", saveState);
                          lbl.append(r, " ", optObj.text);
                          chs.appendChild(lbl);
                        });
                        li.append(qDiv, chs);
                      } else if (card.type === "chips") {
                        const parts = it.q.split("___");
                        const slot = document.createElement("span");
                        const sVal = (cSaved.slots && cSaved.slots[itemIdx]) || "";
                        slot.className = "slot" + (sVal ? " f" : "");
                        slot.textContent = sVal || "Tap to fill";
                        slot.dataset.ans = it.slot;
                        slot.dataset.val = sVal;
                        slot.addEventListener("click", () => {
                          if (selectedChip) {
                            slot.textContent = selectedChip;
                            slot.dataset.val = selectedChip;
                            slot.classList.add("f");
                          } else if (slot.dataset.val) {
                            slot.textContent = "Tap to fill";
                            slot.dataset.val = "";
                            slot.classList.remove("f");
                          }
                          saveState();
                        });
                        li.append(parts[0] || "", slot, parts[1] || "");
                      }

                      if (it.exp) {
                        const exp = document.createElement("div");
                        exp.className = "ee tchr";
                        exp.textContent = "💡 " + it.exp;
                        li.appendChild(exp);
                      }

                      ol.appendChild(li);
                    });

                    cEl.appendChild(ol);

                    const row = document.createElement("div");
                    row.className = "row";
                    const btnGroup = document.createElement("div");
                    btnGroup.className = "btn-group";

                    const btnCheck = document.createElement("button");
                    btnCheck.type = "button";
                    btnCheck.className = "btn-pri";
                    btnCheck.textContent = "✔️ Check Answers";

                    const btnShowCardAns = document.createElement("button");
                    btnShowCardAns.type = "button";
                    btnShowCardAns.className = "btn-sys tchr";
                    btnShowCardAns.textContent = "👁️ Show Answers";
                    btnShowCardAns.addEventListener("click", () => revealCardAnswers(cEl));

                    const btnResetCard = document.createElement("button");
                    btnResetCard.type = "button";
                    btnResetCard.className = "btn-sys";
                    btnResetCard.textContent = "🧹 Clear";

                    const sc = document.createElement("span");
                    sc.className = "sc";

                    btnCheck.addEventListener("click", (ev) => {
                      let right = 0;
                      let answered = 0;
                      const total = ol.querySelectorAll(":scope > li").length;

                      ol.querySelectorAll(":scope > li").forEach(li => {
                        li.classList.remove("ok", "bad");
                        const expEl = li.querySelector(".ee.tchr");
                        if (expEl) expEl.classList.remove("show-wrong");

                        const box = li.querySelector(".dd-box");
                        const inp = li.querySelector("input[type='text']");
                        const rad = li.querySelector("input[type='radio']:checked");
                        const slot = li.querySelector(".slot");

                        let hasAnswer = false;
                        let isCorrect = false;

                        if (box) {
                          hasAnswer = Boolean(box.dataset.val);
                          isCorrect = hasAnswer && (box.dataset.val === box.dataset.ans);
                        } else if (inp) {
                          const val = normalizeText(inp.value);
                          hasAnswer = val.length > 0;
                          const accepted = JSON.parse(inp.dataset.ans);
                          isCorrect = hasAnswer && accepted.includes(val);
                        } else if (rad) {
                          hasAnswer = true;
                          isCorrect = Number(rad.value) === Number(rad.dataset.ans);
                        } else if (slot) {
                          hasAnswer = Boolean(slot.dataset.val);
                          isCorrect = hasAnswer && (slot.dataset.val === slot.dataset.ans);
                        }

                        if (!hasAnswer) return;
                        answered++;

                        if (isCorrect) {
                          right++;
                          li.classList.add("ok");
                        } else {
                          li.classList.add("bad");
                          if (expEl) expEl.classList.add("show-wrong");
                        }
                      });

                      sc.textContent = answered === 0
                        ? `📝 No answers selected (${total} items)`
                        : `📊 Score: ${right} / ${answered} attempted (${total} items total)`;

                      if (answered > 0 && right === answered) {
                        spawnCuteSparkles(ev.clientX, ev.clientY, ["✨", "🌸", "❄️", "🩵"]);
                      }
                      saveState();
                    });

                    btnResetCard.addEventListener("click", () => {
                      clearCardAnswers(cEl);
                      saveState();
                    });

                    btnGroup.append(btnCheck, btnShowCardAns, btnResetCard);
                    row.append(btnGroup, sc);
                    cEl.appendChild(row);
                  }

                  wrap.appendChild(cEl);
                });

                if (sec.note) {
                  const tn = document.createElement("details");
                  tn.className = "tn";
                  tn.open = true;
                  tn.innerHTML = `<summary>📌 Teacher Notes</summary><p>${sec.note}</p>`;
                  wrap.appendChild(tn);
                }

                const foot = document.createElement("div");
                foot.className = "foot-flex";
                if (idx > 0) {
                  const prev = document.createElement("button");
                  prev.type = "button";
                  prev.className = "btn-sys";
                  prev.textContent = "⬅️ Previous Part";
                  prev.addEventListener("click", () => {
                    activeSec = SECTIONS[idx - 1].id;
                    saveState();
                    updateView();
                  });
                  foot.appendChild(prev);
                } else {
                  foot.appendChild(document.createElement("span"));
                }

                if (idx < SECTIONS.length - 1) {
                  const next = document.createElement("button");
                  next.type = "button";
                  next.className = "btn-pri";
                  next.textContent = "Next Part ➡️";
                  next.addEventListener("click", () => {
                    activeSec = SECTIONS[idx + 1].id;
                    saveState();
                    updateView();
                  });
                  foot.appendChild(next);
                }

                wrap.appendChild(foot);
                sEl.appendChild(wrap);
                mainEl.appendChild(sEl);
              });

              updateProgress();
            }

            function updateView() {
              document.querySelectorAll("nav button").forEach((b, i) => {
                b.classList.toggle("on", SECTIONS[i].id === activeSec);
              });
              document.querySelectorAll(".sec").forEach(s => {
                s.classList.toggle("on", s.id === "sec-" + activeSec);
              });
              updateProgress();
              window.scrollTo({ top: 0, behavior: "smooth" });
            }

            function updateProgress() {
              const idx = SECTIONS.findIndex(s => s.id === activeSec);
              const pct = ((idx + 1) / SECTIONS.length) * 100;
              barEl.style.width = pct + "%";
            }

            resizeIceCanvas();
            render();
            saveState();
            syncMeteorEffect();
    </script>
</body>
</html>
