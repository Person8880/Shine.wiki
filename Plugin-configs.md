## Overview
Shine, unlike DAK, stores plugin files for each individual plugin instead of making one monstrously large config for the whole lot.

By default, these files will be created and read from **config://shine/plugins**. You can change this in the base config by changing the *ExtensionDir* config option. If you want plugin configs to be in the main folder, then it should be just **"config://"**.

**Shine will automatically create configs for its plugins if they are not present.** You can either let it do this and then tweak them, or view the plugin's documentation on this wiki and take the default config from there. Note that the wiki may be outdated and missing options.

Each plugin config file is independent of the others and of the base config and determines settings for the plugin only. You only need configs for the plugins you are going to use.

