## "Device identity could not be verified"

Z Toolkit checks a device's SSH server public key before authenticating or sending
commands. If that key is unknown, changed, revoked, or cannot be checked, the
connection stops. During a host-key failure in password validation, **no password
is sent to the device**. The password controls remain disabled; entering a
different password will not fix the problem.

The error details identify the host or host-key alias, may include the presented
`SHA256:` fingerprint, and explain why verification failed. The fingerprint in an
error is not proof of identity: it could belong to an impersonating server.

Common legitimate causes include a first connection, a device reinstall, a
different DHCP address, a different hostname or port, or a missing known-hosts
entry. A changed key can also indicate that the address now belongs to another
device or that someone is impersonating your device.

**Do not disable host-key verification, delete the whole known-hosts file, remove
a revocation, or accept a key just to clear the error.**

## Command Placeholders

`username` and `device-host` in the commands below are variables represented as
documentation placeholders, not literal values or predefined shell variables.
Replace them before running a command:

- `username`: your SSH login account on the device, for example `zgx`.
- `device-host`: the device's actual hostname, IP address, or SSH config alias used
    by the toolkit. For known-hosts inspection and removal, use the lookup name
    described in step 4 instead if your alias resolves to a different `HostName` or
    uses `HostKeyAlias`.
- `22` and `2222`: example SSH ports; use the port configured for your device.

For example, if your device's username is `zgx`, its IP address is `192.168.1.100`,
and its SSH port is `22`, the enrollment command becomes:

```sh
ssh -o StrictHostKeyChecking=ask -p 22 zgx@192.168.1.100
```

## 1. Confirm Which Device You Are Connecting To

Check the hostname or IP address, SSH port, and username in Device Manager.
Confirm the address on the device's local console or with its administrator.
Discovery names alone do not authenticate a device.

If the toolkit uses an SSH config alias, inspect its `HostName`, `Port`, and
`HostKeyAlias` in your user SSH config. The user config is normally
`~/.ssh/config` on Linux/macOS and `$HOME\.ssh\config` in Windows PowerShell.
`HostName` determines the actual destination; `HostKeyAlias`, if set, determines
the known-hosts lookup name.

Do not continue if the destination is unexpected or you cannot explain a changed
key. Contact your device or network administrator instead.

## 2. Verify The Fingerprint Independently

At the device's **local console**, or using another already trusted administrative
channel, display its SSH server public-key fingerprints:

```sh
for publicKey in /etc/ssh/ssh_host_*_key.pub; do
    ssh-keygen -lf "$publicKey"
done
```

For an ED25519 host key, the individual command is:

