# Quickstart
Kibana is a web interface that lets you search through logs. It runs on lwacalim10:5601. Logs are kept for 14 days.

When you get to the kibana, click on the menu icon in the upper left corner. In "recently viewed" there are a few saved searches for subsystems. Or click on "Discover" to look at all the log entries.

The search bar on top lets you search. To the right of it is the time range of records to view (watch out for timezone). A plain string search has a 80-20 chance of working. It's also quite fast, so don't worry about searching through 1 day worth of logs.
To view a full log entry, click on the enlarge icon at the very left of the entry. Note that for some logs (notably coming off calim10), multi-line logs are parsed as single lines, so you might have to click on "surrounding documents" to find the context.

There are lots of fields, but the most important field is probably `@log_name`, which tells you where the log comes from.
The following are some potentially useful queries

- dr beamformer logs: `@log_name : *beam`
- Various things that run on calim10 (scheduler, dashboard etc...): `(@log_name : lwacalim10) AND (cmd: python)`. Can this be better? Yes...`
- Errors: `(NOT @log_name : dr*) AND ((*error) OR (*exception))`

I'll work on getting logs to have a more uniform field structure...

# Intro
This is done with elasticsearch (the search & storage backend) + fluentd (the log collector/forwarder) + kibana (the query interface). https://github.com/ovro-lwa/efk. This runs three containers under rootful podman/docker on lwacalim10.

A calyptia-fluentd service (which is just an easier distribution of fluentd) runs on each node and is configured to collect logs from systemd and various log files, format them, and forward them to the fluentd instance running in one of the containers, which turns them into logstash format (which elasticsearch recognizes) and forwards them to elasticsearch. Elasticsearch makes them searchable, fast.

# Ingestion status

Summary:
- all systemd logs on calim09 and calim10 and lwastor00 (including data recorders, grafana, influx, etcd, scheduler)
- snap2-etcd log files are tailed and under logname snap- (e.g. snap.home.pipeline.logs.lwa-feng-etcdsnap07.out).
- storage oss nodes kernel logs are under their host names lwastor01 etc (with a lot of filtering and we should only see lustre and kernel related things) .
- no GPU nodes yet

### systemd/syslog
all systemd logs on calim09 and calim10 and lwastor00 (the lustre mds): via log_name lwacalim10 and lwacalim09 and lwastormds. Filter by `cmd` for calim09, calim10, and filter by `ident` on lwastor00 are useful.

storage oss nodes kernel logs are under their host names lwastor01 etc (with a lot of filtering and we should only see lustre and kernel related things). Filter by `ident` is useful.

### files
dr logs are tailed and under log_name dr-* (for example `dr-data03.pipeline.log.dr-vfast-6.lwacalim03.log`) I haven't figured out a way to shorten that. But the logname is is `dr-` followed by the path to the log file with slashes turned into dashes. Quotes are needed when including them in kibana search bar.

snap2-etcd log files are tailed and under logn_ame `snap-*` (e.g. `snap.home.pipeline.logs.lwa-feng-etcdsnap07.out`). It has a `loglevel` field which is nice.