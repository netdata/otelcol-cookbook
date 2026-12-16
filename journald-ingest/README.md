# 🍜 Recipe: Systemd Journal Ingest

This recipe ingests log messages from the [systemd journal](https://www.freedesktop.org/software/systemd/man/latest/systemd-journal.html), the central log repository on Linux systems running systemd. The journald receiver follows the journal using the `journalctl` binary, converts well-known journal fields to [OpenTelemetry Semantic Convention](https://opentelemetry.io/docs/specs/semconv/) attributes, and sends the log records to Netdata.

The `transform` processor completes the semantic-convention picture for fields the receiver itself leaves unprefixed-but-unmapped: it derives `service.name` from the systemd unit (falling back to the program name), maps `_MACHINE_ID`, `_UID`, `_SYSTEMD_CGROUP`, `_SYSTEMD_INVOCATION_ID` and `__CURSOR` to `host.id`, `process.user.id`, `process.linux.cgroup`, `service.instance.id` and `log.record.uid`, and drops per-entry bookkeeping attributes.

> [!NOTE]
> The journald receiver is at *alpha* stability and Linux-only.
> `convert_to_semantic_conventions` requires OpenTelemetry Collector Contrib **v0.162.0 or newer**. Use **v0.166.0 or newer** if you rely on the delivery guarantees described under Serving: v0.166.0 saves the journal cursor only after each batch has been written downstream, fixing entry skips when the Collector restarts mid-retry.

## 🧄 Ingredients

- OpenTelemetry Collector Contrib, see the main [README.md](../README.md) for instructions.
- The [`otelcol.yaml`](./otelcol.yaml) file from this directory.
- A Linux system with a systemd journal, and the `journalctl` binary (the receiver shells out to `journalctl --follow`).

## 🥣 Preparation

1. Check that the user which runs the Collector can read the journal (the receiver shells out to `journalctl`). With the official `.deb`/`.rpm` package this is the dedicated `otelcol-contrib` service user:

   ```sh
   sudo su -s /bin/bash -c 'journalctl --lines 5' otelcol-contrib
   ```

   If that prints log lines, you are done — many setups grant read access already, for example to `wheel` and `adm` via ACLs that systemd's tmpfiles rules place on the journal directories (that covers your own login user, not the service user). If it complains about permissions, grant read access. Journal files are owned by `root:systemd-journal` with mode `0640`, so membership of the group your distribution uses is usually enough:

   ```sh
   sudo usermod -aG systemd-journal otelcol-contrib
   sudo systemctl restart otelcol-contrib
   ```

   (or `adm`/`wheel`, depending on the distribution and its ACL setup; substitute your own user when running the binary directly). Re-run the check after the group change.

2. Edit `otelcol.yaml` at the locations marked `TODO`:

   1. Optionally restrict the ingest to specific units with `units`, or other journal fields with `matches`. Without filters, the whole journal (at `info` priority and above) is ingested.
   2. The two `file_storage` locations: the cursor (so restarts resume where they left off) and the on-disk sending queue. The defaults under `/tmp` are fine for a try-out; pick persistent directories for production.

3. Start the Collector using the provided configuration:

   ```sh
   otelcol-contrib --config ./otelcol.yaml
   ```

   With the `.deb`/`.rpm` package, install the file as `/etc/otelcol-contrib/config.yaml` instead and restart the service:

   ```sh
   sudo cp otelcol.yaml /etc/otelcol-contrib/config.yaml
   sudo systemctl restart otelcol-contrib
   ```

4. Generate a test message (this lands in the journal as a `user`-owned entry with `SYSLOG_IDENTIFIER=otelcol-test`):

   ```sh
   logger -t otelcol-test "Test message for the journald recipe"
   ```

   Prefer `logger -p daemon.warning ...` to also see the severity mapping, and watch entries from an actual unit, such as `sudo systemctl restart sshd`, to see unit-derived attributes.

5. Look at the ingested logs in the Netdata dashboard. A log record should have:

   - The `MESSAGE` field as `log.body`, and the severity (number and syslog level name) from `PRIORITY`.
   - Resource attributes: `service.name`, `host.name`, `host.id`, `process.user.id`, `process.linux.cgroup`, `service.instance.id` (the unit's invocation ID, unique per unit start), `process.pid`, `process.executable.path`, `process.executable.name`, and `process.command_line`. Entries emitted under a systemd unit carry all of them; `/dev/log` entries lack the executable-based ones (and the unit-derived ones when the sender runs outside any unit), and kernel messages carry no process fields at all.
   - Log attributes such as `syslog.facility.code`, `syslog.identifier`, `log.record.uid` (the journal cursor, see Serving), and `code.file.path` where the sender provided them.
   - The remaining journal fields verbatim under `journald.*` attributes (the unit names are kept, so any derived attribute can be traced back).

## 🍽️ Serving

- To tell these entries apart from other OTLP sources on the node, filter on `scope.name` = `github.com/open-telemetry/opentelemetry-collector-contrib/receiver/journaldreceiver` — the instrumentation scope is stamped by the receiver that emitted the records. Every entry also keeps its raw journal fields as `journald.*` attributes.
- `service.name` is only derived from *static* unit names: template instances (`polkit-agent-helper@1234-….service`), generated scope units (`kitty-12345.scope`, `app-….scope`), and transient units created by `systemd-run` without `--unit` (`run-p5140-i9601753.service`) embed per-session identifiers — PIDs, random suffixes — and would turn every login, terminal, shell escape or crash into a new Netdata log stream. Entries from those units (and kernel messages) fall back to the program name reported in `SYSLOG_IDENTIFIER`. The `run-` guard is a heuristic: a deliberately named transient such as `systemd-run --unit=run-backup.service` also falls back rather than becoming its own stream. If you prefer unit names verbatim, drop the `IsMatch` guards and the `replace_pattern` statement in the transform.
- Delivery is at-least-once **while the Collector keeps running**, for outages of any length: the disk-backed sending queue buffers the backlog while the Netdata Agent is unreachable, `block_on_overflow: true` makes the pipeline pause (rather than drop) when that queue fills — the journal holds the data meanwhile — and the retries never give up (`max_elapsed_time: 0`). Surviving long outages is the journal's job, not the queue's: `queue_size` only sets how far ahead the exporter pulls records into its disk queue (default 1000 records).
- A **Collector crash** (SIGKILL) loses only records still in flight through the pipeline: the receiver saves the journal cursor after each batch has been written downstream, and the exporter persists each record to disk before batching it for the wire, so the queue's backlog survives the crash (measured: 200/200 after a SIGKILL right after a burst, 400/400 across a steady stream). Restarting the same configuration redelivers the persisted backlog; anything the journal cursor has not passed is re-read, which is where at-least-once duplicates come from (see `log.record.uid` below).
- Stopping or **restarting the Collector during an ongoing outage** is the known weak spot, upstream of this recipe: the queue drains into the exporter's in-memory batches, and the shutdown drain gives each one last attempt that must fail and then drops it, with the journal cursor already past. Measured on v0.166.0/v0.167.0: the internal batcher lost the entire drained backlog (up to `queue_size` records plus in flight), the `batch` processor lost at least its accumulator and hung the stop past the 90 s systemd timeout. Sending per record (drop the `sending_queue.batch` section and set `compression: none`) survives this case but caps throughput at a few hundred records per second, so the recipe ships the batched form: avoid restarting the Collector while the Netdata Agent is unreachable, and lower `queue_size` to cap what such a stop can cost. The related "restart mid-retry" case was fixed in **v0.166.0** ([open-telemetry/opentelemetry-collector-contrib#51794](https://github.com/open-telemetry/opentelemetry-collector-contrib/issues/51794)); the full-queue shutdown drop is tracked in [open-telemetry/opentelemetry-collector#16705](https://github.com/open-telemetry/opentelemetry-collector/issues/16705).
- Every record carries `log.record.uid` — the journal entry's cursor, mapped to its [semantic convention](https://opentelemetry.io/docs/specs/semconv/registry/attributes/log/#log-record-uid) counterpart. It is stable and unique per entry per machine (pair it with the resource's `host.id` for global uniqueness), so consumers that honor the semconv duplicate rule ("records sharing a uid are duplicates") can deduplicate the at-least-once delivery after crashes and restarts. Netdata stores it as a searchable attribute; it does not deduplicate on it automatically.
- The `debug` exporter ships commented out: as a systemd service, the Collector's own log lands in the journal the receiver reads back, so it would ingest its own output (journald rate limiting is the only thing keeping that loop bounded). Enable it only for interactive runs from a console — it is the quickest way to watch records during the smoke test above.
- Independently of the debug exporter, the Collector's own unit is filtered out by default (`filter/journald_own_unit`), so its ordinary journal messages — including error output during an outage — are not ingested. Remove that processor to keep them.
- For a one-time backfill, set `start_at: beginning` — note this replays the **entire retained journal**, not just the current boot, and it only takes effect while no cursor is stored: delete the cursor directory (`file_storage/journald`) to force a replay on an already-running Collector. Remove the setting afterwards.
