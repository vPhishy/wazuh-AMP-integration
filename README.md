# wazuh-AMP-integration
Custom Wazuh decoders and detection rules for AMP (by CubeCoders). Authentication monitoring and brute-force detection


# Wazuh AMP Integration

Custom Wazuh decoders and detection rules for monitoring authentication activity in AMP (Application Management Panel) by CubeCoders.

## Overview

This project provides application-specific security monitoring for AMP administrators using Wazuh.

During testing, default Wazuh rules classified failed authentication attempts, normal two-factor authentication challenges, and rejected authentication tokens as generic authentication failures.

This integration improves detection accuracy by distinguishing these events, extracting useful security information, and correlating repeated authentication failures to identify potential brute-force activity.

## Features

- AMP authentication failure detection.
- Username and source IP extraction.
- Brute-force detection based on five failed authentication events from the same source within 60 seconds.
- Suppression of normal 2FA authentication challenges.
- Suppression of token rejection alerts.
- Selective log collection to exclude unnecessary debug messages and token rejection events.
- Automatic discovery of daily AMP log files.
- MITRE ATT&CK T1110 (Brute Force) mapping.
- Passive detection without automatic blocking or remediation.

## Tested Environment

| Component | Version |
|---|---|
| CubeCoders AMP | 2.8.0.12 |
| Wazuh | 4.14.11 |
| Operating System | Ubuntu 24.04 LTS |

The integration was tested on two geographically separated Linux servers using a Docker-based Wazuh manager and a remote Linux agent.

Other versions and operating systems have not been validated.

## Installation

### 1. Enable Debug Logging In AMP

In the AMP management panel, navigate to the `Configuration` tab on the left>> `System Settings` tab on the left >> `Monitoring and Metrics` tab on the top.

Set **Logging Level** to `000 - Debug`.

Full Process Metrics is not required.

Debug logging is necessary for the authentication events used by this integration.

### 2. Install the Decoder

1. Download [amp_decoder.xml](amp_decoder.xml).
2. Open the Wazuh dashboard.
3. Navigate to the `Server management` tab >> `Decoders`.
4. Select `Add new decoders file`.
5. Name the file `amp_decoder.xml`.
6. Paste the contents of the downloaded file and save.

### 3. Install the Rules

1. Download [amp_rules.xml](amp_rules.xml).
2. Navigate to the `Server management` tab >> `Rules`.
3. Select `Add new rules file`.
4. Name the file `amp_rules.xml`.
5. Paste the contents of the downloaded file and save.

Ensure custom rule IDs 100100–100103 are not already in use. If they are, assign unused IDs and update the corresponding rule references.

Validate the rules using the Wazuh ruleset testing tool before restarting the Wazuh manager to apply the changes.

### 4. Configure Log Collection

Download [amp_logcollector.xml](amp_logcollector.xml).

On the Linux server hosting AMP, back up the existing Wazuh agent configuration:

```bash
sudo cp -a /var/ossec/etc/ossec.conf /var/ossec/etc/ossec.conf.pre-amp
```

Edit the configuration:

```bash
sudo nano /var/ossec/etc/ossec.conf
```

Add the contents of `amp_logcollector.xml` inside an existing `ossec_config` section. Do NOT replace the entire configuration file.

The default AMP log path used by this integration is:

```
/home/amp/.ampdata/instances/ADS01/AMP_Logs/AMPLOG_*.log
```

Adjust the path if your AMP installation uses a different datastore or management instance.

Validate the configuration:

```bash
sudo /var/ossec/bin/wazuh-logcollector -t
```

If validation succeeds, restart the agent:

```bash
sudo systemctl restart wazuh-agent
```

The supplied configuration collects new authentication failures while excluding routine debug activity, two-factor challenges, and token rejection messages.

### Optional: Docker-Based Manager Collection

If AMP and the Docker-based Wazuh manager are hosted on the same server, the AMP log directory can instead be mounted directly into the manager container.

Add the following read-only volume under the Wazuh manager service:

```yaml
- /home/amp/.ampdata/instances/ADS01/AMP_Logs:/amp-logs:ro
```

Add the supplied log collection configuration to the manager's configuration and change its location to:

```xml
<location>/amp-logs/AMPLOG_*.log</location>
```

Validate the configuration and recreate the manager container to apply the mount and configuration changes.

## Detection Rules

