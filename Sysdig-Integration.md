## Sysdig
[Sysdig Monitor](https://sysdig.com/products/monitor/) provides system-level monitoring of Kubernetes hosts and the ability to create custom dashboards, alerts, and operational-level captures to diagnose application or platform-level issues.

## New SPAR on Sysdig
The integration is based on the OpenShift namespace (license plate): **b9d53b**.

## Permissions
Team members are granted access through Sysdig config yml file, located inside `tools` folder on SPAR repository. If you need to change someone's permission, don't forget to update and apply changes:

```sh
oc apply -f tools/b9d53b-sysdig.yml
```

If you need some assistance, you may look for Paulo Cruz (paulo.cruz@gov.bc.ca).

## SPAR Links
- **Sysdig OpenID BCDevOps Login:** https://app.sysdigcloud.com/api/oauth/openid/bcdevops
- **SPAR Backend Dashboard:** https://app.sysdigcloud.com/#/dashboards/417225?last=3600

## References
- **Set up a team in Sysdig Monitor:** https://developer.gov.bc.ca/docs/default/component/platform-developer-docs/docs/app-monitoring/sysdig-monitor-setup-team/