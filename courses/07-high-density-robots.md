# Course 7: RPA: High Density Robots
Beginner, 30 min, 5 lessons. COMPLETED 2026-12-07: 30 points + badge. All 3 knowledge checks passed.

## L1 What is a High Density Robot (HDR)?
- HDR = several bot processes run **at the same time on one machine**, each in its own **isolated Windows user session**. The machine must support concurrent user sessions.
- Normal unattended architecture = **one robot per machine**, which means more machines and more cost.
- HDR uses **Windows Server Remote Desktop Services** to host many robots on one server. More throughput, less infrastructure.
- UiPath equivalent: high-density robots on Windows Server (several unattended robots/sessions on one machine).

## L2 Use case and benefits
- Example: Finance, HR and Operations each run invoice bots on separate machines (costly, underused). HDR: one powerful Windows Server with concurrent sessions runs all of them in parallel, isolated.
- Personas/roles that configure HDR: **release managers and admins**.
- Benefits: **lower infrastructure cost** (fewer machines), **session isolation** (no interference between processes), **parallel execution** (many robots connected to one machine).
- Check: primary requirement = **a Windows Server machine that supports concurrent user sessions**.

## L3 HDR configuration
1. On Windows Server, install **Remote Desktop Session Host**; add users allowed to RDP to the server.
2. **Restart** the server.
3. In RPA Hub, **enable the HDR option** on the robot record ("High Density Robot" checkbox when creating the unattended robot).
4. Install the **Unattended Robot** app.
5. In Unattended Robot, **add user profiles** so several robots can run jobs concurrently.
- The VM must support multiple simultaneous user sessions.
- Screen resolution: robots on one machine may use different resolutions if they run **different** processes; if they all run the **same process with Computer Vision actions**, resolution must match. Default 1920x1080.
- One automation per Windows user session at a time; same automation on all robots or different automations at once.
- If user A is RDP'd in and a job triggers for user A, the manual session is **disconnected and handed to the robot** (user can reconnect to watch).
- Changing robot type HDR <-> standard: **reconnect** the Unattended Robot.
- Check (select all): restart server, install RD Session Host, install Unattended Robot, enable HDR in RPA Hub (NOT "configure on a VM without RDP").

## L4 System requirements, troubleshooting, limitations
- Per robot runtime - software: **Windows Server 2022**, .NET 4.7.1+, DPI scaling off.
- Hardware per runtime: minimum 2 cores 1.8 GHz, 4 GB RAM, 50 GB free disk; recommended 4 cores 2.4 GHz, 8 GB RAM, 100 GB.
- **Multiply** requirements by the number of concurrent runtimes (3 robots = minimum 6 cores, 12 GB RAM).
- Troubleshooting: RDP logon errors are in the **service logs** (look up Microsoft disconnect reason codes); process names may differ between server and dev machine - check them in automations.
- Limitations: Unattended Robot UI usable by **one user at a time**; after upgrading RPA Hub install the **latest Unattended Robot** (backward compatibility); **HDRs can't be added to a Robot Pool**.
- Check: hardware requirements are **multiplied by the number of concurrent runtimes**.

## L5 Summary
- Isolated parallel sessions on one Windows Server; lower cost; one automation per user session; multiply hardware per runtime; one user on the robot UI at a time.

## Relevance to our migration
- If the account bots (create/modify/remove) run as several unattended bots, one Windows Server 2022 HDR host could replace several VMs - size it at (number of robots x 4-8 GB RAM). Remember HDR robots can't join a Robot Pool, and Smart Card login isn't supported on HDR.

## Quiz additions
1. What is a High Density Robot? - Several robots running bot processes at once on one machine in isolated Windows user sessions.
2. Primary requirement for HDR? - Windows Server that supports concurrent user sessions (Remote Desktop Session Host).
3. Which OS does HDR need? - Windows Server 2022.
4. Five setup steps? - Install RD Session Host + add RDP users; restart; enable HDR on the robot in RPA Hub; install Unattended Robot; add user profiles.
5. How do hardware requirements scale? - Multiply by the number of concurrent runtimes.
6. Can HDRs join a Robot Pool? - No.
7. When must robots on one HDR machine share a screen resolution? - When they all run the same process using Computer Vision actions.
8. What happens if a job triggers for a user who is RDP'd in? - Their session is disconnected and handed to the robot.
9. Who configures HDR? - Release managers and admins.
