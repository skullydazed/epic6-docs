# revdcc script

## Status in EPIC6

The `revdcc` script formerly allowed a sender behind a firewall to send a file to a recipient who could accept an incoming connection. It reversed the usual DCC connection direction: the recipient listened and the sender connected. Both ends needed the script, and it did not solve the case where neither end could accept incoming connections.

That file-transfer functionality is unavailable in EPIC6. Its source was removed in revision 3122. The former script depended on the removed `dcc raw` and `dcc close` commands and the retired `dcc_raw` and `dcc_lost` events. Its `$connect()` and `$listen()` calls returned empty strings without opening sockets.

## Former interface

```text
/load revdcc
/revsend <nickname> <filename>
/revget <nickname> <filename>
/revclose <nickname> <filename>
/revhelp
```

These aliases no longer exist in a current installation. `revsend` attempted a userhost lookup, checked local file accessibility, queued the filename, and sent a CTCP `REVDCC SEND` offer. `revget` attempted the inert listener call and sent a CTCP `REVDCC GET` reply containing a chosen port. `revclose` sent a CTCP `REVDCC REJECT` reply. `revhelp` printed the historical command help. Those messages or local announcements were not evidence that a transfer could run.

The historical data path used external `uuencode` on the sender, sent encoded lines over a raw DCC socket, and wrote an intermediate `.uu` file on the receiver before invoking `uudecode`. Installing those programs cannot repair the missing client socket transport. There is no current successful transfer example or replacement setting in this script.

## Retained behavior and limitations

Loading the former script defined global aliases and CTCP hooks and printed a version/help banner. It did not automatically transfer a file. The helper `ento` also expected `encode` from [builtins](../scripts/builtins.md), which the script did not load itself.

The reply hooks have an additional compatibility problem: they match an old layout such as `nickname REVDCC GET ...`, while current [ctcp_reply](../on/ctcp_reply.md) supplies nickname, destination, command, and arguments. Their positional assumptions do not match ordinary current replies.

The script's shared variables, pending queues, random port selection, and shell-command construction did not provide modern transfer validation or isolation. It had no transfer timeout or robust filename handling, and its own source noted missing flood protection and receiver-side existence checks.

## History

This script was written by archon and first appeared in EPIC3.001. Its source was dated September 1, 1996 and identified the last version as `1.0d.epic`, crediting hop's assistance. EPIC6 removed it in revision 3122.

## Source references

- Historical `script/revdcc` before revision 3122: former aliases, CTCP exchange, raw DCC operations, and uuencoding/decoding commands.
- `source/functions.c`: `function_connect` and `function_listen` return empty; the former DCC socket code is disabled.
- `source/commands.c`: no built-in `dcc` command is registered.
- `source/hook.c`: current event table omits `dcc_raw` and `dcc_lost`.
- `source/ctcp.c`: current generic CTCP reply argument layout.
- [KNOWNBUGS](../KNOWNBUGS.md): DCC retirement and removal work.
