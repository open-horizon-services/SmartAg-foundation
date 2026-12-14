# Device on-boarding API calls (this repo)

Evidence map for issue #1 ("Identify existing Open Horizon API calls for
on-boarding, modifying, registering, un-registering, identifying Edge
Node to use"), assuming the Edge Node already exists, is registered with
the Edge Gateway, and the Scenario One A workloads ("extend a network to
local devices", "connect to local devices") are deployed and running.

All calls found in this repo are `hzn` CLI invocations (which wrap the
Exchange/Agent APIs); there are no direct REST calls to the Exchange or
AgBot APIs in the scripts, except the Docker-registry probe noted below.
No secret values are reproduced here.

## On-board / register an Edge Node (agent side, run on the node)

```shell
hzn unregister -Df
hzn register --policy /var/automationhub/edgenode_capabilities.json
```

- `sdk/edgenode/var/automationhub/register_node.sh:8,11` — unregister any
  previous registration, then register with the capabilities policy file.
- `tools/start_local_edgeserver:231,234` — the same two calls run over SSH
  (`sudo $EDGE_NODE_VARS sh -c 'hzn unregister -rDf'` /
  `'hzn register --policy /var/automationhub/edgenode_capabilities.json'`)
  when provisioning a node.

Node identity/environment the agent is configured with
(`sdk/edgenode/etc/default/horizon.template`, `sdk/bin/get_node_env:28`,
`tools/start_local_edgeserver:192-197`): `HZN_EXCHANGE_URL`
(`http://<edgeserver>:3090/v1`), `HZN_FSS_CSSURL` (`http://<edgeserver>:9443/`),
`HZN_NODE_ID`, `HZN_AGENT_PORT=8510`, `HZN_AGBOT_URL`
(`http://<edgeserver>:3111`).

## Identify / inspect a registered Edge Node (exchange side)

| Call | Where |
| --- | --- |
| `hzn exchange node list` | `sdk/bin/list_nodes:7` |
| `hzn exchange node listpolicy <node>` | `sdk/bin/get_node_capabilities:28` |
| `hzn exchange node listerrors <node>` | `sdk/bin/get_node_last_error:24` (note: script currently hard-codes `myorg/example-edge-node`) |
| `hzn exchange version` (wait-for-Exchange probe) | `sdk/bin/wait_edgeserver_ready:12` |

## Modify: publish a service and target it at a node

```shell
hzn exchange service publish -O -f <stack>/<service>/*.definition.json --pull-image
hzn exchange deployment addpolicy -f /tmp/deployment_policy_update.json $HZN_ORG_ID/policy-<stack>-<service>
```

- `tools/build_and_deploy:105,111-112` — build/push the image, publish the
  service definition, then add the deployment policy rendered from
  `tools/deployment_templates/deployment_policy_edge_node.json` (other
  location/testlab/production variants live in the same directory;
  `sdk/templates/` holds the stack/service templates).

## Un-register / remove

| Call | Where |
| --- | --- |
| `hzn unregister -Df` / `hzn unregister -rDf` (agent side) | `sdk/edgenode/var/automationhub/register_node.sh:8`; `tools/start_local_edgeserver:231` |
| `hzn ex node rm <node> -f` (exchange side) | `sdk/bin/purge_all_nodes:7` |
| `hzn exchange deployment ls`, then `hzn exchange deployment removepolicy <policy> -f` | `sdk/bin/purge_all_deployments:6-7` |

## The gap for Scenario One B

Nothing in this repo implements a distinct API for on-boarding *local
devices behind the gateway* (as opposed to the Edge Node itself): the
calls above register/unregister/inspect the Edge Node and manage its
services/deployment policies. There is no code here that maps a local
(non-Horizon) device to a node/service registration — that mapping is
presumably the job of the "extend/connect to local devices" workloads
(Scenario One A), which are not in this repo. The only non-`hzn` HTTP
call is a Docker registry probe (`tools/build_and_deploy:72`,
`GET https://<edgeserver>:5000/v2/_catalog`).

**Next step (owner needed):** confirm against the Scenario One B
wiki page whether the configurator should (a) wrap the `hzn` calls above
in a small service API, or (b) call the Exchange/Agent REST APIs
directly — and, either way, which workload owns local-device identity
after `hzn register` succeeds. Until that decision, the table above is
the complete, verifiable surface in this repo.