```sh
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Compare the complete `SHA256:` fingerprint and key type with the key presented by
the client. This is the **server host key**, not your user's `id_ed25519.pub` or an
entry in `authorized_keys`.

Do not obtain the reference fingerprint over the connection that is failing
verification. An unverified `ssh-keyscan` result is not a trusted reference either.
If the fingerprints do not match, stop and contact your administrator.

## 3. Enroll An Unknown Key Using OpenSSH

After verifying the expected device independently, connect from the client using
the same destination or SSH config alias and port as the toolkit. Replace the
example values below:

```sh
ssh -o StrictHostKeyChecking=ask -p 22 username@device-host
```

This command also works in Windows PowerShell when the OpenSSH client is installed.
At the host-key confirmation, compare the fingerprint and key type with the
independently verified reference **before** answering `yes` or entering a password.
OpenSSH records the accepted key in the applicable known-hosts file.

If no confirmation appears, the key may already be known. Check the corresponding
entry and trust-file configuration as described below. If OpenSSH selects a
different key type than the toolkit, independently verify the toolkit's key too;
do not assume one matching key enrolls every key the server advertises.

For an independently verified ED25519 key, you can explicitly select it:

```sh
ssh -o StrictHostKeyChecking=ask -o HostKeyAlgorithms=ssh-ed25519 -p 22 username@device-host
```

## 4. Replace A Stale Entry Only After A Verified Key Change

Only take this step after independently confirming that the intended device was
reinstalled or its host key was legitimately rotated. If it was not, stop and
contact your administrator.

Find the applicable entry. For the default port 22, on Linux/macOS:

```sh
ssh-keygen -F "device-host" -f "$HOME/.ssh/known_hosts"
```

In Windows PowerShell, use:

```powershell
ssh-keygen -F "device-host" -f "$HOME\.ssh\known_hosts"
```

For a non-default port, the lookup name is `[device-host]:2222`. For a configured
`HostKeyAlias`, use the alias exactly as configured instead. Hashed entries are
supported by `ssh-keygen -F`; do not rely on text searching to find them.

Back up the applicable file before removing an entry:

```sh
cp "$HOME/.ssh/known_hosts" "$HOME/.ssh/known_hosts.backup"
ssh-keygen -R "device-host" -f "$HOME/.ssh/known_hosts"
```

Windows PowerShell:

```powershell
Copy-Item "$HOME\.ssh\known_hosts" "$HOME\.ssh\known_hosts.backup"
ssh-keygen -R "device-host" -f "$HOME\.ssh\known_hosts"
```

Substitute `[device-host]:2222` or the configured `HostKeyAlias` where appropriate.
Use a unique backup name if that backup already exists. `ssh-keygen -R` removes
all entries for that lookup name in the selected file, which may include shared
hostname entries; inspect its output and consult an administrator for shared
trust files. **Do not use it to remove `@revoked` entries.**

Then repeat verified enrollment from step 3. Never remove an entry simply because
the error displays a different fingerprint.

## 5. Check Trust Files And Configuration

The toolkit reads the user SSH config, followed by the system client config, and honors `UserKnownHostsFile`,
`GlobalKnownHostsFile`, and `HostKeyAlias`. Ensure that the trusted key is in a file
the toolkit actually consults, not only a different file used by another client.
OpenSSH's `ssh -G -p 22 username@device-host` displays its effective configuration
for comparison; the toolkit does not implement every OpenSSH configuration option.

Default user files are `~/.ssh/known_hosts` and `~/.ssh/known_hosts2`. Default global
files are `/etc/ssh/ssh_known_hosts` and `/etc/ssh/ssh_known_hosts2` on Linux/macOS,
or the corresponding files under `%ProgramData%\ssh` on Windows. The system client
config is `/etc/ssh/ssh_config` on Linux/macOS or `%ProgramData%\ssh\ssh_config` on
Windows. User settings take precedence over system defaults: the first applicable
value wins, as in OpenSSH. System policies are evaluated even if no user config
exists. Unreadable or malformed configuration blocks the connection. Global trust
files and system configuration should be managed by an administrator, not modified
to bypass an error.

Configuration discovery skips only confirmed missing files (`ENOENT`). Permission,
I/O, and other filesystem errors stop the connection even when an existence check
would report false. Known-hosts paths are expanded and existing sources are checked
for regular-file status and read access before connecting. These access checks are
repeated during host-key verification; exact key matching and revocation still
occur before authentication. Missing known-hosts files do not enroll a key.

Trust preflight and host verification use asynchronous file and process operations,
so waiting for OpenSSH or filesystem I/O does not block the extension host. One
five-second aggregate deadline begins at trust preflight and is shared with the
subsequent handshake verification; it is not reset for each file or process.
The combined known-hosts and revocation configuration is limited to 32 sources.
OpenSSH output is bounded to 1 MiB per output stream. Deadline or resource-limit
failures deny the handshake before authentication and stop further verification
work. Active OpenSSH processes are terminated on timeout; pending filesystem
operations close their handles and remove temporary files when they complete.

If the error names an unreadable or malformed file, have its owner or administrator
repair its contents and access permissions. Do not make private SSH keys or trust
files broadly writable. Setting all known-hosts sources to `none` leaves nothing
trusted and will not enable a toolkit connection.

If the key is marked `@revoked`, contact your administrator for replacement and
enrollment instructions. Certificate-authority entries alone do not enroll a
direct server key for toolkit connections.

The toolkit requires a system OpenSSH `ssh-keygen` executable. On Windows, it
checks the Windows OpenSSH installation under `%WINDIR%\System32\OpenSSH`; on
Linux/macOS it checks `/usr/bin/ssh-keygen` and `/bin/ssh-keygen`. A binary available
only through another tool's PATH may not be used. Install or repair the system
OpenSSH client through your normal OS or IT process if the error says it is missing.

The adapter supports `Include` in user and system SSH configuration, including nested
includes and conditional includes inside matching `Host` or supported `Match` blocks. Multiple paths
are processed in argument order, wildcard matches in lexical order, and earlier
settings retain precedence. Included host blocks do not change the containing
file's host scope. Relative paths in user configuration, including nested files,
are based at `~/.ssh`; relative paths in system configuration are based at the
system SSH directory. They are not based at each included file's directory. Absolute paths, `~/`, `%d`, `%%`,
quoted paths, and `${ENVIRONMENT_VARIABLE}` expansion are supported. Missing files
and unmatched patterns are ignored, as in OpenSSH. Unreadable files, directories,
include cycles, and unset environment variables stop the connection. Resolution
is limited to 16 levels, 256 included files, and 4 MiB of included configuration.

The adapter supports single-pass `Match all`, `host`, `originalhost`, `user`, and
`localuser` conditions. Multiple criteria must all match. Criterion negation
(for example `!user deploy`), comma-separated pattern lists, negated patterns,
`*`, and `?` are supported. Hostnames are matched case-insensitively; usernames
are case-sensitive. `host` uses an earlier applicable `HostName` (including `%h`
expansion), while `originalhost` uses the device's original host or alias.
`user` uses the first applicable SSH `User` setting, otherwise the device username,
otherwise the local username. Later sections do not override earlier values.
An included file's conditions do not replace its containing file's conditions,
but settings applied by that file remain available to later conditions.

On Windows, `localuser` uses the lowercase OpenSSH account form: `domain\user`
for domain accounts and the unqualified username for ordinary local accounts.
The toolkit obtains this identity from the system `whoami.exe` without a shell;
failure to determine it stops configuration resolution. On Linux/macOS, it uses
the current OS username. No commands supplied by the SSH configuration are run.

### Host-Key Policy Compatibility

Any applicable `RefuseConnection` directive stops the connection before contacting
the device. Its argument is a refusal message, not a boolean: even `no` refuses.
`ProxyCommand`, `ProxyJump`, and `KnownHostsCommand` are accepted only as `none`.
Other values stop the connection before contacting the device; the toolkit neither
executes configuration-supplied commands nor silently substitutes a direct route.

Explicit comma-separated transport lists are also applied to SSH negotiation:

| Directive | Supported Algorithms |
| --- | --- |
| `Ciphers` | `chacha20-poly1305@openssh.com`, `aes128-gcm@openssh.com`, `aes256-gcm@openssh.com`, `aes128-ctr`, `aes192-ctr`, `aes256-ctr` |
| `KexAlgorithms` | `curve25519-sha256`, `curve25519-sha256@libssh.org`, `ecdh-sha2-nistp256`, `ecdh-sha2-nistp384`, `ecdh-sha2-nistp521`, `diffie-hellman-group-exchange-sha256`, `diffie-hellman-group14-sha256`, `diffie-hellman-group15-sha512`, `diffie-hellman-group16-sha512`, `diffie-hellman-group17-sha512`, `diffie-hellman-group18-sha512` |
| `MACs` | `hmac-sha2-256-etm@openssh.com`, `hmac-sha2-512-etm@openssh.com`, `hmac-sha1-etm@openssh.com`, `hmac-sha2-256`, `hmac-sha2-512`, `hmac-sha1` |

List order is preserved. Modifiers (`+`, `-`, `^`), patterns, empty lists, and
unsupported names fail before connecting. If no list is configured, `ssh2`
defaults remain unchanged. A valid list with no algorithm shared by the server
fails negotiation before authentication. AEAD ciphers provide integrated integrity;
`MACs` controls separate MAC negotiation for non-AEAD ciphers. Explicit `RekeyLimit`
is rejected because toolkit enforcement of data/time rekey limits is not implemented.

An explicit comma-separated `HostKeyAlgorithms` list is applied to SSH negotiation.
Supported names are `ssh-ed25519`, `ecdsa-sha2-nistp256`, `ecdsa-sha2-nistp384`,
`ecdsa-sha2-nistp521`, `rsa-sha2-512`, `rsa-sha2-256`, `ssh-rsa`, and `ssh-dss`.
An enrolled key is not sufficient if the selected algorithm policy excludes it.
List modifiers (`+`, `-`, or `^`), wildcard patterns, certificate algorithms, and
other unsupported names are rejected rather than ignored. Listing an algorithm
here is not a recommendation to enable legacy algorithms.

`CheckHostIP`, `VerifyHostKeyDNS`, and `UpdateHostKeys` are currently accepted only
when explicitly set to `no`; other configured values stop the connection because
their additional verification or update semantics are not implemented. Applicable
`RequiredRSASize` and `CASignatureAlgorithms` directives are also rejected.
These checks apply to the merged user/system settings and selected Include/Match
policies. Do not disable an administrator's policy to bypass an error. Ask for an
approved supported equivalent, or use OpenSSH/Remote-SSH as a separate workflow.
That does not make toolkit Manage Apps bypass its own verification requirements.

### Separate Revocation Files

The adapter supports `RevokedHostKeys` selected by the applicable `Host`, `Match`,
and `Include` configuration. The file may be a UTF-8 plaintext public-key list
or a binary OpenSSH Key Revocation List (KRL). A plaintext list contains one
OpenSSH public key per line (`key-type base64-key optional-comment`), without a
hostname, authorized-key options, or an `@revoked` marker. Blank lines and lines
starting with `#` are allowed; an empty list revokes no keys.

