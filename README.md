# Kite FDaaS - Vanilla HTML/CSS Prototype

A zero-dependency, browser-ready prototype for **Project Kite** — Salesforce Marketing Cloud's Fraud Detection as a Service (FDaaS) platform.

## Overview

This prototype demonstrates the user interface and interactions for Kite, an intelligent middleware layer designed to identify and block non-billable events (AIT, Scripting Arbitrage, and Billing Evasion) for Salesforce Marketing Cloud.

**Tech Stack:**
- Pure HTML5 (semantic markup)
- Pure CSS3 (custom properties, grid, flexbox)
- Vanilla JavaScript (ES6+)
- **Zero dependencies** - no frameworks, libraries, or build tools

## Features

### Pages

1. **Dashboard** (`index.html`) - Overview with KPI cards, charts, and recent alerts
2. **Revenue Recovery Heatmap** (`heatmap.html`) - Interactive grid showing org-level revenue leakage
3. **AIT Interceptor** (`ait-interceptor.html`) - Live feed of blocked premium-rate SMS traffic
4. **Agentforce Velocity Governor** (`agentforce.html`) - Agent monitoring with kill-switch controls
5. **Billing Recovery** (`billing-recovery.html`) - RaiseError() payload tracking with detail modals
6. **Security Intelligence** (`security.html`) - Tabbed view for temporal fingerprinting, scope creep, and ghost integrations
7. **Alerts & Kill-Switch** (`alerts.html`) - Expandable alert stream with active kill-switch management
8. **Settings** (`settings.html`) - Configuration for thresholds, rules, and integrations

### Design Features

- **Dark mode by default** with light mode toggle (persists to localStorage)
- **Fully responsive** - mobile, tablet, and desktop layouts
- **Interactive components:**
  - Live-updating feeds and charts
  - Expandable table rows
  - Modal dialogs
  - Tabbed interfaces
  - Toggle switches and sliders
  - Side panels
- **CSS-based visualizations** - bar charts, donut charts, gauges, heatmaps

## File Structure

```
Cursor Kite/
├── README.md                    # This file
├── SPECIFICATION.md             # Detailed technical specification
├── style.css                    # Single shared stylesheet (all styles)
├── index.html                   # Dashboard
├── heatmap.html                 # Revenue Recovery Heatmap
├── ait-interceptor.html         # AIT Interceptor
├── agentforce.html              # Agentforce Velocity Governor
├── billing-recovery.html        # Billing Recovery
├── security.html                # Security Intelligence
├── alerts.html                  # Alerts & Kill-Switch Console
└── settings.html                # Settings & Configuration
```

## Getting Started

### Running the Prototype

**No installation or build process required!** Simply:

1. Navigate to the project folder
2. Open any `.html` file in a modern web browser:
   - `index.html` - Start here for the main dashboard
   - Or open any other page directly

**Recommended browsers:**
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

### Navigation

- Use the **sidebar navigation** to switch between pages
- Click the **moon/sun icon** in the top bar to toggle dark/light mode
- On mobile, tap the **hamburger menu** to open/close the sidebar

## Key Interactions

### Dashboard
- View KPI metrics and trend charts
- Click any alert row to navigate to the Alerts page
- Use quick links to jump to specific tools

### Revenue Heatmap
- Click any heatmap cell to view org details in the side panel
- Adjust the threshold slider to filter by ratio
- Search for specific orgs using the search box

### AIT Interceptor
- Watch the live feed auto-update with blocked events
- Toggle between "Live" and "Paused" modes
- Switch between "Soft Match" and "Hard Drop" interception modes

### Agentforce Governor
- Monitor real-time TPS gauge
- Click the red kill-switch button (confirmation required)
- Filter agents by status (All, Normal, Throttled, Killed)

### Billing Recovery
- Click any session row to open the detail modal
- View session timeline and fee calculation
- Use filters to narrow down sessions

### Security Intelligence
- Switch between tabs (Temporal Fingerprinting, Scope Creep, Headless Actors)
- Hover over activity markers on the timeline
- Review anomaly tables for risk assessment

### Alerts & Kill-Switch
- Expand alert rows to see full details
- Click "Acknowledge" to mark alerts as reviewed
- View active kill-switches at the top of the page

### Settings
- Adjust detection sensitivity with sliders
- Enable/disable kill-switch rules
- Toggle notification integrations
- Add/remove premium-rate number prefixes

