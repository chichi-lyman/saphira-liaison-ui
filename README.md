# Saphira Liaison UI 🖥️🌐

**Interactive Visual Liaison Dashboard & Message Router Interface**  
*Part of the [ChelseaWoods](https://github.com/chichi-lyman/ChelseaWoods) ecosystem by [@chichi-lyman](https://github.com/chichi-lyman)*

---

## 📌 Overview
`saphira-liaison-ui` is the frontend visual control panel for monitoring and interacting with the `velqi-liaison` communication bridge. It provides a clean, responsive web interface to track external API handshakes, inspect translated JSON payloads, and chat directly with active agent nodes.

---

## ⚙️ Core Architecture & Modules

| Module / Directory | Technology | Operational Focus |
| :--- | :--- | :--- |
| **`components/dashboard`** | React / Tailwind | Renders live message logs, node status indicators, and bridge metrics. |
| **`services/socket`** | WebSockets | Listens for real-time telemetry updates streamed from `velqi-liaison`. |
| **`styles/theme`** | CSS / UI | Implements Y2K cyberpunk girly aesthetics and sleek glassmorphism panels. |

---

## 🚀 Starter Liaison Component (`BridgeMonitor.tsx`)

Here is a core React component to place inside your `saphira-liaison-ui` repository to display live bridge status:

```tsx
// components/dashboard/BridgeMonitor.tsx
import React, { useState, useEffect } from 'react';

export const BridgeMonitor: React.FC = () => {
  const [bridgeStatus, setBridgeStatus] = useState({
    status: "CONNECTED",
    activeNode: "velqi-liaison",
    packetsProcessed: 1420,
    latency: "12ms"
  });

  return (
    <div style={{ background: '#0d0d1a', color: '#ff77ff', padding: '20px', fontFamily: 'monospace', borderRadius: '12px', border: '1px solid #ff00ff55' }}>
      <h2>🌐 SAPHIRA LIAISON CONTROL PANEL</h2>
      <p><strong>Bridge Node:</strong> {bridgeStatus.activeNode}</p>
      <p><strong>Status:</strong> <span style={{ color: '#00ffcc' }}>{bridgeStatus.status}</span></p>
      <p><strong>Packets Handled:</strong> {bridgeStatus.packetsProcessed}</p>
      <p><strong>Latency:</strong> {bridgeStatus.latency}</p>
      <hr style={{ borderColor: '#ff00ff33' }} />
      <button 
        onClick={() => alert("Syncing bridge payload packets...")}
        style={{ background: '#ff00ff', color: '#fff', border: 'none', padding: '10px 20px', borderRadius: '6px', cursor: 'pointer', fontWeight: 'bold' }}
      >
        DISPATCH LIAISON SYNC
      </button>
    </div>
  );
};

export default BridgeMonitor;


# saphira-liaison-ui
"A sophisticated, liquid glassmorphism interface for strategic organizational liaison and high-fidelity intelligence synthesis. Engineered for the Lead Architect."
