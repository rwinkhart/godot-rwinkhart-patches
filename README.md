# Godot Engine - rwinkhart Patches
This is a convenience repo to make it easier for me to compile up-to-date Godot with custom patches needed for my projects.

# Applying & Building
This `master` branch does not have any patches applied and is not kept in sync - you should not build it.
Instead, a new branch is made for each Godot release and the patches from the `1patches` folder are applied to the branch.

Refer to [the Godot documentation](https://docs.godotengine.org/en/latest/engine_details/development/compiling/compiling_for_linuxbsd.html) for build instructions. I build on Ubuntu 26.04 with `scons platform=linuxbsd production=yes accesskit=no`.

Additionally, in order for builds exported from this fork to function as expected, you will need a custom release template. This template is built with `scons platform=linuxbsd target=template_release production=yes accesskit=no` and is output to the `bin` directory. To use this template in Godot, enable "Advanced Options" in your project's export settings and set the custom release template path to the path of `godot.linuxbsd.template_release.x86_64`

# Current Patches
- `linux-vulkan-extensions.patch` was sourced from [the Liminetics fork](https://github.com/liminetics/godot) of Godot. It is required to enable loading additional Vulkan extensions on Linux. For my use-case, this is needed for some OpenVR features.
