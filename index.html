<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Meat Port - Employee Information & Document System</title>
    <style>
        @page {
            size: A4 portrait;
            margin: 8mm;
        }

        :root {
            --brand-red: #B62025;
            --brand-red-dark: #93181C;
            --brand-charcoal: #2B2B2B;
            --ink: #111827;
            --muted: #6B7280;
            --border: #1F2937;
            --soft-bg: #F9FAFB;
            --panel-bg: #FFFFFF;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            background-color: #E5E7EB;
            padding: 16px;
            display: flex;
            flex-direction: column;
            align-items: center;
            font-family: 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
            color: var(--ink);
            -webkit-font-smoothing: antialiased;
            min-height: 100vh;
            overflow-x: hidden;
            width: 100%;
        }

        /* =========================================================
           TOP PROFESSIONAL HR CONTROL BAR (Non-Printing)
           ========================================================= */
        .control-bar {
            width: 100%;
            max-width: 210mm;
            background: #FFFFFF;
            border: 1px solid #D1D5DB;
            border-radius: 10px;
            padding: 10px 14px;
            margin-bottom: 14px;
            box-shadow: 0 4px 14px rgba(0, 0, 0, 0.06);
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 10px;
        }

        .control-group {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            gap: 8px;
        }

        .status-pill {
            display: inline-flex;
            align-items: center;
            gap: 6px;
            font-size: 12px;
            font-weight: 600;
            color: var(--brand-charcoal);
            background: #F3F4F6;
            padding: 6px 10px;
            border-radius: 6px;
            border: 1px solid #E5E7EB;
        }

        .status-dot {
            width: 8px;
            height: 8px;
            border-radius: 50%;
            background: #10B981;
        }

        .status-dot.editing {
            background: #F59E0B;
        }

        .btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 6px;
            padding: 8px 13px;
            border-radius: 6px;
            font-size: 12.5px;
            font-weight: 600;
            letter-spacing: 0.2px;
            cursor: pointer;
            border: 1px solid transparent;
            transition: all 0.15s ease;
            white-space: nowrap;
        }

        .btn:active {
            transform: scale(0.98);
        }

        .btn svg {
            width: 15px;
            height: 15px;
            flex-shrink: 0;
        }

        .btn-outline {
            background: #FFFFFF;
            color: var(--ink);
            border-color: #D1D5DB;
        }

        .btn-outline:hover {
            background: #F9FAFB;
            border-color: #9CA3AF;
        }

        .btn-dark {
            background: var(--brand-charcoal);
            color: #FFFFFF;
        }

        .btn-dark:hover {
            background: #1F2937;
        }

        .btn-save {
            background: #0F766E;
            color: #FFFFFF;
        }

        .btn-save:hover {
            background: #0D5F59;
        }

        .btn-print {
            background: var(--brand-red);
            color: #FFFFFF;
            box-shadow: 0 2px 6px rgba(182, 32, 37, 0.28);
        }

        .btn-print:hover {
            background: var(--brand-red-dark);
        }

        .badge-count {
            background: rgba(255, 255, 255, 0.22);
            color: #FFFFFF;
            font-size: 11px;
            padding: 1px 6px;
            border-radius: 999px;
            font-weight: 700;
        }

        /* =========================================================
           A4 DOCUMENT SHEET (Exact Brand Aesthetic)
           ========================================================= */
        .a4-sheet {
            width: 210mm;
            height: 297mm;
            max-width: 100%;
            background-color: #FFFFFF;
            padding: 22px 28px;
            box-shadow: 0 12px 32px rgba(0, 0, 0, 0.12);
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            border-radius: 4px;
            position: relative;
        }

        /* Header: Corner Logo + Centered Title */
        .doc-header {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 12px;
            border-bottom: 2.2px solid var(--brand-charcoal);
            padding-bottom: 12px;
            margin-bottom: 16px;
            width: 100%;
        }

        .corner-logo {
            width: 104px;
            height: 86px;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
            cursor: pointer;
            position: relative;
            border-radius: 6px;
            transition: background-color 0.15s ease;
        }

        .corner-logo:hover {
            background-color: #F9FAFB;
        }

        .corner-logo:hover::after {
            content: "Change Logo";
            position: absolute;
            bottom: -4px;
            left: 50%;
            transform: translateX(-50%);
            background: var(--brand-charcoal);
            color: #fff;
            font-size: 9px;
            padding: 2px 6px;
            border-radius: 4px;
            white-space: nowrap;
        }

        .corner-logo svg {
            width: 100%;
            height: 100%;
            display: block;
        }

        .corner-logo img {
            width: 100%;
            height: 100%;
            object-fit: contain;
            display: none;
        }

        .title-group {
            flex: 1;
            min-width: 0;
            text-align: center;
            padding: 0 8px;
        }

        .title-group h1 {
            font-family: Georgia, 'Times New Roman', serif;
            font-size: 27px;
            font-weight: 700;
            letter-spacing: 2.2px;
            color: var(--brand-charcoal);
            text-transform: uppercase;
            line-height: 1.15;
        }

        .title-group h2 {
            font-size: 13px;
            font-weight: 700;
            letter-spacing: 2.4px;
            color: var(--brand-red);
            text-transform: uppercase;
            margin-top: 5px;
        }

        .doc-meta-box {
            text-align: right;
            font-size: 10.5px;
            color: var(--muted);
            line-height: 1.5;
            min-width: 86px;
            flex-shrink: 0;
        }

        .doc-meta-box strong {
            color: var(--brand-charcoal);
            display: block;
            font-size: 11px;
        }

        /* =========================================================
           SIDE-BY-SIDE UPLOAD BOXES (Left = PHOTO, Right = IQAMA)
           ========================================================= */
        .uploads-row {
            display: flex;
            flex-direction: row;
            justify-content: space-between;
            align-items: stretch;
            gap: 16px;
            margin-bottom: 16px;
            width: 100%;
        }

        .upload-card {
            flex: 1;
            min-width: 0;
            height: 172px;
            border: 1.8px solid var(--border);
            border-radius: 6px;
            background-color: var(--soft-bg);
            position: relative;
            cursor: pointer;
            overflow: hidden;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: border-color 0.2s ease, background-color 0.2s ease, box-shadow 0.2s ease;
        }

        .upload-card:hover,
        .upload-card.drag-over {
            border-color: var(--brand-red);
            background-color: #FEF2F2;
            box-shadow: inset 0 0 0 2px rgba(182, 32, 37, 0.2);
        }

        .upload-card.has-image {
            background-color: #FFFFFF;
        }

        .upload-placeholder {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            gap: 5px;
            padding: 12px;
            text-align: center;
            pointer-events: none;
        }

        .upload-placeholder svg {
            width: 28px;
            height: 28px;
            stroke: var(--brand-red);
        }

        .upload-title {
            font-size: 13.5px;
            font-weight: 700;
            letter-spacing: 1.4px;
            color: var(--brand-charcoal);
            text-transform: uppercase;
        }

        .upload-sub {
            font-size: 11px;
            color: var(--muted);
            font-weight: 500;
        }

        .upload-hint {
            font-size: 10px;
            color: #9CA3AF;
        }

        .preview-stage {
            width: 100%;
            height: 100%;
            display: none;
            align-items: center;
            justify-content: center;
            overflow: hidden;
            background: #FFFFFF;
        }

        /* Give Iqama a clean inner frame so all 4 edges & text never clip */
        #iqamaStage {
            padding: 6px;
        }

        .upload-card.has-image .preview-stage {
            display: flex;
        }

        .preview-stage img.preview {
            width: 100%;
            height: 100%;
            max-width: 100%;
            max-height: 100%;
            object-fit: contain;
            object-position: center center;
            transition: transform 0.2s ease;
        }

        .preview-stage img.preview.fit-cover {
            object-fit: cover;
            object-position: top center;
        }

        /* PDF Document Badge inside Iqama Card */
        .pdf-preview-box {
            display: none;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            gap: 6px;
            padding: 14px;
            text-align: center;
            width: 100%;
            height: 100%;
            background: #FFFDFD;
        }

        .pdf-badge-icon {
            background: var(--brand-red);
            color: #FFFFFF;
            font-weight: 800;
            font-size: 12px;
            letter-spacing: 1px;
            padding: 6px 12px;
            border-radius: 5px;
        }

        .pdf-filename {
            font-size: 12px;
            font-weight: 700;
            color: var(--brand-charcoal);
            max-width: 90%;
            overflow: hidden;
            text-overflow: ellipsis;
            white-space: nowrap;
        }

        .pdf-meta {
            font-size: 10.5px;
            color: var(--muted);
        }

        /* Floating Image Controls (Non-Printing) */
        .card-toolbar {
            position: absolute;
            top: 5px;
            right: 5px;
            max-width: calc(100% - 10px);
            display: none;
            flex-wrap: wrap;
            justify-content: flex-end;
            align-items: center;
            gap: 2px;
            background: rgba(17, 24, 39, 0.84);
            padding: 3px 5px;
            border-radius: 6px;
            z-index: 5;
            backdrop-filter: blur(4px);
        }

        .upload-card.has-image .card-toolbar {
            display: flex;
        }

        .tool-btn {
            background: transparent;
            border: none;
            color: #FFFFFF;
            font-size: 10.5px;
            font-weight: 600;
            padding: 3px 5px;
            border-radius: 4px;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            transition: background 0.15s ease;
        }

        .tool-btn:hover {
            background: rgba(255, 255, 255, 0.18);
        }

        .tool-btn.danger:hover {
            background: var(--brand-red);
        }

        .card-corner-tag {
            position: absolute;
            bottom: 5px;
            left: 5px;
            background: rgba(43, 43, 43, 0.82);
            color: #FFFFFF;
            font-size: 9px;
            font-weight: 700;
            letter-spacing: 0.9px;
            padding: 2px 6px;
            border-radius: 4px;
            display: none;
            z-index: 4;
            pointer-events: none;
        }

        .upload-card.has-image .card-corner-tag {
            display: inline-block;
        }

        /* =========================================================
           EMPLOYEE INFORMATION TABLE (Compact for Single-Page A4)
           ========================================================= */
        .section-heading {
            font-size: 11px;
            font-weight: 700;
            letter-spacing: 1.4px;
            text-transform: uppercase;
            color: var(--brand-charcoal);
            margin-bottom: 6px;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .section-heading::after {
            content: "";
            flex: 1;
            height: 1px;
            background: #D1D5DB;
        }

        .details-table {
            width: 100%;
            border-collapse: collapse;
            margin-bottom: 14px;
        }

        .details-table td {
            border: 1.5px solid var(--border);
            padding: 8px 12px;
            vertical-align: middle;
        }

        .details-table td.field-label {
            width: 24%;
            background-color: #F3F4F6;
            font-size: 11.5px;
            font-weight: 700;
            letter-spacing: 0.7px;
            text-transform: uppercase;
            color: var(--brand-charcoal);
            white-space: nowrap;
        }

        .details-table td.field-input {
            width: 26%;
            background-color: #FFFFFF;
        }

        .details-table td.field-input.full-span {
            width: 76%;
        }

        .details-table input,
        .details-table select {
            width: 100%;
            border: none;
            outline: none;
            background: transparent;
            font-family: inherit;
            font-size: 13.5px;
            font-weight: 500;
            color: var(--ink);
            letter-spacing: 0.2px;
        }

        .details-table input::placeholder {
            color: #9CA3AF;
            font-size: 12.5px;
            font-weight: 400;
        }

        .details-table input:focus,
        .details-table select:focus {
            background-color: #FFFBEB;
        }

        /* =========================================================
           SIGNATURE FOOTER
           ========================================================= */
        .doc-footer {
            margin-top: auto;
            padding-top: 10px;
            display: flex;
            justify-content: space-between;
            align-items: flex-end;
            gap: 24px;
        }

        .sig-block {
            width: 205px;
            text-align: center;
        }

        .sig-space {
            height: 34px;
        }

        .sig-line {
            border-top: 1.6px solid var(--border);
            padding-top: 5px;
            font-size: 11.5px;
            font-weight: 700;
            letter-spacing: 1.3px;
            text-transform: uppercase;
            color: var(--brand-charcoal);
        }

        .footer-note {
            font-size: 10px;
            color: var(--muted);
            text-align: center;
            padding-bottom: 4px;
        }

        /* =========================================================
           MODALS (Saved Employees Drawer & Fullscreen Lightbox)
           ========================================================= */
        .modal-backdrop {
            position: fixed;
            inset: 0;
            background: rgba(17, 24, 39, 0.65);
            backdrop-filter: blur(3px);
            display: none;
            align-items: center;
            justify-content: center;
            padding: 16px;
            z-index: 100;
        }

        .modal-backdrop.open {
            display: flex;
        }

        .modal-card {
            background: #FFFFFF;
            width: 100%;
            max-width: 780px;
            max-height: 88vh;
            border-radius: 12px;
            box-shadow: 0 20px 45px rgba(0, 0, 0, 0.25);
            display: flex;
            flex-direction: column;
            overflow: hidden;
        }

        .modal-header {
            padding: 16px 20px;
            border-bottom: 1px solid #E5E7EB;
            display: flex;
            align-items: center;
            justify-content: space-between;
            background: #F9FAFB;
        }

        .modal-header h3 {
            font-size: 16px;
            font-weight: 700;
            color: var(--brand-charcoal);
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .modal-close {
            background: #FFFFFF;
            border: 1px solid #D1D5DB;
            width: 30px;
            height: 30px;
            border-radius: 6px;
            font-size: 18px;
            line-height: 1;
            cursor: pointer;
            color: var(--ink);
        }

        .modal-toolbar {
            padding: 12px 20px;
            border-bottom: 1px solid #E5E7EB;
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            align-items: center;
            justify-content: space-between;
        }

        .search-input {
            flex: 1;
            min-width: 220px;
            padding: 8px 12px;
            border: 1px solid #D1D5DB;
            border-radius: 6px;
            font-size: 13px;
            outline: none;
        }

        .search-input:focus {
            border-color: var(--brand-red);
        }

        .modal-body {
            padding: 16px 20px;
            overflow-y: auto;
            flex: 1;
        }

        .emp-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
            gap: 12px;
        }

        .emp-item {
            border: 1px solid #E5E7EB;
            border-radius: 8px;
            padding: 12px;
            display: flex;
            gap: 12px;
            align-items: center;
            background: #FFFFFF;
            transition: border-color 0.15s ease, box-shadow 0.15s ease;
        }

        .emp-item:hover {
            border-color: var(--brand-red);
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.06);
        }

        .emp-thumb {
            width: 54px;
            height: 62px;
            border-radius: 6px;
            border: 1px solid #D1D5DB;
            background: #F3F4F6;
            object-fit: cover;
            flex-shrink: 0;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 11px;
            font-weight: 700;
            color: var(--muted);
            overflow: hidden;
        }

        .emp-thumb img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .emp-info {
            flex: 1;
            min-width: 0;
        }

        .emp-name {
            font-size: 14px;
            font-weight: 700;
            color: var(--ink);
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }

        .emp-sub {
            font-size: 12px;
            color: var(--muted);
            margin-top: 2px;
        }

        .emp-badges {
            display: flex;
            gap: 5px;
            margin-top: 6px;
            flex-wrap: wrap;
        }

        .mini-badge {
            font-size: 10px;
            font-weight: 600;
            padding: 2px 6px;
            border-radius: 4px;
            background: #F3F4F6;
            color: var(--brand-charcoal);
        }

        .mini-badge.ok {
            background: #ECFDF5;
            color: #065F46;
        }

        .emp-actions {
            display: flex;
            flex-direction: column;
            gap: 5px;
        }

        .btn-xs {
            padding: 5px 9px;
            font-size: 11px;
            border-radius: 5px;
            font-weight: 600;
            cursor: pointer;
            border: 1px solid #D1D5DB;
            background: #FFFFFF;
            color: var(--ink);
        }

        .btn-xs.primary {
            background: var(--brand-red);
            color: #FFFFFF;
            border-color: var(--brand-red);
        }

        .btn-xs.danger {
            color: #B91C1C;
            border-color: #FECACA;
            background: #FEF2F2;
        }

        .empty-state {
            text-align: center;
            padding: 40px 16px;
            color: var(--muted);
        }

        /* Lightbox Modal */
        .lightbox-card {
            background: #111827;
            max-width: 90vw;
            max-height: 90vh;
            border-radius: 10px;
            padding: 14px;
            display: flex;
            flex-direction: column;
            gap: 10px;
            color: #FFFFFF;
        }

        .lightbox-card img {
            max-width: 84vw;
            max-height: 76vh;
            object-fit: contain;
            border-radius: 6px;
            background: #FFFFFF;
        }

        /* Toast Notification */
        .toast {
            position: fixed;
            bottom: 20px;
            right: 20px;
            background: var(--brand-charcoal);
            color: #FFFFFF;
            padding: 10px 16px;
            border-radius: 8px;
            font-size: 13px;
            font-weight: 600;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.25);
            border-left: 4px solid var(--brand-red);
            transform: translateY(80px);
            opacity: 0;
            transition: all 0.25s ease;
            z-index: 200;
            pointer-events: none;
        }

        .toast.show {
            transform: translateY(0);
            opacity: 1;
        }

        /* =========================================================
           PRINT RULES (Clean Single-Page Executive A4 Output)
           ========================================================= */
        @media print {
            body {
                background: #FFFFFF !important;
                padding: 0 !important;
                margin: 0 !important;
            }

            .control-bar,
            .card-toolbar,
            .card-corner-tag,
            .upload-sub,
            .upload-hint,
            .modal-backdrop,
            .toast,
            .corner-logo:hover::after {
                display: none !important;
            }

            .a4-sheet {
                box-shadow: none !important;
                width: 100% !important;
                max-width: 194mm !important;
                height: 281mm !important;
                padding: 12px 16px !important;
                margin: 0 auto !important;
                page-break-after: avoid;
                break-inside: avoid;
            }

            .uploads-row {
                flex-direction: row !important;
                gap: 14px !important;
                margin-bottom: 14px !important;
            }

            .upload-card {
                height: 168px !important;
                background-color: #FFFFFF !important;
                border: 1.6px solid var(--border) !important;
            }

            #iqamaStage {
                padding: 5px !important;
            }

            .details-table td {
                padding: 7px 10px !important;
            }

            .details-table input::placeholder {
                color: transparent !important;
            }
        }

        /* Mobile Adjustments */
        @media (max-width: 768px) {
            body {
                padding: 8px;
            }
            .control-bar {
                padding: 8px 10px;
                gap: 8px;
            }
            .control-group {
                width: 100%;
                justify-content: space-between;
            }
            .control-group .btn {
                flex: 1;
                padding: 8px 8px;
                font-size: 11.5px;
            }
            .status-pill {
                width: 100%;
                justify-content: center;
            }
            .a4-sheet {
                width: 100%;
                max-width: 100%;
                height: auto;
                min-height: auto;
                padding: 14px 12px;
            }
            .doc-header {
                gap: 8px;
                padding-bottom: 10px;
                margin-bottom: 12px;
            }
            .corner-logo {
                width: 78px;
                height: 66px;
            }
            .title-group {
                padding: 0;
            }
            .title-group h1 {
                font-size: 18px;
                letter-spacing: 1.2px;
            }
            .title-group h2 {
                font-size: 10px;
                letter-spacing: 1.2px;
                margin-top: 3px;
            }
            .doc-meta-box {
                display: none;
            }
            .uploads-row {
                flex-direction: row;
                gap: 8px;
                margin-bottom: 14px;
            }
            .upload-card {
                height: 144px;
            }
            #iqamaStage {
                padding: 4px;
            }
            .card-toolbar {
                top: 3px;
                right: 3px;
                padding: 2px 3px;
                gap: 1px;
            }
            .tool-btn {
                font-size: 9.5px;
                padding: 2px 4px;
            }
            .upload-title {
                font-size: 12px;
            }
            .upload-sub {
                font-size: 10px;
            }
            .details-table,
            .details-table tbody,
            .details-table tr,
            .details-table td {
                display: block;
                width: 100% !important;
            }
            .details-table tr {
                margin-bottom: 8px;
                border: 1.5px solid var(--border);
                border-radius: 5px;
                overflow: hidden;
            }
            .details-table td {
                border: none;
                border-bottom: 1px solid #E5E7EB;
                padding: 7px 10px;
            }
            .details-table td:last-child {
                border-bottom: none;
            }
            .doc-footer {
                gap: 12px;
                padding-top: 14px;
            }
            .sig-block {
                width: 46%;
            }
            .sig-line {
                font-size: 9.5px;
                letter-spacing: 0.6px;
            }
            .footer-note {
                display: none;
            }
        }
    </style>
