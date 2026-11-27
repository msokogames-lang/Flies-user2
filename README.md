# Flies-user2
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>سوبرنت - إدارة المشتركين</title>
    <style>
        :root {
            --primary: #1e3a8a;
            --primary-light: #3b82f6;
            --bg: #f1f5f9;
            --card: #ffffff;
            --text: #0f172a;
            --text-muted: #64748b;
            --danger: #dc2626;
            --warning: #d97706;
            --border: #e2e8f0;
        }
        * { box-sizing: border-box; margin: 0; padding: 0; font-family: system-ui, -apple-system, sans-serif; }
        body { background-color: var(--bg); color: var(--text); padding-bottom: 85px; }
        
        /* Header */
        .header { background: var(--primary); color: white; padding: 20px 16px; border-bottom-left-radius: 24px; border-bottom-right-radius: 24px; box-shadow: 0 4px 12px rgba(30,58,138,0.15); }
        .header-top { display: flex; justify-content: space-between; align-items: center; margin-bottom: 12px; }
        .badge-offline { background: rgba(255,255,255,0.15); padding: 4px 12px; border-radius: 20px; font-size: 12px; display: inline-flex; align-items: center; gap: 6px; }
        .dot { width: 8px; height: 8px; background: #60a5fa; border-radius: 50%; }
        .office-title { font-size: 20px; font-weight: bold; }
        .admin-sub { font-size: 13px; opacity: 0.85; margin-top: 2px; }

        /* Container */
        .container { padding: 16px; max-width: 600px; margin: 0 auto; }

        /* Cards & Stats */
        .stats-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; margin-bottom: 16px; }
        .stat-card { background: var(--card); padding: 16px; border-radius: 16px; box-shadow: 0 2px 6px rgba(0,0,0,0.04); border: 1px solid var(--border); cursor: pointer; transition: transform 0.1s; }
        .stat-card:active { transform: scale(0.98); }
        .stat-title { font-size: 13px; color: var(--text-muted); margin-bottom: 6px; }
        .stat-value { font-size: 20px; font-weight: bold; color: var(--primary); }
        .stat-value.danger { color: var(--danger); }
        .stat-value.warning { color: var(--warning); }

        .summary-box { background: var(--card); border-radius: 16px; padding: 16px; margin-bottom: 16px; border: 1px solid var(--border); }
        .summary-row { display: flex; justify-content: space-between; align-items: center; padding: 12px 0; border-bottom: 1px solid var(--border); cursor: pointer; }
        .summary-row:last-child { border-bottom: none; }
        .row-label { display
