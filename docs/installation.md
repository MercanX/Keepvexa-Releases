# Download and installation

[Product overview](../README.md)

No installer has been released yet. The minimum Windows version and system requirements will be announced with the first application release.

## When releases become available

1. Select a release and Windows package from the [official Releases page](https://github.com/MercanX/Keepvexa-Releases/releases).
2. Read the system requirements and upgrade notes for that release.
3. Compare the downloaded file's SHA-256 hash with `SHA256SUMS.txt` from the same release. PowerShell example: `Get-FileHash -Algorithm SHA256 -LiteralPath .\Keepvexa-Setup-x64.exe`.
4. Check the digital signature in Windows file properties and the publisher listed in the release notes. A matching hash alone does not verify the publisher's identity.
5. Follow the installation or upgrade instructions provided with the release.

The filename above is an example; the actual package name will be listed in the release. Installers will be distributed as release assets rather than committed to this Git repository.
