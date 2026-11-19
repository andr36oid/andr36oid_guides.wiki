To some degree, this is expected. Android still runs in the background (looking to address this with the next update).
Otherwise:

android is heavy! The balanced power profile is pretty conservative, I might have overcorrected on that because of the battery issues of previous builds. Try the Performance profile and/or game mode.

The reason you want performance profile even with low end console is that Balanced only brings in higher CPU frequencies if the CPU is loaded, but low end consoles don't tend to do that. Usually single core only and not too high frequency required, so Android optimizes for battery. In this regard Android vs Linux is not quite an apples to oranges comparison unless you run in performance mode, because the system aggressively tries to maximize battery since it was designed for phones.

Help is also on the way. The next release will feature Vulkan support, which boosts some consoles by up to 2x.