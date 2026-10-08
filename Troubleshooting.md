# Troubleshooting

## macOS: "Launcher can't be opened because Apple cannot check it for malicious software"

The app is not code-signed with an Apple Developer certificate. To open it:

**Option 1**: Right-click the app → Open → click Open in the dialog.

**Option 2**: Run in Terminal:
```bash
xattr -cr /Applications/Launcher.app
```

## Windows: WebView2 Runtime Required

Launcher draws its window with the **Microsoft Edge WebView2 Runtime**, a separate Microsoft component rather than part of Windows. Windows 11 includes it, and most Windows 10 machines have it by way of Microsoft Edge, but Windows Server images frequently do not.

When the runtime is missing, the installer downloads it from Microsoft. On a machine with no internet access that download fails and the install does not finish:

- The `.exe` installer reports **"Failed to install WebView2! The app can't run without it. Try restarting the installer."** Restarting does not help, because nothing on the machine can reach Microsoft.
- The `.msi` installer reports a generic Windows Installer error that does not mention WebView2 at all.

Install the runtime by hand first:

1. On a machine that does have internet access, download the **Evergreen Standalone Installer** for the target machine's architecture from https://developer.microsoft.com/microsoft-edge/webview2/
2. Copy it to the target machine and run it.
3. Run the Launcher installer again.

Take the **Standalone Installer**, not the Bootstrapper offered on the same page. The Bootstrapper downloads the runtime when it runs, so it fails the same way.

WebView2 is the only thing Launcher's installer downloads, and Launcher itself has no auto-updater.

## Java Not Found

The administrator is a JavaFX application, so Launcher must start it with a **JavaFX-enabled JDK**. A plain OpenJDK will start and then fail with "JavaFX runtime components are missing".

Launcher does not auto-detect or guess a JDK. It resolves Java in this order:

1. The connection's **Java Home** field, if set (`<Java Home>/bin/java`)
2. Otherwise `java` on the system `PATH`

Before any download, Launcher runs a fast `java -version` check. If that fails, the launch is aborted with:

> Java (with JavaFX) not found ... Set Java Home to a JavaFX-enabled JDK, or put one on PATH.

To fix it, install a JavaFX-enabled JDK and either set the connection's **Java Home** to it or put its `bin` directory on `PATH`.

Note: the `java -version` check only confirms a Java runtime is launchable, not that it includes JavaFX. If that check passes but the administrator window never appears and the console shows "JavaFX runtime components are missing", the resolved Java lacks JavaFX — switch **Java Home** to a JavaFX-enabled JDK.

## Launch Hangs or Fails Silently

- Check the connection address is correct (must include protocol and port, e.g., `https://myserver:8443`)
- Verify the server is reachable (check the status indicator on the main screen)
- Make sure the connection's Java points to a JavaFX-enabled JDK (see [Java Not Found](#java-not-found))
- Enable **Show console** in the connection options to see the administrator's stdout and stderr in a native console window

## Certificate Trust Issues

Launcher pins each connection's TLS certificate on first use (trust-on-first-use). The trusted fingerprint is stored per connection as `pinnedCertSha256` inside `~/.launcher/launcher-data.json` — there is no separate trust-store file.

**First connection** — Launcher captures the server's leaf certificate and shows its SHA-256 fingerprint in a "Trust this server's certificate?" prompt. Verify the fingerprint with the server operator out-of-band before trusting; clicking **Trust certificate** saves it as the pin.

**Certificate changed** — On a later launch, if the server presents a different certificate you'll see a "This server's certificate changed" warning showing both the new fingerprint and the one you previously trusted. This is expected after a legitimate certificate renewal or re-issue. If you did not expect it, stop — a changed certificate can indicate an interception attempt. Only click **Trust new certificate** after confirming the change with the operator; doing so replaces the stored pin.

## Server Shows as Unavailable (Red Dot)

The status check makes a quick HTTP `GET` to `/api/system/info` with a 2 second connect timeout. Common causes for unavailable status:

- Server is down or unreachable
- Firewall blocking the connection
- Incorrect address (wrong port, missing `https://`)
- Connection timed out (2 second limit)

