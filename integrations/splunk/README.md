# Splunk SOAR Integration with Som

* [Splunk SOAR Integration with Som](#splunk-soar-integration-with-som)
* [Prerequisites](#prerequisites)
  * [Installing Som](#installing-som)
    * [Testing connection from Som to Splunk SOAR](#testing-connection-from-som-to-splunk-soar)
* [Splunk‑Som Integration](#splunk‑som-integration)
  * [Integration Steps](#integration-steps)
    * [Step 1: Add the Python script](#step-1-add-the-python-script)
    * [Step 2: Configure the integration in Som](#step-2-configure-the-integration-in-som)
* [Integration Testing](#integration-testing)
  * [Check receiving events](#check-receiving-events)
* [Workflow](#workflow)
* [Queue & Retry Logic](#queue--retry-logic)
* [Logging](#logging)
* [Sources](#sources)



This integration forwards Som alerts into Splunk SOAR via a Python script with built‑in queueing for reliable delivery.

> **Note:** Depending on your event volume, you may experience delays as events are queued and retried on failure.

<p align="center">
  <img src="images/splunk_workflow.svg" alt="workflow" align="center">
</p>


## Prerequisites

* Som Manager
* Python 3.8+ on Som Manager
* `urllib3` Python library installed
* Network connectivity from Som Manager to Splunk SOAR (HTTPS)
* Splunk SOAR user with API access and token

### Installing Som

- Som offers an installation method called [Quickstart](https://documentation.som.com/current/quickstart.html)
- Download and run the [Som installation assistant](https://documentation.som.com/current/installation-guide/som-indexer/installation-assistant.html)
- Once the installation is complete, the assistant will give us a username and password to connect to the indexer

#### Testing connection from Som to Splunk SOAR
To do this you can use the following command from a linux server, and you must replace the ip, and the authorization with the value of the key that you generated:
```bash
curl -k -X GET https://<IPFromSplunkServer>/services/search/jobs/export -H 'Content-Type: application/json' -H 'Authorization: Bearer <YOUR_SPLUNK_SOAR_TOKEN>' -H 'Accept: application/json'
```

## Splunk-Som Integration

### Integration Steps

#### Step 1: Add the Python script

<details>
<summary>Click to expand integration script configuration steps</summary>

- Place [this Python script](custom-splunk.py) at `/var/ossec/integrations/custom-splunk.py`
- Place [this bash script](custom-splunk) at `/var/ossec/integrations/custom-splunk`

- Make sure to set the permissions:
```bash
mkdir -p /var/log/custom_splunk
chown som:som /var/log/custom_splunk
chmod 750 /var/log/custom_splunk
cd /var/ossec/integrations/
sudo chown root:som custom-splunk* && sudo chmod 750 custom-splunk*
```

</details>

#### Step 2: Configure the integration in Som

<details>
<summary>Click to expand Som integration configuration steps</summary>

- Edit the Som manager's `/var/ossec/etc/ossec.conf` file to add the integration block:

```xml
<integration>
  <name>custom-splunk</name>
  <hook_url>https://<SOAR-HOST>:<PORT>/rest/container</hook_url>
  <api_key>Splunk:YOUR_PH_AUTH_TOKEN</api_key>
  <alert_format>json</alert_format>
</integration>
```

* **`hook_url`**: Splunk SOAR REST API endpoint (`/rest/container`), without trailing slash.
* **`api_key`**: Your SOAR Automation user token, prefixed with `Splunk:`.

- Restart the Som manager.
```bash
systemctl restart som-manager
```
</details>

## Integration Testing

In the integration test, you can use any attribute from the feeds. However, we'll create our own event and add a domain attribute to it, allowing us to test with that domain later.

### Check receiving events

<details>
<summary>Click to expand event checking steps</summary>

- Access the SPLUNK SOAR interface via its URL (e.g.: https://<SPLUNK_SOAR_IP_address>).
- Navigate to `Sources` > `Events`

![Login](images/splunk_login.png)

![Event List](images/splunk_events.png)
</details>

<div align="center">

## Workflow

```mermaid
graph TD
    A[Som Manager] --> B[Invoke custom-splunk.py]
    B --> C[process_queue]
    C -->|Queued events| G[POST to SOAR]
    B --> F[build_container_payload]
    F --> G[POST to SOAR]
    G -->|Success| H[Log Success]
    G -->|Failure| E[queue_event]
    E --> I[splunk_queue.json]
    H --> J[End]
    I --> J[End]
```

</div>

## Queue & Retry Logic

* **`splunk_queue.json`** stores failed containers (one JSON per line).
* On each run, the script calls `process_queue()` to retry deliveries.
* On success, queued entries are removed; failures are re‑queued.

## Logging

* Logs written to `/var/log/custom_splunk/custom_splunk.log`.
* INFO level by default; use `--debug` flag or set `DEBUG=True` in script for DEBUG logs.

## Sources

<details>
<summary>Click to expand source references</summary>

* Official Splunk SOAR install docs (RHEL 8 upgrade requirement) ([Get Splunk SOAR (On-premises)][1])
* Installer steps: `soar-prepare-system`, unprivileged install mode ([Install Splunk SOAR (On-premises)][2])

[1]: https://docs.splunk.com/Documentation/SOARonprem/latest/Install/GetSplunkPhantom "Get Splunk SOAR (On-premises)"
[2]: https://docs.splunk.com/Documentation/SOARonprem/6.4.1/Install/InstallUnprivileged "Install Splunk SOAR (On-premises) as an unprivileged user"

</details>
