** Overview
Shine, unlike DAK, stores plugin files for each individual plugin instead of making one monstrously large config for the whole lot.

By default, these files will be created and read from **config://shine/plugins**. You can change this in the base config by changing the **ExtensionDir** config option. Note that subfolders are denoted with **\\**, be sure to define the path in this way or it will not work.

Each plugin config file is independent of the others and of the base config and determines settings for the plugin only. You only need configs for the plugins you are going to use.

