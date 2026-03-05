# Split Ops Checklist

## Preflight
- [ ] Agent IDs created
- [ ] Workspace paths isolated
- [ ] Channel bindings isolated
- [ ] Secret files not tracked by git

## Runtime
- [ ] Cron namespaced
- [ ] Kill switch tested
- [ ] Status files separate
- [ ] Alerts route verified

## Post-incident
- [ ] Which agent failed?
- [ ] Was blast radius limited?
- [ ] Rollback steps documented?
