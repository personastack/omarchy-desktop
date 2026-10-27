# Omarchy desktop environment reference

This is a native Electron client with a local Go companion. It is not a LAN or Railway backend service. It uses native Secret Service custody for machine credentials. None of the inputs below grants PersonaStack account or workspace authorization. Do not put server credentials in the client environment or renderer.

## Application input

| Name | Purpose and binding | Requiredness and unset behavior | Secret / environment |
| --- | --- | --- | --- |
| `PERSONASTACK_DEFAULT_URL` | `src/main.ts` passes it to `src/security.ts:resolveAppURL`. Selects the hosted app origin. | Optional. A valid `--personastack-url` argument wins, then this valid HTTP(S) URL, then the compiled product URL. Invalid values fall through. | No. Native client for the selected environment. No Kubernetes canonical binding. |

## Graphical session and child projections

Session values come from the logged-in Linux desktop. They are not desired server configuration in 1Password. All are non-secret configuration or session locators. Do not log private session paths or addresses. The source applies finite allowlists instead of forwarding machine credentials to Cua.

| Names | Reader / purpose | Requiredness and unset behavior |
| --- | --- | --- |
| `XDG_RUNTIME_DIR`, `HYPRLAND_INSTANCE_SIGNATURE` | `src/hyprland-pin.ts` event socket and `companion/internal/hyprlandlock/lock_linux.go` lock-state query. Also Cua child projection. | Required for these Hyprland operations. Missing/invalid session context disables compositor pin dispatch and leaves lock state unknown/fenced. No project default. |
| `XDG_DATA_HOME` | `companion/internal/cuainstaller/installer.go`, `companion/localsession/fileinstaller_linux.go`: app-managed driver and plugin installation root. | Optional. Defaults to `$HOME/.local/share`. Relative/unsafe local install paths are rejected by the owning installer. |
| `XDG_SESSION_TYPE`, `WAYLAND_DISPLAY`, `DISPLAY` | `companion/internal/supportprofile/report_linux.go`: bounded support metadata; inherited by Cua. | Optional observations. Missing display inputs report absent; session type has no project default. Their presence is not native acceptance evidence. |
| `HOME`, `PATH` | Local Session login-shell probe in `companion/localsession/probe.go`; child process and tool lookup. | Expected session values. Probe requires valid executable/home/profile results. OS home lookup supplies installer fallback. No alternate server value. |
| `CODEX_HOME`, `CLAUDE_CONFIG_DIR` | Local Session profile discovery and explicit selected-profile child binding. | Optional. Login-shell probe defaults to `$HOME/.codex` and `$HOME/.claude`. Selected profile replaces the corresponding child variable. |
| `USER`, `LOGNAME`, `SHELL`, `TMPDIR`, `LANG`, `LC_ALL`, `LC_CTYPE` | `companion/internal/cuamcp/client.go` and `desktopprocess/process_linux.go`: inherited account, shell, temporary-directory and locale context. | Optional inherited values. Unset names are omitted. No app-specific default in these allowlists. Shell selection for Local Session uses the account record. |
| `XDG_CURRENT_DESKTOP`, `XDG_SESSION_DESKTOP`, `XDG_CONFIG_HOME`, `DBUS_SESSION_BUS_ADDRESS`, `AT_SPI_BUS_ADDRESS`, `XAUTHORITY`, `GDK_BACKEND`, `QT_ACCESSIBILITY` | `companion/internal/cuamcp/client.go`: allowlisted Cua graphical/accessibility child environment. | Optional inherited platform inputs. Unset names are omitted. Cua owns interpretation. These are not independent PersonaStack runtime settings. |
| `CUA_DRIVER_RS_TELEMETRY_ENABLED`, `CUA_DRIVER_RS_UPDATE_CHECK`, `CUA_DRIVER_PERMISSION_MODE` | Cua child outputs in `companion/internal/cuamcp/client.go`. | Always forced to disabled telemetry, disabled update checks, and `standard` permission mode. Parent values cannot override them. | 

The Cua projection is the nine account/locale names above plus display/session, XDG, D-Bus, accessibility and toolkit names. The managed-command projection in `desktopprocess/process_linux.go` is only `PATH`, `HOME`, `USER`, `LOGNAME`, `SHELL`, `TMPDIR`, `LANG`, `LC_ALL`, `LC_CTYPE`. Local Session invokes the user's login shell and retains its environment for the selected harness. Arbitrary user/provider variables carried by that shell are upstream harness configuration, not new PersonaStack settings.

## Build and test helpers

| Names | Purpose | Requiredness and unset behavior | Secret / environment |
| --- | --- | --- | --- |
| `GOTOOLCHAIN` | `package.json` companion build selects the pinned Go toolchain. | Build command sets `go1.27.1`. No operator override at that assignment. | No. Developer/build only. |
| `GOPRIVATE` | README's private producer-module retrieval setup. | Set `github.com/personastack` with configured Git authentication when building the private dependency. Standard Go behavior applies when unset. | No. Developer/build only. |
| `PATH` | `packaging/PKGBUILD` prepends its pinned npm shim. | Inherits the packaging tool path. | No. Packaging only. |
| `CUA_HELPER_HOLD_OUTPUT_CHILD`, `CUA_HELPER_OUTPUT_RELEASE`, `CUA_HELPER_OUTPUT_OVERFLOW`, `CUA_HELPER_OUTPUT_OVERFLOW_GATE`, `CUA_HELPER_STALL_AFTER_LIST`, `CUA_HELPER_UNCERTAIN_OUTCOME`, `CUA_HELPER_UNCERTAIN_REQUESTS`, `CUA_HELPER_UNCERTAIN_DISPATCHED`, `CUA_HELPER_TERMINAL_OUTPUT`, `CUA_HELPER_TERMINAL_OUTPUT_RELEASE`, `CUA_HELPER_MALFORMED_MODE`, `CUA_HELPER_CLICK_STARTED`, `CUA_HELPER_CLICK_RELEASE`, `CUA_HELPER_EXIT_MARKER` | `companion/internal/cuamcp/client_test.go` self-executed fake child controls. | Set by individual fixtures only. Unset disables the respective mode or supplies no fixture path. Never configure for the real companion. | No real credentials. Test only. |

`SECRET_PATH` and `ARGS_PATH` in `credentialstore/secret_service_test.go` are fixture script locals. The fixture builder writes them into fake shell scripts; they are not real credential-store inputs. Packaging `srcdir`/`pkgdir`/`pkgver` are makepkg variables, not environment contract keys. Standard Electron, npm, Go and Linux environment features not explicitly read/projected here remain tool-owned.

## Maintenance

Update this inventory with any reader, generated child projection, helper or default change. There is no Kubernetes/Registry value map for this client. This internal developer inventory changes no public customer workflow. No public-doc generation is required.