The status probe accepts self-signed certificates and ignores hostname mismatches, so it is purely a reachability check. It does **not** verify the certificate pin — a green dot means the server answered, not that its certificate matches what you trusted. The pin is checked separately at launch time.

## "The version matches but the files changed" (Cache Collision)

If a launch stops with a warning that the cached **engine** files for an engine type and version don't match what the server sent, two of your connections are almost certainly sharing one cache directory while pointing at different engines.

The JAR cache is keyed by **engine type + version**, and a given engine release always ships identical core jars. The usual cause is a connection left on the default **Open Integration Engine** engine type that actually points at a different engine (for example, Mirth) at the same version number, so both connections resolve to the same `cache/{engine-type}/{version}/` directory.

This warning covers core engine files only. Extension jars change whenever you upgrade an extension, which is normal, and Launcher just downloads them. **Before 2.3.0** extensions were included in this check, so upgrading an extension or installing a new one could block the launch with this warning; the only way past it was deleting the cache directory. If you are seeing that on an older build, upgrade to 2.3.0.

To fix it, open the connection editor and set the **Engine Type** field to a distinct value for each engine, so they no longer collide. You can also click continue to overwrite the cache for the current launch, but the two connections will keep fighting over the shared directory until their engine types differ.

## Administrator starts, then throws Java errors

If the administrator window appears and then fills with Java errors — typically `NoClassDefFoundError` or
`ClassNotFoundException` — shortly after you installed or upgraded an extension on the server, you are hitting a bug
fixed in **2.3.0**.

Older builds kept the server's file list in memory for two minutes and reused it on a relaunch instead of asking the
server again. Install an extension and relaunch inside that window and the administrator started against the previous
list, so the new extension's classes were missing and it failed at runtime rather than at launch.

From 2.3.0 every launch re-fetches the JNLP and re-verifies the cached files, so the list is never stale. On an older
build, waiting two minutes before relaunching avoids it.

## Mirth 4.7.x: `IllegalAccessError` on `NativeDate`

On Launcher versions before 2.2.0, launching a Mirth 4.7.x administrator could fail at login with:

> java.lang.IllegalAccessError: ... org.mozilla.javascript.NativeDate

Mirth 4.7.x ships patched Rhino overlay jars (`*-mc-modifications.jar`) that must load ahead of the stock Rhino jar on the classpath. Older Launcher builds sorted the jars alphabetically, which loaded the stock jar first and triggered the access error. **This is fixed in 2.2.0**, which preserves the JNLP-declared jar order. If you still hit it, update to 2.2.0 or later. Clearing the affected cache (`rm -rf ~/.launcher/cache`) forces a clean re-download in the correct order on the next launch.

## Data Migration

Launcher automatically migrates data from previous versions on first run:

| Version | Data Location |
|---------|---------------|
| < 0.2.0 (Catapult) | `~/catapult-data.json` |
| 0.2.0 - 1.x (Ballista) | `~/.ballista/ballista-data.json` |
| 2.x+ (Launcher) | `~/.launcher/launcher-data.json` |

Migration is automatic and non-destructive (moves the legacy file only when no current file exists).

## Build Issues

### DMG Bundling Fails on macOS

Install `create-dmg`:
```bash
brew install create-dmg
```

The `.app` builds successfully even without this — only the DMG packaging step requires it.

### OpenSSL Errors on Windows

Launcher builds `native-tls` with vendored OpenSSL, which needs an OpenSSL build toolchain — Perl on all platforms, plus NASM on Windows. See [Building from Source](Building-from-Source#openssl-build-toolchain) for setup instructions.

### Cargo Build Fails

Make sure you are running from the repo root, not from `src-tauri/`:
```bash
# Correct
npm run tauri build

# Or for Rust-only checks
cargo check --manifest-path src-tauri/Cargo.toml
```

## Resetting Data

To start fresh, remove the data directory:
```bash
rm -rf ~/.launcher
```

This removes all connections (including their trusted certificate pins), cached JARs, and logs. Launcher will recreate the directory on next launch.
