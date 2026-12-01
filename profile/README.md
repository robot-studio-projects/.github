# Robot Studio Projects

Open robots and machines designed in [Robot Studio](https://github.com/Niomatic/robot-studio), the desktop studio where
AI agents and people design complete robots together: mechanics, electronics, firmware and manufacturing in one
project.

Every repository here is one project you can open, change and build:

- **`project/`** is the Robot Studio project. Open its `project.rsproj` in Robot Studio to see it in 3D, move its
  joints, play its motions, read its schematic and code, and change any of it.
- **`build/`** is what a workshop works from: the shopping list, every made part as STEP plus a manufacturing drawing
  (PDF and DXF) that states its material, stock, tolerances and route, the firmware, and the assembly sequence.
- **`images/`** shows what it is before you open anything.

## Projects

| Project | What it is |
| --- | --- |
| [cnc-dual-carriage-table](https://github.com/robot-studio-projects/cnc-dual-carriage-table) | A desktop CNC table: fixed belt gantry with two independent carriages, a moving Y table on MGN12 rails with a T8 lead screw, a Z axis with an RS-775 spindle, a slotted bed with hold-down clamps. 307 parts, 4 axes. |
| [prusa-i3-mk3s](https://github.com/robot-studio-projects/prusa-i3-mk3s) | Robot Studio i3 MK3S+: a 3D printer built on the open-source Original Prusa i3 MK3S+. It uses Prusa's printed parts from their STEP and STL files, the frame from their DXF drawings and the travel from Prusa Firmware, and carries Robot Studio's mark. 102 parts; X, Y and Z move over their full travel. GNU GPL, like Prusa's files. |

## Using a project

1. Install Robot Studio from [Niomatic/robot-studio](https://github.com/Niomatic/robot-studio).
2. Clone or download a project repository.
3. In Robot Studio, choose **Open project** and pick `project/project.rsproj`.

Ask an AI agent connected to Robot Studio over MCP to explain, change or extend a project. Robot Studio checks every
change: interference between solids, joint travel, electrical rules and physics.

## Licences

Unless a repository says otherwise, its hardware is licensed under the CERN Open Hardware Licence Version 2 – Strongly
Reciprocal (CERN-OHL-S-2.0), and its firmware and software under the MIT License.
