R-Team OC Linux Edition (Alpha)

R-Team OC comes to Ubuntu. This first preview brings the familiar Build 217 dashboard to Linux with live Radeon telemetry, a simulation mode, and exportable diagnostics.

Release: v0.01 Tester Preview · Package 0.0.1-2
Target: Ubuntu 24.04 Desktop · x86-64
Native telemetry: AMD Radeon GPU using the Linux amdgpu driver
Install and launch
Download rteamoc-linux_0.0.1-2_amd64.deb from the release assets. Open Terminal in the download folder and run:
sudo apt install ./rteamoc-linux_0.0.1-2_amd64.deb
rteamoc-linux

Run the app as your regular user. The installer includes the .NET runtime.
What’s in this preview
- Live telemetry for GPU and VRAM clocks, utilization, power, voltage, fan speed, and temperatures where the driver exposes them.
- Session minimum, average, and maximum readings on the dashboard.
- Simulation mode for trying the dashboard and virtual power-limit controls.
- Driver Features window with Build 217-style controls ready for future Linux validation.
- JSON diagnostic export from the dashboard or the Features window.
Native tuning and driver feature controls are locked in this preview. A dash means a sensor reading is unavailable.
Help test on Ubuntu
1. Open Native AMDGPU and confirm the app detects your Radeon. The adapter may appear by PCI device ID and address. If you have both integrated and dedicated graphics, check the adapter your game uses.
2. With the game closed, check that the readings look plausible. Open Tuner → Features → Export diagnostics and save idle.json.
3. Start a game or benchmark. Check that GPU load, clock, power, and temperature respond as expected. Save gaming.json while the workload is still running. Windowed mode or a second monitor can help if the game throttles when it loses focus.
4. Share both JSON files, your Radeon model, and any readings that look stuck, missing, or implausible. If no GPU appears, export the report anyway.
The current build has passed simulator, diagnostic, and headless UI checks. This tester round is for confirming Ubuntu desktop installation, Radeon detection, and live telemetry on real hardware.

Thanks for helping bring R-Team OC to Linux.

— ShrimpBrime

## Related tools

- [R-Team OC](https://github.com/ShrimpBrime/R-Team-OC) — AMD Radeon tuning and live GPU telemetry on Windows.
- [Warp Core PhysX Bench](https://github.com/ShrimpBrime/Warp_Core_Physx_Bench) — CPU, CUDA, and Vulkan physics benchmarking.

## Support development

If you find this tool useful, you can [make an optional donation via PayPal](https://paypal.me/ShrimpBrime) to support continued development across the ShrimpBrime app fleet.
