# Investigating SSH failures with Wazuh

After I hardened SSH on a Debian endpoint in my homelab, I ran into a problem with my detection rules. The endpoint was logging failed public-key attempts, but the response I expected never triggered.

I wanted to keep the SSH configuration in place. That meant following an authentication failure from the endpoint through Wazuh and finding out where the detection stopped.

## From one event to a temporary block

1. **Identify the event.** I generated controlled authentication failures and confirmed that Wazuh rule `5716` detected each one as a failed public-key attempt.
2. **Correlate repeated failures.** I wrote rule `100120` around the event my endpoint actually produced. I set the frequency to three and the alert level to 10.
3. **Verify the response.** I found the correlation alert and then checked separately for the `Host Blocked by firewall-drop Active Response` event.
4. **Check recovery.** I successfully reconnected over SSH after the temporary response window expired.

[Individual event](evidence/05-ssh-detection/rule-5716-event-details.png) · [Correlation evidence](evidence/05-ssh-detection/rule-100120-correlation-event-list.png) · [Active Response event](evidence/06-active-response/firewall-drop-host-blocked-event.png)

## What changed after hardening

I started with a CIS-based Security Configuration Assessment (SCA) and compared the results after my changes. I also used `sshd -T` to check the settings the SSH daemon would actually use.

| Assessment | Passed | Failed | Not applicable | Wazuh score |
| --- | ---: | ---: | ---: | ---: |
| [Baseline](evidence/01-baseline/sca-initial-baseline-45-percent.png) | 86 | 102 | 19 | 45% |
| [After hardening](evidence/03-security-hardening/sca-final-score-49-percent.png) | 93 | 95 | 19 | 49% |

The SSH checks for message authentication codes (`33168`) and forwarding (`33161`) both passed. Another result took more investigation. Wazuh continued to report check `33300` as failed, but my manual review of `/etc/passwd` didn’t reproduce the condition. I kept the failed result in the report alongside my [validation evidence](docs/03-security-hardening.md).

## What I could verify

I tested File Integrity Monitoring by changing a file and restoring it. Wazuh recorded both changes, and the [line-level comparison](evidence/04-file-integrity-monitoring/fim-modification-diff-no-to-yes.png) showed exactly what changed. I hadn’t enabled user attribution on that test path, so I couldn’t use those events to establish who made the edit.

I also compared the installed packages with the running kernel. I left several kernel findings open for monitoring and documented a legacy account that still needed review.

This was a controlled exercise on one Debian endpoint. The most useful lesson for me was to check each stage independently. Seeing an authentication alert told me the agent was reporting. I still needed separate evidence that the correlation rule fired, the response ran and access returned.

## Project records

- [Architecture diagram](architecture/homelab-siem-architecture.png) and [endpoint baseline](docs/01-baseline.md)
- [Vulnerability review](docs/02-vulnerability-management.md) and [file integrity tests](docs/04-file-integrity-monitoring.md)
- [SSH detection](docs/05-ssh-detection.md) and [Active Response](docs/06-active-response.md)
- [Findings and limitations](docs/07-findings-results-lessons.md), [full report](docs/PROJECT_DOCUMENTATION.md) and [evidence index](docs/EVIDENCE_INDEX.md)
