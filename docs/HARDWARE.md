# Hardware Compatibility Plan

## Initial validation target

| Component | Target |
|---|---|
| Laptop | ASUS X541UV |
| CPU | Intel Core i5-6198DU, 2 cores / 4 threads |
| Integrated GPU | Intel HD Graphics 510 |
| Discrete GPU | NVIDIA GeForce 920MX (Maxwell) |
| RAM | 4 GB |
| Storage | 256 GB SSD |
| Display | External monitor currently used |
| Input | Keyboard, mouse, USB/Bluetooth controller |

These details are a target profile from project planning and must be confirmed on the actual machine before driver decisions.

## Graphics validation checklist

- [ ] Record PCI IDs with `lspci -nnk`.
- [ ] Check firmware and kernel messages.
- [ ] Confirm Intel graphics acceleration.
- [ ] Test Nouveau first as a safe baseline.
- [ ] Research the correct NVIDIA legacy driver branch for the exact 920MX PCI ID.
- [ ] Verify Vulkan support and 32-bit graphics libraries if Steam/Proton is installed.
- [ ] Confirm external display output.
- [ ] Keep a recovery boot option if the proprietary driver fails.

Do not assume that a driver version number alone guarantees compatibility. Maxwell support, Debian packaging, kernel ABI, Xorg and Vulkan requirements must all match.

## Low-memory policy

4 GB RAM is constrained for modern Windows games and large launchers. Keep the base desktop light, avoid running several launchers simultaneously, use zram only after testing, and close background applications safely. Do not claim that all modern games will run acceptably.
