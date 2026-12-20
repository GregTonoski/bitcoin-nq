Bitcoin Not Qrypto version 29.5.3.bnq20261220 is now available from:

  <https://github.com/GregTonoski/bitcoin-nq/releases>

Bitcoin Not Qrypto node software began as a bug-fix release
of Bitcoin Knots v29.5.1. It includes the fix for the bug that was commit
initially to version v29.3.1 of Knots (Knots PR#468). The fix restores correct
validation of Bitcoin transactions which involve coins that had been minted in
the preceding 25820 blocks (estimated 180 days). Also, it includes a fix for
the similar bug that was commit to version v29.2.1 of Knots (Knots PR#419).

How to Upgrade
==============

If you are running an older version, shut it down. Wait until it has completely
shut down (which might take a few minutes in some cases), then run the
installer (on Windows) or just copy over `/Applications/Bitcoin-Qt` (on macOS)
or `bitcoind`/`bitcoin-qt` (on Linux).

Upgrading directly from very old versions of Bitcoin Core or Knots is possible,
but it might take some time if the data directory needs to be migrated. Old
wallet versions of Bitcoin Knots are generally supported.

Compatibility
==============

Bitcoin Knots is supported on operating systems using the Linux kernel, macOS
13+, and Windows 10+. It is not recommended to use Bitcoin Knots on
unsupported systems.

Known Bugs
==========

In various locations, including the GUI's transaction details dialog and the
`"vsize"` result in many RPC results, transaction virtual sizes may not account
for an unusually high number of sigops (ie, as determined by the
`-bytespersigop` policy) or datacarrier penalties (ie, `-datacarriercost`).
This could result in reporting a lower virtual size than is actually used for
mempool or mining purposes.

Due to disruption of the shared Bitcoin Transifex repository, this release
still does not include updated translations, and Bitcoin Knots may be unable
to do so until/unless that is resolved.

Other changes
===============

Policy
------

- datacarrier=0 by default.


### Misc

- Software expiry warning removal.

Credits
=======

Thanks to everyone who directly contributed to this release:

- Greg Tonoski
- Lionel Wardhaugh