For example, an administrator-managed policy may select:

```sshconfig
Host qa-device
    RevokedHostKeys ~/.ssh/revoked_keys
```

Quoted paths with spaces, `~/`, `${ENVIRONMENT_VARIABLE}`, and the toolkit's
path tokens `%%`, `%d`, `%h`, `%n`, `%p`, `%r`, and `%k` are supported. Unsupported
tokens, named-user home paths, and unset environment variables stop verification.
Relative revocation paths are resolved against the extension process's working
directory; use an absolute or home-relative path to avoid ambiguity.

Revocation is checked before known-hosts trust: a listed key is rejected even if
already enrolled. A configured missing, unreadable, malformed, nonregular, or
oversized file also blocks the connection. Revocation reads have a shared 16 MiB
aggregate limit across all configured sources, use chunks of at most 64 KiB, and
plaintext rows are limited to 64 KiB. Plaintext parsing periodically yields to the
extension event loop and checks the shared deadline. KRLs are queried with the
trusted system `ssh-keygen -Q`, without a shell, using temporary snapshots and a
temporary public-key file. A failed, timed-out, or unexpected query result blocks
the connection; temporary files are removed before acceptance. KRL support does
not add SSH host-certificate authentication support.

`RevokedHostKeys none` disables only this separate revocation source. It does not
enroll an unknown key or bypass `@revoked` entries in known-hosts files. If an error
names a revocation file, ask its owner or administrator to repair it or replace
the revoked device key through the approved process. Do not disable the policy
merely to make a connection succeed.

Other Include tokens (such as `%h`) and named-user home paths (`~other-user/`)
are not supported. Unsupported Match criteria, including `exec`, `canonical`,
`final`, `localnetwork`, and `tagged`, are rejected even if another criterion on
the same line does not match. Tokenized `User` values cannot be evaluated for
`Match user` and are rejected in that case. The adapter also rejects hostname canonicalization,
and non-`none` `KnownHostsCommand` configurations rather than silently
omitting their security policies. Use OpenSSH/Remote-SSH for configurations requiring those features,
and contact your administrator about a supported toolkit configuration. Do not
remove security policies merely to make the error disappear.

## 6. Return To The Toolkit

Choose **Return to Application Selection** or **Return to Device Manager**. After
repairing and independently verifying trust, reopen the operation to perform a
fresh connection check. A restart of the remote VS Code Server is not a remedy
for an SSH host-key mismatch.

If the problem continues, provide your administrator or support contact with the
exact error, destination and port, key type, and fingerprint. Never include your
password, private key, or other secrets in a support request.