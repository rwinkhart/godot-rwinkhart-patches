# Godot Engine - rwinkhart Patches
This is a convenience repo to make it easier for me to compile up-to-date Godot with custom patches needed for my projects.

# Applying & Building
This `master` branch does not have any patches applied and is not kept in sync - you should not build it.
Instead, a new branch is made for each Godot release and the patches from the `1patches` folder are applied to the branch.

Refer to [the Godot documentation](https://docs.godotengine.org/en/latest/engine_details/development/compiling/compiling_for_linuxbsd.html) for build instructions. I build on Ubuntu 26.04 with `scons platform=linuxbsd production=yes accesskit=no`.

# Current Patches
- `linux-vulkan-extensions.patch` was sourced from [the Liminetics fork](https://github.com/liminetics/godot) of Godot. It is required to enable loading additional Vulkan extensions on Linux. For my use-case, this is needed for some OpenVR features.
