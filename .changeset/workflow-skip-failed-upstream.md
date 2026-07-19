---
"@gradio/workflowcanvas": patch
---

fix: skip downstream `gr.Workflow` fn nodes when an upstream node fails instead of running them with `null` inputs
