# PowerMeter

Welcome to PowerMeter — a Kotlin + Jetpack Compose Desktop utility for Tektronix PWS4205 Power Monitors, rewritten from Python.
🌟 Key Features

    🔌 CLI Data Collection: Connect to Tektronix PWS4205 over VISA (USB), collect voltage/current, and save to CSV with custom duration or continuous mode.
    📈 Live Monitoring (--live): Real-time plotting of power and current values during collection (refreshed every 800ms).
    🔍 Interactive CSV Replay (--replay):
        Interactive dual-charts (Power & Current) with dark theme.
        Drag-to-select specific ranges for synchronized statistic updates (avg, min, max, std).
        Perfetto-like keyboard shortcuts (W/A/S/D or arrow keys) for smooth zooming and panning.
        Mouse hover tooltips for precise data inspection.
