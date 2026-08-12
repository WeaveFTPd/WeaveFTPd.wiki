# Master-Slave Authentication

WeaveFTPd 1.3.0 authenticates every slave control connection. Configure one
of these methods before starting or upgrading a master/slave deployment:

1. **mTLS (recommended):** the master verifies a CA-signed slave certificate
   whose Common Name exactly matches `slave.name`.
2. **Per-slave source masks:** when mTLS is disabled, the connecting IP must
   match a mask registered for the claimed slave name.

A slave with neither a valid certificate nor a matching mask is refused. The
global slave allowlist and denylist are additional filters; they do not replace
per-slave authentication.

## mTLS

Generate the master CA/server certificate and one identity per slave:

```bash
./setup.sh certs "My Site"
./setup.sh slavecert SLAVE1
./setup.sh slavecert SLAVE2
```

Configure the master:

```yml
master:
  slave_ca_cert: "./etc/certs/ca.crt"
```

Securely copy `ca.crt` to each slave as `master-ca.crt`, plus only that
slave's certificate and private key. Configure the slave:

```yml
slave:
  name: "SLAVE1"
  master_host: "master.example.net"
  master_ca_cert: "./etc/certs/master-ca.crt"
  client_cert: "./etc/certs/slave-SLAVE1.crt"
  client_key: "./etc/certs/slave-SLAVE1.key"
```

The master server certificate must contain the hostname or IP used by
`slave.master_host` in its Subject Alternative Names. The client certificate
Common Name must equal `slave.name`. Do not share one client certificate
between slaves.

Changing `master.slave_ca_cert` or replacing its CA requires a master restart.

## IP Masks

When mTLS cannot be used, leave the four mTLS settings empty and register each
slave's source address on the master:

```ftp
SITE SLAVE SLAVE1 ADDMASK 203.0.113.10/32
SITE SLAVE SLAVE2 ADDMASK 2001:db8:10::/64
SITE SLAVE SLAVE1 MASKS
SITE SLAVE MASKS
```

Bare IPv4/IPv6 addresses, CIDR blocks, and IPv4 wildcards such as
`203.0.113.*` are accepted. Masks are stored in the file configured by
`master.slave_masks_file`, normally `etc/slave_masks.txt`.

Masks may also be seeded once through the master config:

```yml
slaves:
  - name: "SLAVE1"
    masks: ["203.0.113.10/32"]
```

After a slave name has persisted masks, `SITE SLAVE ADDMASK/DELMASK` is
authoritative and later config changes do not overwrite them.

## TLS Verification Boundaries

TLS encryption and certificate verification are separate protections. An
`insecure` setting still encrypts traffic, but accepts any certificate and
therefore does not authenticate the remote peer.

- With `slave.master_ca_cert` configured, a slave verifies the master
  certificate. With only IP masks, the control connection remains encrypted
  but does not authenticate the master. A mask authenticates the slave to the
  master, not the reverse.
- Active/SSCN `PROT P` FXP and slave-to-slave outbound data connections use a
  compatibility TLS client that does not verify the peer certificate. The data
  stays encrypted, but the data peer is not certificate-authenticated. Keep
  FXP peers trusted.
- Master/slave control-channel mTLS is independent of the FXP data path and
  remains the recommended production setup.

WeaveFTPd keeps these legacy compatibility modes for existing sites. New
deployments should use mTLS for every master/slave control connection.

## Upgrade Checklist

Before restarting an existing deployment on 1.3.0:

- configure mTLS on the master and every slave, or register a mask for every
  slave name;
- add `SLAVE` to the siteop `sitecmd` allow rule if you maintain a custom
  `etc/permissions.yml`;
- ensure the master certificate SAN matches every `slave.master_host` value;
- deploy and restart the master and all slaves together;
- configure Sitebot's `irc.tls_verify` before restarting Sitebot.

To seed masks before running the new daemon, create `etc/slave_masks.txt`:

```text
SLAVE1 203.0.113.10/32
SLAVE2 2001:db8:10::/64
```
