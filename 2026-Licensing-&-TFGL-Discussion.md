TotalFreedomMod is licensed under the custom [TotalFreedom General License 2.0](https://github.com/TotalFreedom/TotalFreedomMod/blob/devel/LICENSE.md), or TFGL. The license is unusual, particularly because its original terms prohibited distributing compiled binaries without permission.

That restriction was not intended to prevent forks, discourage independent development, or keep people from running their own TotalFreedom servers. The project was open sourced specifically so that people could inspect it, modify it, learn from it, and build their own communities around it.

The restriction addressed a practical problem that existed at the time.

When TotalFreedomMod was originally developed, the TotalFreedom server had many players and several independent spin-off servers were beginning to appear. Some people distributed modified JAR files to those server owners while presenting them as legitimate or trusted TotalFreedomMod builds. In some cases, those binaries contained malicious code or backdoors.

Because most server owners downloaded and ran compiled JAR files rather than reviewing and compiling the source themselves, simply making the source available did not solve the problem. The binary-distribution restriction gave the project a practical way to ask hosting providers and file-distribution services to remove unauthorized or malicious builds without requiring those providers to independently reverse-engineer the files and determine whether they contained a backdoor.

In other words, the restriction was intended as a crude software supply-chain protection. It was not an attempt to prevent forks.

The circumstances surrounding the project have since changed. The original server and development team are no longer acting as the project's central trusted distribution channel, and the restriction began to create more difficulty for legitimate maintainers than protection against malicious builds.

For that reason, Steven Lawson has granted [permanent permission to distribute TotalFreedomMod in compiled form](https://github.com/TotalFreedom/TotalFreedomMod/blob/devel/BINARY-DISTRIBUTION-PERMISSION.md), including as JAR files. Anyone maintaining or distributing the project should retain the following documents and the project's existing attribution notices:

- [`LICENSE.md`](https://github.com/TotalFreedom/TotalFreedomMod/blob/devel/LICENSE.md)
- [`BINARY-DISTRIBUTION-PERMISSION.md`](https://github.com/TotalFreedom/TotalFreedomMod/blob/devel/BINARY-DISTRIBUTION-PERMISSION.md)

Forks, modifications, source distributions, and compiled releases are welcome. The project's name and the names of its original authors and contributors should not be used to imply endorsement of an unofficial build or fork.

This permission does not indicate that binaries from this unmaintained repository are secure or recommended. See the [security notice](https://github.com/TotalFreedom/TotalFreedomMod/blob/devel/SECURITY.md) before using or redistributing this software.