# Joyrouter App UI Kit

This kit is a runnable browser example for the Joyrouter 黑色主题 design system. It models an enterprise AI model gateway console using the evidence preserved from the source PDF.

## Structure

- `index.html`：browser entry, loads React, ReactDOM, Babel, `../../colors_and_type.css`, `ui-kit.css`, and every component file.
- `ui-kit.css`：layout and component styling for the applied console.
- `components/App.jsx`：app shell and state orchestration.
- `components/Sidebar.jsx`：product navigation and module groups.
- `components/TopBar.jsx`：tenant, environment, SLA, and action status.
- `components/ModelProviderList.jsx`：model/provider rail with selection state.
- `components/ModelConfigPanel.jsx`：editable model and HTTP API adapter configuration.
- `components/RoutingPipeline.jsx`：cost / latency / quality routing pipeline.
- `components/AuditTrail.jsx`：filterable audit trail and `taskid` rows.
- `components/BillingRuleEngine.jsx`：resource billing and rule engine cards.
- `components/DistributionLevels.jsx`：three-level distribution and settlement summary.

## Usage Workflow

1. Open `ui_kits/app/index.html` in the Open Design preview.
2. Inspect the shell against `preview/components-navigation.html`.
3. Reuse individual JSX files for future console prototypes.
4. Keep `../../colors_and_type.css` loaded; component visuals depend on those tokens.
5. When adding components, expose them as `window.ComponentName` so the browser entry can compose them.

## Design Notes

- The kit is console-first: side navigation, model provider rail, config workspace, audit and billing panels.
- It uses real Joyrouter product terminology from the PDF: model access, HTTP aggregation, intelligent routing, full-chain audit, `taskid`, queue governance, resource billing, and distribution.
- It references preserved source assets from `../../assets/brand/` and `../../assets/product/`.
- It does not claim to be production source code; no repository code was linked.

## Source Basis

- `../../assets/product/model-config-screen.jpg`
- `../../assets/product/http-api-routing-screen.jpg`
- `../../assets/product/audit-trail-screen.jpg`
- `../../assets/product/rules-billing-architecture.jpg`
- `../../assets/product/distribution-screen.jpg`
- `../../source_examples/evidence-component-map.md`

