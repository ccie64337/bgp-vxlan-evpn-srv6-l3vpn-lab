# BL freeform configuration in NDFC

## Where it is stored

The BL freeform configuration is not a separate file inside NDFC. It is stored
in the `switch_freeform_config` policy for the switch, in the policy field
`nvPairs.CONF`.

Current policies:

| Switch | Fabric | Serial | Policy |
|---|---|---|---|
| BL11 | DC01 | `9MI4E95FYN3` | `POLICY-631330` |
| BL21 | DC02 | `9VLPEGIJPJ4` | `POLICY-631340` |

Sanitized copies are in:

```text
ndfc/freeform/BL11.cfg
ndfc/freeform/BL21.cfg
```

Replace every `<REDACTED>` value before deploying.

## NDFC UI path

1. Open **Manage → Fabrics**.
2. Select **DC01** or **DC02**.
3. Open the **Switches** tab.
4. Click **BL11** or **BL21**.
5. Open the **Policies** tab.
6. Locate the policy:
   - BL11: `POLICY-631330` — `switch_freeform_config`
   - BL21: `POLICY-631340` — `switch_freeform_config`
7. Edit the policy.
8. Replace the **Freeform Config / CONF** content with the desired file.
9. Save the policy.
10. Deploy the policy to the switch.

To create a new freeform policy instead of editing the existing one, use
**Add Policy / Create Policy**, choose `switch_freeform_config`, set switch
scope and priority `2001`, then paste the CLI content.

## Deploy with NDFC API

Base URL:

```text
https://10.0.0.40/appcenter/cisco/ndfc/api/v1/lan-fabric/rest
```

Read the current policy:

```bash
GET /control/policies/POLICY-631330
```

Update the policy by replacing `nvPairs.CONF` with the contents of
`ndfc/freeform/BL11.cfg`:

```bash
PUT /control/policies/POLICY-631330
```

Deploy only the switch:

```bash
POST /control/fabrics/DC01/config-deploy/9MI4E95FYN3?forceShowRun=true
```

For BL21:

```bash
PUT  /control/policies/POLICY-631340
POST /control/fabrics/DC02/config-deploy/9VLPEGIJPJ4?forceShowRun=true
```

Do not use **Config Save / Recalculate** for this workflow unless necessary.
On this NDFC build, that operation can rediscover the running config and
recreate generated interface policies.
