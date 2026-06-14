# PowerMeter

**PowerMeter** is a lightweight, cross-platform Kotlin + Jetpack Compose Desktop utility for **Tektronix PWS4205 Power Monitors**, rewritten from Python to deliver native desktop UI responsiveness and smooth interactive telemetry visualization.

---

## 🌟 Key Features

*   **🔌 CLI Data Collection**
    *   **Direct VISA Control**: Establishes high-speed communication with the Tektronix PWS4205 over USB.
    *   **Telemetry Logging**: Periodically captures voltage and current readings, exporting data to structured CSV format.
    *   **Flexible Configurations**: Run with custom time limits (e.g., `-d 10s`, `-d 5min`, `-d 1h`) or run indefinitely in continuous mode.
*   **📈 Real-time Live Monitoring (`--live`)**
    *   **Instant Visualization**: Displays live-updating power (W) and current (A) curves during data logging.
    *   **Optimized Performance**: Thread-safe polling buffers provide a clean 800ms UI refresh rate.
*   **🔍 Interactive CSV Replay (`--replay`)**
    *   **Dual-Chart Viewer**: Responsive Power and Current graphs rendered in an elegant, high-contrast dark theme.
    *   **Drag-to-Select Analysis**: Drag horizontally on either chart to highlight an interval and instantly view synchronized range statistics (average, minimum, maximum, standard deviation).
    *   **Perfetto-Inspired Controls**: Seamlessly pan (`A`/`D` or Arrow keys) and zoom (`W`/`S` or Arrow keys) across the timeline.
    *   **Interactive Tooltips**: Cursor-following crosshair with nearest-point matching and a precise numerical tooltip overlay.
