# Yolov5-WebUI

A web front end for a YOLOv5 model that finds defects on printed circuit boards (PCBs). It handles sign-in, explains each defect type, and links to the detection tool.

> **This repository is the web front end only.** The YOLOv5 model and its Gradio app are not included. The dashboard links to them at `http://localhost:7860`.

## Architecture

```mermaid
flowchart TB
    U["Visitor"] --> APP["React app"]
    APP <--> AUTH["Auth0 sign-in"]
    APP -->|"signed out"| LAND["Landing page"]
    APP -->|"signed in"| DASH["PCB defect dashboard<br/>six defect types"]
    DASH -->|"opens a link"| GR["Gradio app, port 7860<br/>not in this repo"]
    GR --> Y["YOLOv5 model<br/>not in this repo"]

    classDef own fill:#dbeafe,stroke:#2563eb,color:#0f172a
    classDef other fill:#f1f5f9,stroke:#64748b,color:#0f172a
    class APP,LAND,DASH own
    class U,AUTH,GR,Y other
```

## Defects covered

| Defect | What it is |
| --- | --- |
| Spur | Unwanted copper extending from a trace |
| Open circuit | A break in a trace |
| Short circuit | An accidental link between two traces |
| Mouse bite | Small notches on the board edge |
| Missing hole | A drilled hole that should be there but isn't |
| Spurious copper | Leftover copper on the surface |

## Run it

Create a `.env` file with your Auth0 application details:

```bash
REACT_APP_AUTH_DOMAIN=your-tenant.auth0.com
REACT_APP_AUTH_CLIENT_ID=your-client-id
```

Then start the app:

```bash
npm install
npm start
```

It opens at `http://localhost:3000`. To run detections, start your own YOLOv5 Gradio app on port 7860.

## Built with

React 18, Material UI, React Router, and Auth0. The landing page started from a React and Material UI template by Alessandra do Couto.
