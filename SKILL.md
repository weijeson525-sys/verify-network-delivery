# Verify Network Delivery

## Check the host before you run a tunnel

- Run a capability check for tunnel creation before you install a tunnel client and stop if the host cannot create a virtual network interface.

- Read the host plan terms before you run a proxy or VPN workload and stop if the plan forbids that use.

- List services that restart on boot and disable any tunnel service before you pause or leave a host that may be suspended.

## Verify with a real task not a probe

- Treat a TCP connect or a short probe as a screen only and never present it as proof that a node works.

- Complete a full page or file download through the endpoint and check the byte count and the exit address against the expected value.

- Reject an endpoint that breaks a secure connection with a changed certificate or that fails a complete download even if a probe passed.

- Record the verification time and the exact checks that passed so a later reader can see what was proven.

## Re-verify at delivery time

- Run a fresh standalone verification in the delivery session for any file or endpoint you hand to the user and do not rely on pool membership or an earlier check.

- Prefer a pooled service with automatic replacement over a single volunteer endpoint and state the expected lifetime of a single endpoint when you must deliver one.

- Distinguish the path you tested from the path the user will use and do not claim the endpoint works for the user on the basis of your test path alone.

- Withdraw a delivered file at once when a fresh check shows it offline or its exit address differs from the record.

## Present the result with its limits

- Present each endpoint with its category and its verification result and keep residential and datacenter endpoints in separate groups.

- State what the verification did not prove and what the user must still test on their own network.

- Offer a pooled or paid stable option when a single free endpoint cannot meet the need for stability.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Use a pooled endpoint service with health checks and automatic replacement when stability matters more than a single fixed exit address.

- Use a paid static endpoint with a clear plan allowance when free volunteer endpoints drift too fast to meet the need.
