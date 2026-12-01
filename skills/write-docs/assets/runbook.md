# Runbook template

Based on the runbook template of [The Good Docs Project](https://thegooddocsproject.dev/). Replace
each `<...>` field with text that follows its rule. Delete a section marked *optional* when it does
not apply; keep every other section, in this order. Repeat a block marked *repeat* for each item.

````markdown
# Runbook: <system or process>

The purpose of this runbook is to operate <system or process> and to respond to its alerts. This
runbook is intended for <team or role>.

- **Service:** <service, cluster or environment it covers>
- **Last tested:** <YYYY-MM-DD, the date the steps were last run>

## Roles and responsibilities

- **<team or role>:** <what they do in this process>

### Contacts

- **<team name>:** <channel, alias or on-call rotation; never a personal address>

### Permissions

<role> is required to <task>.

## Variables

```sh
<one VARIABLE=value line per variable the commands below use, for example the kube context, namespace or Terraform workspace>
```

## Procedures

### <repeat: How to <verb> <object>, for a routine task: setup, health check, maintenance>

1. <imperative action, command and the result that shows it worked>

## Known issues and troubleshooting

### <repeat: alert name, or the symptom when no alert exists>

- **Alert:** <alert name and link to its definition, or "None: reported by <source>">
- **Symptoms:** <what the on-call sees: alert text, dashboard panel, error message, user report>
- **Impact:** <who or what is affected, the SLO it burns, how urgent the response is>

Diagnosis:

1. <read-only command, and how to read its output: "if X, go to mitigation A; if Y, go to mitigation B">

Mitigation <A: name>:

1. <command, and the result that shows it worked>

Rollback: <how to undo each mitigation, in the same order>

Verification: <the command, metric or alert state that proves recovery, and how long to watch it>

## Backup and recovery

<optional, required when the system holds state: how to restore the latest backup, then how to confirm the backup or the restore worked, as numbered steps>

## Incident management

<the flowchart from detection to closure: confirm the incident, set its severity, resolve it through the Known issues entry, report the root cause and update this runbook>

### Escalation procedures

<the flowchart of escalation: each condition or time box, to whom, through which channel, and the facts to include>

## Supporting documentation

- <link to the configuration reference, dashboards, alert definitions, postmortems, with one line each>
````

- Diagnosis commands are read-only. Every command that changes state sits under a Procedure, a
  Mitigation or a Rollback.
- Every command is one the on-call can paste: variables declared in the Variables block.
- An alert links to its Known issues entry by anchor, so the on-call lands on it directly.