| Rule ID | Level | Description |
|---|---:|---|
| 100100 | 5 | AMP authentication failure |
| 100101 | 10 | Potential AMP brute-force activity |
| 100102 | 0 | Two-factor authentication challenge |
| 100103 | 0 | Authentication token rejection |

Rule 100101 correlates five authentication failures from the same reported source IP within 60 seconds.

Level 0 rules suppress alert generation.

This integration does not configure active response or automatic IP blocking.

## Testing

Use the Wazuh ruleset testing tool or `wazuh-logtest` to validate the installation.

### Authentication Failure

```
[00:27:35] [System Debug/10] : Login failed for test via 192.0.2.10 - Failure : -
```

Expected: Rule 100100, level 5.

### Two-Factor Authentication

```
[00:28:08] [System Debug/23] : Login failed for test via 192.0.2.10 - TwoFactorChallenge : -
```

Expected: Rule 100102, level 0.

### Token Rejection

```
[00:27:28] [System Debug/10] : Login failed for test via 192.0.2.10 - TokenRejected : No such token EXAMPLE exists. -
```

Expected: Rule 100103, level 0.

The supplied log collection filter excludes two-factor challenges and token rejection messages before they reach the manager. These examples test the decoder and rules independently.

### Brute-Force Detection

In a fresh ruleset testing session, submit the following five events within 60 seconds:

```
[00:35:01] [System Debug/10] : Login failed for test via 192.0.2.10 - Failure : -
[00:35:02] [System Debug/10] : Login failed for test via 192.0.2.10 - Failure : -
[00:35:03] [System Debug/10] : Login failed for test via 192.0.2.10 - Failure : -
[00:35:04] [System Debug/10] : Login failed for test via 192.0.2.10 - Failure : -
[00:35:05] [System Debug/10] : Login failed for test via 192.0.2.10 - Failure : -
```

Expected: Rule 100101, level 10, on the fifth event.

### Validation Results

| Test | Result |
|---|---|
| Authentication failure detection | Passed |
| Username and source IP extraction | Passed |
| Two-factor challenge suppression | Passed |
| Token rejection suppression | Passed |
| Unrelated AMP activity exclusion | Passed |
| Brute-force correlation | Passed |
| Different source IP isolation | Passed |
| Mixed authentication result correlation | Passed |
| 60-second correlation timeout | Passed |
| Automatic daily log discovery | Passed |
| Live detection across two Linux servers | Passed |

## Screenshots

### Authentication Failure Detection

![AMP authentication failure](screenshots/A1.png)
![AMP authentication failure](screenshots/A2.png)

### Brute-Force Detection

![AMP brute-force detection](screenshots/BF1.png)
![AMP brute-force detection](screenshots/BF2.png)

## Troubleshooting

If AMP alerts do not appear:

- Verify that ADS01 (May be different for you) debug logging is enabled.
- Confirm that the configured AMP log path is correct.
- Verify that the Wazuh log collector can read the files.
- Confirm that the Wazuh agent is active and connected.
- Verify that the custom decoder and rules are loaded.
- Search for `rule.groups: "amp"` in Wazuh Threat Hunting.

Only test authentication attempts against systems you own or are authorized to administer.

## Limitations

- This integration monitors authentication failures matching the tested AMP log format.
- Successful logins and other administrative activity are not currently monitored.
- Distributed brute-force attacks involving multiple source IPs may not trigger the correlation rule.
- Reverse proxies, VPNs, and shared IP addresses may affect source IP accuracy.
- Debug logging increases local log volume and may contain sensitive information. Protect AMP logs and review disk usage.
- The supplied filter intentionally excludes token rejection events. Other collection configurations may expose sensitive log content.
- Future AMP or Wazuh updates may require changes to the decoder or rules.

## References

- [Wazuh Custom Decoders](https://documentation.wazuh.com/4.14/user-manual/ruleset/decoders/custom.html)
- [Wazuh Custom Rules](https://documentation.wazuh.com/4.14/user-manual/ruleset/rules/custom.html)
- [CubeCoders AMP](https://cubecoders.com/AMP)
- [MITRE ATT&CK T1110 - Brute Force](https://attack.mitre.org/techniques/T1110/)

## License

This project is released under the MIT License.

This is an independent community integration and is not affiliated with or endorsed by Wazuh or CubeCoders.