</head>
<body>

    <!-- =========================================================
         TOP HR CONTROL BAR (Non-Printing)
         ========================================================= -->
    <div class="control-bar">
        <div class="control-group">
            <div class="status-pill" id="recordStatus">
                <span class="status-dot" id="statusDot"></span>
                <span id="statusText">New Employee Record</span>
            </div>

            <button type="button" class="btn btn-outline" onclick="loadSampleData()" title="Fill sample data to test layout & print">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M19.5 14.25v-2.625a3.375 3.375 0 00-3.375-3.375h-1.5A1.125 1.125 0 0113.5 7.125v-1.5a3.375 3.375 0 00-3.375-3.375H8.25m0 12.75h7.5m-7.5 3H12M10.5 2.25H5.625c-.621 0-1.125.504-1.125 1.125v17.25c0 .621.504 1.125 1.125 1.125h12.75c.621 0 1.125-.504 1.125-1.125V11.25a9 9 0 00-9-9z"/></svg>
                Sample Data
            </button>

            <button type="button" class="btn btn-outline" onclick="resetSheet(true)">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M12 4.5v15m7.5-7.5h-15"/></svg>
                New / Clear
            </button>
        </div>

        <div class="control-group">
            <button type="button" class="btn btn-save" onclick="saveCurrentEmployee()">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M17.593 3.322c1.1.128 1.907 1.077 1.907 2.185V21L12 17.25 4.5 21V5.507c0-1.108.806-2.057 1.907-2.185a48.507 48.507 0 0111.186 0z"/></svg>
                Save Employee
            </button>

            <button type="button" class="btn btn-dark" onclick="openRecordsModal()">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M2.25 12.75V12A2.25 2.25 0 014.5 9.75h15A2.25 2.25 0 0121.75 12v.75m-8.69-6.44l-2.12-2.12a1.5 1.5 0 00-1.061-.44H4.5A2.25 2.25 0 002.25 6v12a2.25 2.25 0 002.25 2.25h15A2.25 2.25 0 0021.75 18V9a2.25 2.25 0 00-2.25-2.25h-5.379a1.5 1.5 0 01-1.06-.44z"/></svg>
                Saved Records
                <span class="badge-count" id="savedCountBadge">0</span>
            </button>

            <button type="button" class="btn btn-print" onclick="printDocument()">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" stroke-linejoin="round" d="M6.72 13.829c-.24.03-.48.062-.72.096m.72-.096a42.415 42.415 0 0110.56 0m-10.56 0L6.34 18m10.94-4.171c.24.03.48.062.72.096m-.72-.096L17.66 18m0 0l.229 2.523a1.125 1.125 0 01-1.12 1.227H7.231c-.662 0-1.18-.568-1.12-1.227L6.34 18m11.318 0h1.091A2.25 2.25 0 0021 15.75V9.456c0-1.081-.768-2.015-1.837-2.175a48.055 48.055 0 00-1.913-.247M6.34 18H5.25A2.25 2.25 0 013 15.75V9.456c0-1.081.768-2.015 1.837-2.175a48.041 48.041 0 011.913-.247m10.5 0a48.536 48.536 0 00-10.5 0m10.5 0V3.375c0-.621-.504-1.125-1.125-1.125h-8.25c-.621 0-1.125.504-1.125 1.125v3.659M18 10.5h.008v.008H18V10.5zm-3 0h.008v.008H15V10.5z"/></svg>
                Print / Save PDF (A4)
            </button>
        </div>
    </div>

    <!-- =========================================================
         A4 DOCUMENT SHEET
         ========================================================= -->
    <div class="a4-sheet" id="a4Sheet">
        <div>
            <!-- Header -->
            <header class="doc-header">
                <div class="corner-logo" onclick="document.getElementById('logoInput').click()" title="Click to upload custom Meat Port logo">
                    <!-- Exact 100% Authentic Meat Port Vector Logo -->
                    <svg id="meatPortSvg" viewBox="0 0 320 265" xmlns="http://www.w3.org/2000/svg">
                        <!-- Top Anchor Ring -->
                        <circle cx="160" cy="30" r="16" fill="none" stroke="#2B2B2B" stroke-width="11"/>
                        <!-- Upper Anchor Shaft -->
                        <line x1="160" y1="46" x2="160" y2="108" stroke="#2B2B2B" stroke-width="11" stroke-linecap="round"/>

                        <!-- 3D Red Steak Cut (Lower Side Depth) -->
                        <path d="M84,104 C82,138 114,166 160,166 C206,166 238,134 241,100 L236,92 C215,82 184,84 156,77 C124,69 90,72 84,104 Z" fill="#A91D22"/>

                        <!-- Steak Top Cream Marbling Rim -->
                        <path d="M88,98 C88,73 124,71 156,80 C186,88 236,80 236,98 C236,119 198,134 156,134 C112,134 88,119 88,98 Z" fill="#FAF4EB"/>

                        <!-- Steak Inner Red Meat Sections (3 Distinct Lobes) -->
                        <!-- Left Lobe -->
                        <path d="M97,98 C97,81 122,80 137,85 C139,98 139,113 137,123 C114,122 97,112 97,98 Z" fill="#A91D22"/>
                        <!-- Center Lobe (with anchor shaft passing through top) -->
                        <path d="M145,87 C156,90 170,91 180,91 C182,103 180,117 175,125 C163,126 151,126 144,124 C146,112 146,98 145,87 Z" fill="#A91D22"/>
                        <!-- Right Lobe -->
                        <path d="M188,92 C207,91 226,90 226,99 C226,111 206,121 185,124 C188,114 189,102 188,92 Z" fill="#A91D22"/>

                        <!-- Re-draw Anchor Shaft Tip Piercing Top of Steak -->
                        <line x1="160" y1="46" x2="160" y2="105" stroke="#2B2B2B" stroke-width="11" stroke-linecap="round"/>

                        <!-- Lower Anchor Shaft Connecting Steak Bottom to Curve -->
                        <line x1="160" y1="163" x2="160" y2="192" stroke="#2B2B2B" stroke-width="11"/>

                        <!-- Wide U-Shaped Anchor Curve -->
                        <path d="M58,95 A102,97 0 0,0 262,95" fill="none" stroke="#2B2B2B" stroke-width="13"/>

                        <!-- Left & Right Horizontal Anchor T-Bar Caps -->
                        <line x1="45" y1="95" x2="71" y2="95" stroke="#2B2B2B" stroke-width="12"/>
                        <line x1="249" y1="95" x2="275" y2="95" stroke="#2B2B2B" stroke-width="12"/>

                        <!-- Brand Typography: Meat Port -->
                        <text x="160" y="252" font-family="Georgia, 'Times New Roman', serif" font-size="52" font-weight="700" fill="#2B2B2B" text-anchor="middle" letter-spacing="-0.5">Meat Port</text>
                    </svg>
                    <img id="logoPreview" alt="Meat Port Logo">
                    <input type="file" id="logoInput" accept="image/*" style="display:none" onchange="handleLogoUpload(this)">
                </div>

                <div class="title-group">
                    <h1>MEAT PORT</h1>
                    <h2>EMPLOYEE INFORMATION</h2>
                </div>

                <div class="doc-meta-box">
                    <strong>HR FILE</strong>
                    <span id="docDateDisplay"></span>
                </div>
            </header>

            <!-- Side-by-Side Upload Boxes: Left = PHOTO, Right = IQAMA -->
            <section class="uploads-row">
                <!-- Left: Personal Photo -->
                <div class="upload-card" id="photoCard"
                     onclick="triggerUpload('photoInput', event)"
                     ondragover="handleDragOver(event, 'photoCard')"
                     ondragleave="handleDragLeave(event, 'photoCard')"
                     ondrop="handleDrop(event, 'photo')">

                    <span class="card-corner-tag">PHOTO</span>

                    <div class="card-toolbar" onclick="event.stopPropagation()">
                        <button type="button" class="tool-btn" id="photoFitBtn" onclick="toggleFit('photo')" title="Toggle Full / Fill">Full</button>
                        <button type="button" class="tool-btn" onclick="rotateMedia('photo')" title="Rotate 90°">↻</button>
                        <button type="button" class="tool-btn" onclick="zoomMedia('photo', 0.15)" title="Zoom In">+</button>
                        <button type="button" class="tool-btn" onclick="zoomMedia('photo', -0.15)" title="Zoom Out">−</button>
                        <button type="button" class="tool-btn" onclick="openLightbox('photo')" title="View Fullscreen">View</button>
                        <button type="button" class="tool-btn danger" onclick="clearMedia('photo')" title="Remove Photo">×</button>
                    </div>

                    <div class="upload-placeholder" id="photoPlaceholder">
                        <svg viewBox="0 0 24 24" fill="none" stroke-width="1.9">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M15.75 6a3.75 3.75 0 11-7.5 0 3.75 3.75 0 017.5 0zM4.501 20.118a7.5 7.5 0 0114.998 0A17.933 17.933 0 0112 21.75c-2.676 0-5.216-.584-7.499-1.632z" />
                        </svg>
                        <div class="upload-title">PHOTO</div>
                        <div class="upload-sub">Click or Drag & Drop Photo</div>
                        <div class="upload-hint">JPG, PNG, WEBP</div>
                    </div>

                    <div class="preview-stage" id="photoStage">
                        <img id="photoPreview" class="preview fit-cover" alt="Employee Photo">
                    </div>

                    <input type="file" id="photoInput" accept="image/*" style="display:none" onchange="handleFileInput(this, 'photo')">
                </div>

                <!-- Right: Iqama Copy (Supports Image + PDF) -->
                <div class="upload-card" id="iqamaCard"
                     onclick="triggerUpload('iqamaInput', event)"
                     ondragover="handleDragOver(event, 'iqamaCard')"
                     ondragleave="handleDragLeave(event, 'iqamaCard')"
                     ondrop="handleDrop(event, 'iqama')">

                    <span class="card-corner-tag">IQAMA</span>

                    <div class="card-toolbar" onclick="event.stopPropagation()">
                        <button type="button" class="tool-btn" id="iqamaFitBtn" onclick="toggleFit('iqama')" title="Toggle Fill / Full">Fill</button>
                        <button type="button" class="tool-btn" id="iqamaRotBtn" onclick="rotateMedia('iqama')" title="Rotate 90°">↻</button>
                        <button type="button" class="tool-btn" id="iqamaZoomInBtn" onclick="zoomMedia('iqama', 0.15)" title="Zoom In">+</button>
                        <button type="button" class="tool-btn" id="iqamaZoomOutBtn" onclick="zoomMedia('iqama', -0.15)" title="Zoom Out">−</button>
                        <button type="button" class="tool-btn" onclick="openLightbox('iqama')" title="View Fullscreen">View</button>
                        <button type="button" class="tool-btn danger" onclick="clearMedia('iqama')" title="Remove Iqama">×</button>
                    </div>

                    <div class="upload-placeholder" id="iqamaPlaceholder">
                        <svg viewBox="0 0 24 24" fill="none" stroke-width="1.9">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M15 9h3.75M15 12h3.75M15 15h3.75M4.5 19.5h15a2.25 2.25 0 002.25-2.25V6.75A2.25 2.25 0 0019.5 4.5h-15a2.25 2.25 0 00-2.25 2.25v10.5A2.25 2.25 0 004.5 19.5zm6-10.125a1.875 1.875 0 11-3.75 0 1.875 1.875 0 013.75 0zm1.294 6.336a6.721 6.721 0 01-3.17.789 6.721 6.721 0 01-3.168-.789 3.376 3.376 0 016.338 0z" />
                        </svg>
                        <div class="upload-title">IQAMA</div>
                        <div class="upload-sub">Click or Drag & Drop Iqama</div>
                        <div class="upload-hint">JPG, PNG, WEBP or PDF</div>
                    </div>

                    <div class="preview-stage" id="iqamaStage">
                        <img id="iqamaPreview" class="preview" alt="Iqama Copy">
                        <div class="pdf-preview-box" id="iqamaPdfBox">
                            <div class="pdf-badge-icon">PDF DOCUMENT</div>
                            <div class="pdf-filename" id="iqamaPdfName">iqama_copy.pdf</div>
                            <div class="pdf-meta" id="iqamaPdfMeta">Iqama Document Attached</div>
                        </div>
                    </div>

                    <input type="file" id="iqamaInput" accept="image/*,application/pdf" style="display:none" onchange="handleFileInput(this, 'iqama')">
                </div>
            </section>

            <!-- Employee Information Table -->
            <div class="section-heading">Personal & Employment Particulars</div>
            <form id="infoForm" onsubmit="return false;">
                <table class="details-table">
                    <tr>
                        <td class="field-label">Full Name :</td>
                        <td class="field-input full-span" colspan="3">
                            <input type="text" id="empName" placeholder="Employee Full Name (as per Iqama / Passport)" autocomplete="off">
                        </td>
                    </tr>
                    <tr>
                        <td class="field-label">Employee ID :</td>
                        <td class="field-input">
                            <input type="text" id="empCode" placeholder="e.g. MP-1042" autocomplete="off">
                        </td>
                        <td class="field-label">Nationality :</td>
                        <td class="field-input">
                            <input type="text" id="empNationality" placeholder="e.g. Saudi / Bangladeshi / Indian" autocomplete="off">
                        </td>
                    </tr>
                    <tr>
                        <td class="field-label">Mobile Number :</td>
                        <td class="field-input">
                            <input type="tel" id="empPhone" placeholder="+966 5X XXX XXXX" autocomplete="off">
                        </td>
                        <td class="field-label">Email Address :</td>
                        <td class="field-input">
                            <input type="email" id="empEmail" placeholder="employee@meatport.com" autocomplete="off">
                        </td>
                    </tr>
                    <tr>
                        <td class="field-label">Position :</td>
                        <td class="field-input">
                            <input type="text" id="empPosition" placeholder="Job Title / Role" autocomplete="off">
                        </td>
                        <td class="field-label">Department / Branch :</td>
                        <td class="field-input">
                            <input type="text" id="empDepartment" placeholder="e.g. Operations / Al Khobar" autocomplete="off">
                        </td>
                    </tr>
                    <tr>
                        <td class="field-label">Iqama Number :</td>
                        <td class="field-input">
                            <input type="text" id="empIqama" placeholder="10-Digit Iqama ID" autocomplete="off">
                        </td>
                        <td class="field-label">Iqama Expiry Date :</td>
                        <td class="field-input">
                            <input type="date" id="empIqamaExpiry">
                        </td>
                    </tr>
                    <tr>
                        <td class="field-label">Joining Date :</td>
                        <td class="field-input">
                            <input type="date" id="empJoiningDate">
                        </td>
                        <td class="field-label">Emergency Contact :</td>
                        <td class="field-input">
                            <input type="text" id="empEmergency" placeholder="Name & Phone Number" autocomplete="off">
                        </td>
                    </tr>
                </table>
            </form>
        </div>

        <!-- Dual Signature Footer (Employee + Manager) -->
        <footer class="doc-footer">
            <div class="sig-block">
                <div class="sig-space"></div>
                <div class="sig-line">EMPLOYEE SIGNATURE</div>
            </div>

            <div class="footer-note">
                MEAT PORT — CONFIDENTIAL HR RECORD
            </div>

            <div class="sig-block">
                <div class="sig-space"></div>
                <div class="sig-line">MANAGER SIGNATURE & STAMP</div>
            </div>
        </footer>
    </div>

    <!-- =========================================================
         SAVED EMPLOYEES DATABASE MODAL
         ========================================================= -->
    <div class="modal-backdrop" id="recordsModal" onclick="closeModalOnBackdrop(event, 'recordsModal')">
        <div class="modal-card">
            <div class="modal-header">
                <h3>
                    <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#B62025" stroke-width="2.2"><path stroke-linecap="round" stroke-linejoin="round" d="M15 19.128a9.38 9.38 0 002.625.372 9.337 9.337 0 004.121-.952 4.125 4.125 0 00-7.533-2.493M15 19.128v-.003c0-1.113-.285-2.16-.786-3.07M15 19.128v.106A12.318 12.318 0 018.624 21c-2.331 0-4.512-.645-6.374-1.766l-.001-.109a6.375 6.375 0 0111.964-3.07M12 6.375a3.375 3.375 0 11-6.75 0 3.375 3.375 0 016.75 0zm8.25 2.25a2.625 2.625 0 11-5.25 0 2.625 2.625 0 015.25 0z"/></svg>
                    Saved Employee Records
                </h3>
                <button type="button" class="modal-close" onclick="closeModal('recordsModal')">×</button>
            </div>

            <div class="modal-toolbar">
                <input type="text" class="search-input" id="recordSearchInput" placeholder="Search by Name, Employee ID, Iqama, or Position..." oninput="renderSavedRecords()">
                <div class="control-group">
                    <button type="button" class="btn btn-outline" onclick="exportBackupJSON()">Export Backup (.json)</button>
                    <button type="button" class="btn btn-outline" onclick="document.getElementById('importJsonInput').click()">Import Backup</button>
                    <input type="file" id="importJsonInput" accept="application/json" style="display:none" onchange="importBackupJSON(this)">
                </div>
            </div>

            <div class="modal-body" id="recordsListContainer"></div>
        </div>
    </div>

    <!-- =========================================================
         FULLSCREEN LIGHTBOX MODAL
         ========================================================= -->
    <div class="modal-backdrop" id="lightboxModal" onclick="closeModalOnBackdrop(event, 'lightboxModal')">
        <div class="lightbox-card">
            <div style="display:flex; justify-content:space-between; align-items:center;">
                <strong id="lightboxTitle" style="font-size:14px; letter-spacing:1px;">DOCUMENT PREVIEW</strong>
                <button type="button" class="modal-close" onclick="closeModal('lightboxModal')">×</button>
            </div>
            <div id="lightboxBody" style="display:flex; align-items:center; justify-content:center; min-height:240px;"></div>
        </div>
    </div>

    <!-- Toast Notification -->
    <div class="toast" id="toastBox"></div>

    <script>
        /* =========================================================
           STATE & STORAGE CONSTANTS
           ========================================================= */
        const STORAGE_KEY_RECORDS = 'meat_port_employees_v1';
        const STORAGE_KEY_LOGO = 'meat_port_custom_logo_v1';

        let currentRecordId = null;

        const mediaState = {
            photo: {
                dataUrl: '',
                type: 'image', // 'image'
                fileName: '',
                fileSize: '',
                fit: 'cover',
                rotate: 0,
                scale: 1
            },
            iqama: {
                dataUrl: '',
                type: 'image', // 'image' or 'pdf'
                fileName: '',
                fileSize: '',
                fit: 'contain',
                rotate: 0,
                scale: 1
            }
        };

        /* =========================================================
           INITIALIZATION
           ========================================================= */
        window.addEventListener('DOMContentLoaded', () => {
            // Set current date in header
            const now = new Date();
            document.getElementById('docDateDisplay').textContent = now.toLocaleDateString('en-GB', {
                day: '2-digit',
                month: 'short',
                year: 'numeric'
            });

            // Restore custom logo if saved
            try {
                const savedLogo = localStorage.getItem(STORAGE_KEY_LOGO);
                if (savedLogo) {
                    applyCustomLogo(savedLogo);
                }
            } catch (e) {
                console.warn('Could not read saved logo:', e);
            }

            updateSavedCountBadge();
        });

        /* =========================================================
           TOAST NOTIFICATION HELPER
           ========================================================= */
        let toastTimer = null;
        function showToast(message) {
            const toast = document.getElementById('toastBox');
            toast.textContent = message;
            toast.classList.add('show');
            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                toast.classList.remove('show');
            }, 2800);
        }

        /* =========================================================
           CUSTOM LOGO UPLOAD & PERSISTENCE
           ========================================================= */
        function handleLogoUpload(input) {
            const file = input.files && input.files[0];
            if (!file) return;

            compressImageFile(file, 500, 0.85)
                .then(dataUrl => {
                    applyCustomLogo(dataUrl);
                    try {
                        localStorage.setItem(STORAGE_KEY_LOGO, dataUrl);
                        showToast('Company logo updated and saved');
                    } catch (err) {
                        showToast('Logo updated (local storage full)');
                    }
                })
                .catch(() => showToast('Failed to process logo image'));
        }

        function applyCustomLogo(dataUrl) {
            const img = document.getElementById('logoPreview');
            img.src = dataUrl;
            img.style.display = 'block';
            document.getElementById('meatPortSvg').style.display = 'none';
        }

        /* =========================================================
           DRAG & DROP + CLICK FILE UPLOADS (PHOTO & IQAMA)
           ========================================================= */
        function triggerUpload(inputId, event) {
            if (event.target.closest('.card-toolbar')) return;
            document.getElementById(inputId).click();
        }

        function handleDragOver(event, cardId) {
            event.preventDefault();
            event.stopPropagation();
            document.getElementById(cardId).classList.add('drag-over');
        }

        function handleDragLeave(event, cardId) {
            event.preventDefault();
            event.stopPropagation();
            document.getElementById(cardId).classList.remove('drag-over');
        }

        function handleDrop(event, slot) {
            event.preventDefault();
            event.stopPropagation();
            const cardId = slot === 'photo' ? 'photoCard' : 'iqamaCard';
            document.getElementById(cardId).classList.remove('drag-over');

            const files = event.dataTransfer && event.dataTransfer.files;
            if (files && files.length > 0) {
                processUploadedFile(files[0], slot);
            }
        }

        function handleFileInput(input, slot) {
            const file = input.files && input.files[0];
            if (file) {
                processUploadedFile(file, slot);
            }
        }

        function formatBytes(bytes) {
            if (!bytes) return '';
            if (bytes < 1024) return bytes + ' B';
            if (bytes < 1024 * 1024) return (bytes / 1024).toFixed(1) + ' KB';
            return (bytes / (1024 * 1024)).toFixed(2) + ' MB';
        }

        async function processUploadedFile(file, slot) {
            const isPdf = file.type === 'application/pdf' || file.name.toLowerCase().endsWith('.pdf');
            const isImage = file.type.startsWith('image/');

            if (slot === 'photo' && !isImage) {
                showToast('Please upload an image file (JPG, PNG, WEBP) for Photo');
                return;
            }

            if (slot === 'iqama' && !isImage && !isPdf) {
                showToast('Please upload an image or PDF file for Iqama');
                return;
            }

            try {
                if (isPdf) {
                    if (file.size > 4.5 * 1024 * 1024) {
                        showToast('PDF is larger than 4.5MB; it may not save in browser storage');
                    }
                    const dataUrl = await readFileAsDataURL(file);
                    mediaState.iqama = {
                        dataUrl,
                        type: 'pdf',
                        fileName: file.name,
                        fileSize: formatBytes(file.size),
                        fit: 'contain',
                        rotate: 0,
                        scale: 1
                    };
                    renderMediaSlot('iqama');
                    showToast('Iqama PDF attached: ' + file.name);
                } else {
                    const compressedUrl = await compressImageFile(file, 1200, 0.82);
                    mediaState[slot] = {
                        dataUrl: compressedUrl,
                        type: 'image',
                        fileName: file.name,
                        fileSize: formatBytes(file.size),
                        fit: slot === 'photo' ? 'cover' : 'contain',
                        rotate: 0,
                        scale: 1
                    };
                    renderMediaSlot(slot);
                    showToast((slot === 'photo' ? 'Employee Photo' : 'Iqama Image') + ' uploaded');
                }
            } catch (err) {
                console.error(err);
                showToast('Error reading uploaded file');
            }
        }

        function readFileAsDataURL(file) {
            return new Promise((resolve, reject) => {
                const reader = new FileReader();
                reader.onload = () => resolve(reader.result);
                reader.onerror = reject;
                reader.readAsDataURL(file);
            });
        }

        /* Client-Side Canvas Compression for Crisp A4 Print + Fast Storage */
        function compressImageFile(file, maxDimension = 1200, quality = 0.82) {
            return new Promise((resolve, reject) => {
                const reader = new FileReader();
                reader.onload = (event) => {
                    const img = new Image();
                    img.onload = () => {
                        let width = img.width;
                        let height = img.height;

                        if (width > maxDimension || height > maxDimension) {
                            if (width > height) {
                                height = Math.round((height * maxDimension) / width);
                                width = maxDimension;
                            } else {
                                width = Math.round((width * maxDimension) / height);
                                height = maxDimension;
                            }
                        }

                        const canvas = document.createElement('canvas');
                        canvas.width = width;
                        canvas.height = height;
                        const ctx = canvas.getContext('2d');
                        ctx.fillStyle = '#FFFFFF';
                        ctx.fillRect(0, 0, width, height);
                        ctx.drawImage(img, 0, 0, width, height);

                        resolve(canvas.toDataURL('image/jpeg', quality));
                    };
                    img.onerror = reject;
                    img.src = event.target.result;
                };
                reader.onerror = reject;
                reader.readAsDataURL(file);
            });
        }

        /* =========================================================
           RENDER & MANIPULATE UPLOADED MEDIA (FIT, ROTATE, ZOOM)
           ========================================================= */
        function renderMediaSlot(slot) {
            const state = mediaState[slot];
            const card = document.getElementById(slot + 'Card');
            const placeholder = document.getElementById(slot + 'Placeholder');
            const img = document.getElementById(slot + 'Preview');

            if (!state.dataUrl) {
                card.classList.remove('has-image');
                placeholder.style.display = 'flex';
                img.src = '';
                img.style.display = 'none';
                if (slot === 'iqama') {
                    document.getElementById('iqamaPdfBox').style.display = 'none';
                }
                return;
            }

            card.classList.add('has-image');
            placeholder.style.display = 'none';

            if (slot === 'iqama' && state.type === 'pdf') {
                img.style.display = 'none';
                const pdfBox = document.getElementById('iqamaPdfBox');
                pdfBox.style.display = 'flex';
                document.getElementById('iqamaPdfName').textContent = state.fileName || 'Iqama_Document.pdf';
                document.getElementById('iqamaPdfMeta').textContent = (state.fileSize ? state.fileSize + ' • ' : '') + 'Click View to inspect PDF';

                // Hide image-only transform buttons for PDF
                ['iqamaFitBtn', 'iqamaRotBtn', 'iqamaZoomInBtn', 'iqamaZoomOutBtn'].forEach(id => {
                    document.getElementById(id).style.display = 'none';
                });
            } else {
                if (slot === 'iqama') {
                    document.getElementById('iqamaPdfBox').style.display = 'none';
                    ['iqamaFitBtn', 'iqamaRotBtn', 'iqamaZoomInBtn', 'iqamaZoomOutBtn'].forEach(id => {
                        document.getElementById(id).style.display = 'inline-flex';
                    });
                }

                img.src = state.dataUrl;
                img.style.display = 'block';
                img.classList.toggle('fit-cover', state.fit === 'cover');
                img.style.transform = `rotate(${state.rotate}deg) scale(${state.scale})`;

                const fitBtn = document.getElementById(slot + 'FitBtn');
                if (fitBtn) {
                    fitBtn.textContent = state.fit === 'cover' ? 'Full' : 'Fill';
                }
            }
        }

        function toggleFit(slot) {
            const state = mediaState[slot];
            if (!state.dataUrl || state.type === 'pdf') return;
            state.fit = state.fit === 'cover' ? 'contain' : 'cover';
            renderMediaSlot(slot);
        }

        function rotateMedia(slot) {
            const state = mediaState[slot];
            if (!state.dataUrl || state.type === 'pdf') return;
            state.rotate = (state.rotate + 90) % 360;
            renderMediaSlot(slot);
        }

        function zoomMedia(slot, delta) {
            const state = mediaState[slot];
            if (!state.dataUrl || state.type === 'pdf') return;
            state.scale = Math.min(2.4, Math.max(0.6, +(state.scale + delta).toFixed(2)));
            renderMediaSlot(slot);
        }

        function clearMedia(slot) {
            mediaState[slot] = {
                dataUrl: '',
                type: 'image',
                fileName: '',
                fileSize: '',
                fit: slot === 'photo' ? 'cover' : 'contain',
                rotate: 0,
                scale: 1
            };
            document.getElementById(slot + 'Input').value = '';
            renderMediaSlot(slot);
            showToast((slot === 'photo' ? 'Photo' : 'Iqama') + ' removed');
        }

        /* =========================================================
           FULLSCREEN LIGHTBOX PREVIEW
           ========================================================= */
        function openLightbox(slot) {
            const state = mediaState[slot];
            if (!state.dataUrl) return;

            const title = document.getElementById('lightboxTitle');
            const body = document.getElementById('lightboxBody');
            title.textContent = slot === 'photo' ? 'EMPLOYEE PHOTO — FULL VIEW' : 'IQAMA DOCUMENT — FULL VIEW';
            body.innerHTML = '';

            if (state.type === 'pdf') {
                const iframe = document.createElement('iframe');
                iframe.src = state.dataUrl;
                iframe.style.width = '78vw';
                iframe.style.height = '75vh';
                iframe.style.border = 'none';
                iframe.style.borderRadius = '6px';
                iframe.style.background = '#FFFFFF';
                body.appendChild(iframe);
            } else {
                const img = document.createElement('img');
                img.src = state.dataUrl;
                img.style.transform = `rotate(${state.rotate}deg)`;
                body.appendChild(img);
            }

            document.getElementById('lightboxModal').classList.add('open');
        }

        /* =========================================================
           FORM DATA & LOCALSTORAGE DATABASE SYSTEM
           ========================================================= */
        function getFormValues() {
            return {
                name: document.getElementById('empName').value.trim(),
                code: document.getElementById('empCode').value.trim(),
                nationality: document.getElementById('empNationality').value.trim(),
                phone: document.getElementById('empPhone').value.trim(),
                email: document.getElementById('empEmail').value.trim(),
                position: document.getElementById('empPosition').value.trim(),
                department: document.getElementById('empDepartment').value.trim(),
                iqamaNumber: document.getElementById('empIqama').value.trim(),
                iqamaExpiry: document.getElementById('empIqamaExpiry').value,
                joiningDate: document.getElementById('empJoiningDate').value,
                emergency: document.getElementById('empEmergency').value.trim()
            };
        }

        function setFormValues(data) {
            document.getElementById('empName').value = data.name || '';
            document.getElementById('empCode').value = data.code || '';
            document.getElementById('empNationality').value = data.nationality || '';
            document.getElementById('empPhone').value = data.phone || '';
            document.getElementById('empEmail').value = data.email || '';
            document.getElementById('empPosition').value = data.position || '';
            document.getElementById('empDepartment').value = data.department || '';
            document.getElementById('empIqama').value = data.iqamaNumber || '';
            document.getElementById('empIqamaExpiry').value = data.iqamaExpiry || '';
            document.getElementById('empJoiningDate').value = data.joiningDate || '';
            document.getElementById('empEmergency').value = data.emergency || '';
        }

        function getAllRecords() {
            try {
                const raw = localStorage.getItem(STORAGE_KEY_RECORDS);
                return raw ? JSON.parse(raw) : [];
            } catch (e) {
                console.error('Error reading records:', e);
                return [];
            }
        }

        function saveAllRecords(records) {
            localStorage.setItem(STORAGE_KEY_RECORDS, JSON.stringify(records));
            updateSavedCountBadge();
        }

        function updateSavedCountBadge() {
            const count = getAllRecords().length;
            document.getElementById('savedCountBadge').textContent = count;
        }

        function updateRecordStatusPill(isEditing, name) {
            const dot = document.getElementById('statusDot');
            const text = document.getElementById('statusText');
            if (isEditing) {
                dot.classList.add('editing');
                text.textContent = 'Editing: ' + (name || 'Saved Record');
            } else {
                dot.classList.remove('editing');
                text.textContent = 'New Employee Record';
            }
        }

        function saveCurrentEmployee() {
            const fields = getFormValues();
            if (!fields.name && !fields.iqamaNumber) {
                showToast('Please enter at least Employee Name or Iqama Number');
                document.getElementById('empName').focus();
                return;
            }

            const records = getAllRecords();
            const nowIso = new Date().toISOString();

            const recordPayload = {
                id: currentRecordId || ('emp_' + Date.now()),
                updatedAt: nowIso,
                fields,
                media: {
                    photo: { ...mediaState.photo },
                    iqama: { ...mediaState.iqama }
                }
            };

            const existingIndex = records.findIndex(r => r.id === recordPayload.id);
            if (existingIndex >= 0) {
                records[existingIndex] = recordPayload;
            } else {
                records.unshift(recordPayload);
            }

            try {
                saveAllRecords(records);
                currentRecordId = recordPayload.id;
                updateRecordStatusPill(true, fields.name || fields.iqamaNumber);
                showToast('Employee record saved successfully!');
            } catch (err) {
                console.error(err);
                showToast('Storage limit reached! Export JSON backup or use smaller files.');
            }
        }

        function openRecordsModal() {
            document.getElementById('recordSearchInput').value = '';
            renderSavedRecords();
            document.getElementById('recordsModal').classList.add('open');
        }

        function renderSavedRecords() {
            const container = document.getElementById('recordsListContainer');
            const query = document.getElementById('recordSearchInput').value.trim().toLowerCase();
            const records = getAllRecords();

            const filtered = records.filter(rec => {
                if (!query) return true;
                const f = rec.fields || {};
                return (
                    (f.name && f.name.toLowerCase().includes(query)) ||
                    (f.code && f.code.toLowerCase().includes(query)) ||
                    (f.iqamaNumber && f.iqamaNumber.toLowerCase().includes(query)) ||
                    (f.position && f.position.toLowerCase().includes(query)) ||
                    (f.nationality && f.nationality.toLowerCase().includes(query))
                );
            });

            if (filtered.length === 0) {
                container.innerHTML = `
                    <div class="empty-state">
                        <p style="font-weight:700; color:#374151; margin-bottom:6px;">No Saved Employee Records Found</p>
                        <p style="font-size:12.5px;">Fill out the employee sheet and click <strong>"Save Employee"</strong> to store records here.</p>
                    </div>
                `;
                return;
            }

            container.innerHTML = `<div class="emp-grid">${filtered.map(rec => {
                const f = rec.fields || {};
                const hasPhoto = rec.media && rec.media.photo && rec.media.photo.dataUrl;
                const hasIqama = rec.media && rec.media.iqama && rec.media.iqama.dataUrl;
                const thumbHtml = hasPhoto
                    ? `<img src="${rec.media.photo.dataUrl}" alt="Photo">`
                    : `<span>NO PHOTO</span>`;

                return `
                    <div class="emp-item">
                        <div class="emp-thumb">${thumbHtml}</div>
                        <div class="emp-info">
                            <div class="emp-name">${escapeHtml(f.name || 'Unnamed Employee')}</div>
                            <div class="emp-sub">${escapeHtml(f.position || 'No Position')} ${f.code ? '• ' + escapeHtml(f.code) : ''}</div>
                            <div class="emp-sub">Iqama: <strong>${escapeHtml(f.iqamaNumber || '—')}</strong></div>
                            <div class="emp-badges">
                                <span class="mini-badge ${hasPhoto ? 'ok' : ''}">${hasPhoto ? '✓ Photo' : 'No Photo'}</span>
                                <span class="mini-badge ${hasIqama ? 'ok' : ''}">${hasIqama ? '✓ Iqama' : 'No Iqama'}</span>
                            </div>
                        </div>
                        <div class="emp-actions">
                            <button type="button" class="btn-xs primary" onclick="loadRecordIntoForm('${rec.id}')">Load</button>
                            <button type="button" class="btn-xs" onclick="duplicateRecord('${rec.id}')">Copy</button>
                            <button type="button" class="btn-xs danger" onclick="deleteRecord('${rec.id}')">Delete</button>
                        </div>
                    </div>
                `;
            }).join('')}</div>`;
        }

        function loadRecordIntoForm(id) {
            const records = getAllRecords();
            const rec = records.find(r => r.id === id);
            if (!rec) return;

            currentRecordId = rec.id;
            setFormValues(rec.fields || {});

            mediaState.photo = rec.media && rec.media.photo
                ? { ...rec.media.photo }
                : { dataUrl: '', type: 'image', fileName: '', fileSize: '', fit: 'cover', rotate: 0, scale: 1 };

            mediaState.iqama = rec.media && rec.media.iqama
                ? { ...rec.media.iqama }
                : { dataUrl: '', type: 'image', fileName: '', fileSize: '', fit: 'contain', rotate: 0, scale: 1 };

            renderMediaSlot('photo');
            renderMediaSlot('iqama');
            updateRecordStatusPill(true, rec.fields.name || rec.fields.iqamaNumber);
            closeModal('recordsModal');
            showToast('Loaded: ' + (rec.fields.name || 'Employee Record'));
        }

        function duplicateRecord(id) {
            const records = getAllRecords();
            const rec = records.find(r => r.id === id);
            if (!rec) return;

            const copy = JSON.parse(JSON.stringify(rec));
            copy.id = 'emp_' + Date.now();
            copy.updatedAt = new Date().toISOString();
            copy.fields.name = (copy.fields.name || 'Employee') + ' (Copy)';
            records.unshift(copy);
            saveAllRecords(records);
            renderSavedRecords();
            showToast('Record duplicated');
        }

        function deleteRecord(id) {
            const records = getAllRecords().filter(r => r.id !== id);
            saveAllRecords(records);
            if (currentRecordId === id) {
                currentRecordId = null;
                updateRecordStatusPill(false);
            }
            renderSavedRecords();
            showToast('Record deleted');
        }

        /* =========================================================
           JSON EXPORT & IMPORT BACKUP
           ========================================================= */
        function exportBackupJSON() {
            const records = getAllRecords();
            if (records.length === 0) {
                showToast('No saved records to export');
                return;
            }
            const blob = new Blob([JSON.stringify(records, null, 2)], { type: 'application/json' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `MeatPort_Employees_Backup_${new Date().toISOString().slice(0, 10)}.json`;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
            showToast('Backup JSON downloaded');
        }

        function importBackupJSON(input) {
            const file = input.files && input.files[0];
            if (!file) return;

            const reader = new FileReader();
            reader.onload = (e) => {
                try {
                    const imported = JSON.parse(e.target.result);
                    if (!Array.isArray(imported)) throw new Error('Invalid format');

                    const existing = getAllRecords();
                    const map = new Map(existing.map(item => [item.id, item]));
                    imported.forEach(item => {
                        if (item && item.id && item.fields) {
                            map.set(item.id, item);
                        }
                    });

                    saveAllRecords(Array.from(map.values()));
                    renderSavedRecords();
                    showToast(`Imported ${imported.length} employee record(s)`);
                } catch (err) {
                    showToast('Invalid JSON backup file');
                }
                input.value = '';
            };
            reader.readAsText(file);
        }

        /* =========================================================
           RESET, SAMPLE DATA & PRINT
           ========================================================= */
        function resetSheet(notify = false) {
            currentRecordId = null;
            document.getElementById('infoForm').reset();
            clearMedia('photo');
            clearMedia('iqama');
            updateRecordStatusPill(false);
            if (notify) showToast('Form cleared for new employee');
        }

        function loadSampleData() {
            currentRecordId = null;
            updateRecordStatusPill(false);

            setFormValues({
                name: 'Tariq Al-Mansoor',
                code: 'MP-1084',
                nationality: 'Saudi Arabian',
                phone: '+966 55 482 9104',
                email: 'tariq.almansoor@meatport.sa',
                position: 'Cold Chain & Quality Supervisor',
                department: 'Operations — Al Khobar Branch',
                iqamaNumber: '1084927361',
                iqamaExpiry: '2027-08-15',
                joiningDate: '2024-03-01',
                emergency: 'Faisal Al-Mansoor (+966 50 319 4420)'
            });

            // Generate crisp placeholder SVG data URLs so sample prints cleanly too
            const samplePhotoSvg = `data:image/svg+xml;utf8,${encodeURIComponent(`
                <svg xmlns="http://www.w3.org/2000/svg" width="300" height="340" viewBox="0 0 300 340">
                    <rect width="300" height="340" fill="#F3F4F6"/>
                    <circle cx="150" cy="118" r="56" fill="#9CA3AF"/>
                    <path d="M55,310 C55,235 100,200 150,200 C200,200 245,235 245,310 Z" fill="#6B7280"/>
                    <text x="150" y="330" font-family="Arial" font-size="13" font-weight="bold" fill="#374151" text-anchor="middle">SAMPLE EMPLOYEE PHOTO</text>
                </svg>
            `)}`;

            const sampleIqamaSvg = `data:image/svg+xml;utf8,${encodeURIComponent(`
                <svg xmlns="http://www.w3.org/2000/svg" width="460" height="290" viewBox="0 0 460 290">
                    <rect x="6" y="6" width="448" height="278" rx="14" fill="#ECFDF5" stroke="#065F46" stroke-width="3"/>
                    <rect x="6" y="6" width="448" height="48" rx="12" fill="#065F46"/>
                    <text x="230" y="36" font-family="Arial" font-size="16" font-weight="bold" fill="#FFFFFF" text-anchor="middle">KINGDOM OF SAUDI ARABIA — RESIDENT IDENTITY (IQAMA)</text>
                    <rect x="26" y="74" width="96" height="115" rx="6" fill="#D1FAE5" stroke="#047857" stroke-width="2"/>
                    <text x="74" y="136" font-family="Arial" font-size="11" font-weight="bold" fill="#065F46" text-anchor="middle">ID PHOTO</text>
                    <text x="145" y="96" font-family="Arial" font-size="14" font-weight="bold" fill="#111827">Name: TARIQ AL-MANSOOR</text>
                    <text x="145" y="124" font-family="Arial" font-size="14" font-weight="bold" fill="#B62025">ID No: 1084927361</text>
                    <text x="145" y="152" font-family="Arial" font-size="13" fill="#374151">Occupation: Quality Supervisor</text>
                    <text x="145" y="180" font-family="Arial" font-size="13" fill="#374151">Employer: MEAT PORT COMPANY</text>
                    <text x="230" y="254" font-family="Arial" font-size="12" font-weight="bold" fill="#065F46" text-anchor="middle">SAMPLE SCANNED IQAMA COPY</text>
                </svg>
            `)}`;

            mediaState.photo = {
                dataUrl: samplePhotoSvg,
                type: 'image',
                fileName: 'sample_photo.svg',
                fileSize: '',
                fit: 'contain',
                rotate: 0,
                scale: 1
            };

            mediaState.iqama = {
                dataUrl: sampleIqamaSvg,
                type: 'image',
                fileName: 'sample_iqama.svg',
                fileSize: '',
                fit: 'contain',
                rotate: 0,
                scale: 1
            };

            renderMediaSlot('photo');
            renderMediaSlot('iqama');
            showToast('Sample employee profile loaded');
        }

        function printDocument() {
            const empName = document.getElementById('empName').value.trim();
            const originalTitle = document.title;
            if (empName) {
                document.title = `Meat_Port_Employee_${empName.replace(/\s+/g, '_')}`;
            }
            window.print();
            setTimeout(() => {
                document.title = originalTitle;
            }, 500);
        }

        /* =========================================================
           MODAL & SECURITY HELPERS
           ========================================================= */
        function closeModal(modalId) {
            document.getElementById(modalId).classList.remove('open');
        }

        function closeModalOnBackdrop(event, modalId) {
            if (event.target.id === modalId) {
                closeModal(modalId);
            }
        }

        function escapeHtml(str) {
            return String(str)
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;');
        }
    </script>
</body>
</html>