## Mock Data

All data displayed in the prototype is **hardcoded** or **generated via JavaScript** for demonstration purposes. Key data includes:

- 100+ mock organizations with ratios and leakage estimates
- 12 active Agentforce agents with varying statuses
- Real-time feed simulation for AIT interception
- Sample alerts with expandable details
- Session data for billing recovery
- Security anomalies and access violations

## Design System

### Color Palette

**Dark Mode (Default):**
- Background: `#0d1117`, `#161b22`, `#21262d`
- Text: `#e6edf3`, `#8b949e`, `#6e7681`
- Accents: Blue `#58a6ff`, Green `#3fb950`, Red `#f85149`, Amber `#d29922`

**Light Mode:**
- Background: `#ffffff`, `#f6f8fa`, `#eaeef2`
- Text: `#24292f`, `#57606a`
- Accents: Blue `#0969da`, Green `#1a7f37`, Red `#cf222e`, Amber `#9a6700`

### Typography

- Font Stack: `-apple-system, BlinkMacSystemFont, "Segoe UI", "Noto Sans", Helvetica, Arial, sans-serif`
- Monospace: `ui-monospace, SFMono-Regular, "SF Mono", Menlo, Consolas, "Liberation Mono", monospace`

## Customization

### Changing Colors

Edit CSS custom properties in `style.css` under `:root` and `body.light-mode`:

```css
:root {
  --accent-blue: #58a6ff;  /* Change primary accent color */
  --bg-primary: #0d1117;   /* Change main background */
  /* ... etc */
}
```

### Adding Pages

To add a new page:

1. Create a new `.html` file
2. Copy the structure from an existing page (header, sidebar, main content)
3. Add a navigation link in the sidebar (`<nav class="sidebar-nav">`)
4. Link the shared `style.css` stylesheet

### Modifying Mock Data

Each page with dynamic data has a JavaScript section at the bottom. Look for arrays like:

- `orgData` in `heatmap.html`
- `sampleEvents` in `ait-interceptor.html`
- `sessionsData` in `billing-recovery.html`

Modify these arrays to change the displayed data.

## Browser Compatibility

- **Modern browsers only** (Chrome 90+, Firefox 88+, Safari 14+, Edge 90+)
- Uses CSS Custom Properties (CSS Variables)
- Uses CSS Grid & Flexbox
- Uses ES6 JavaScript (const, let, arrow functions, template literals)
- Uses localStorage API for theme persistence

**No polyfills included.** If you need to support older browsers, you'll need to add appropriate polyfills.

## Performance

- **Single CSS file** (~23KB uncompressed)
- **No external dependencies** - no CDN calls
- **No images** - uses emoji and Unicode icons
- **Minimal JavaScript** - only interactive behaviors
- **Fast initial load** - no bundling or transpilation required

## Accessibility

- Semantic HTML5 elements (`<header>`, `<nav>`, `<main>`, `<section>`)
- ARIA labels on icon-only buttons
- Keyboard navigation support (Tab, Enter)
- Focus indicators on all interactive elements
- Color contrast meets WCAG AA standards

## Limitations

This is a **prototype** for demonstration purposes:

- **No backend** - all data is static or simulated
- **No authentication** - no login or user management
- **No data persistence** - changes are not saved (except theme preference)
- **No real-time updates** - simulated via JavaScript timers
- **No API integration** - would need backend implementation

## Future Enhancements

To convert this prototype into a production application, you would need:

1. **Backend API** - REST or GraphQL endpoints for data
2. **Authentication** - OAuth, JWT, or session-based auth
3. **Real-time updates** - WebSockets or Server-Sent Events
4. **Database** - PostgreSQL, MongoDB, etc. for data persistence
5. **Build tooling** - Webpack, Vite, or similar for optimization
6. **Testing** - Unit, integration, and E2E tests
7. **CI/CD pipeline** - Automated deployment

## License

This prototype is provided as-is for demonstration and evaluation purposes.

## Credits

**Built with:**
- Vanilla HTML, CSS, JavaScript
- No frameworks, no libraries, no dependencies

**Designed for:**
- Salesforce Marketing Cloud - Project Kite (FDaaS)
- Internal operations and fraud detection

---

**Questions or feedback?** Contact the Project Kite team.
