Not complete yet*

Overall configuration is the config to let you adjust features, overall performance, thread management and premium message etc
The configuration cannot be reload while server is on, you need to restart the server for reloading.

File location: %Server Folder%/imanity.yml

Index:

* [misc](https://github.com/Imanity-Software/ImanitySpigot/wiki/Overall-Configuration#misc)
* [asynchronous](https://github.com/Imanity-Software/ImanitySpigot/wiki/Overall-Configuration#asynchronous)
* [anti_crash](https://github.com/Imanity-Software/ImanitySpigot/wiki/Overall-Configuration#anti_crash)
* [thread](https://github.com/Imanity-Software/ImanitySpigot/wiki/Overall-Configuration#thread)

# Sections


## misc:

* weather_changes (true/false): Toggle natural weather changes

* spawn_endermite (true/false): Toggle to spawn endermite when enderpearl teleporting

* old_enchanting (true/false): Toggle 1.7 style enchanting, automatically put lapis, hide enchant content and experience cost on 1.8+ clients

* use_higher_durability (true/false): Item damage will be divide by 2 (Items can be used 2x longer)

* show_hidden_player_in_tablist (true/false): When player is hided by plugin, it will still show the player on tablist

* integer_health_criteria (true/false): Tablist health style will be number instead of heart icon with this option

* keep_alive_packet_frequency (number ticks): The frequency to send keep alive packet (the packet to let client and server knows the connection data)

* save_player_data (true/false): Should save player datas, if false, it wouldn't save inventory, health and hunger data etc on player disconnected

* cached_player_data (true/false): Cache player data in runtime when player disconnect, so it doesn't required to load data files again when player rejoin

* instant_respawn (true/false): When player die, player will instant respawn without respawn screen

* update_ping_in_tablist (true/false): Should server update players ping in tablist

* debug_mode (true/false): It wouldn't be on normally, unless we tell you to do that for some debug informations

* profiler_write_to_file (true/false): ImanitySpigot had built in profiler, and if it's on, it will write profiler information into files at [%Server Folder%/iSpigot/profiler/]

* block_hit_mechanics (true/false): Bring 1.7 block hit mechanics back, it will let block hit works properly

* disableEntityTracking (true/false): Basically hide every single entities, it wouldn't send any entity related packets to player

## asynchronous:

This section manage asynchronous/parallel related things

* world (true/false): Parallel world calculation, It will separate world calculation workload into multiple threads, 1 world = 1 thread, It will be **heavy** performance boost if you have lot worlds, but if you only had single world then it's useless

* hit_detection (true/false): Runs hit detection calculation in async

* entity_tracking(true/false): Parallel entity tracking calculation, It will separate entity tracking workload into multiple threads, It will be **heavy** performance boost if you had lots of entity in single area

## anti_crash:

This project does not focus on anti crash protection, there will only be few of them implemented

* armorstand_crash_fix: Fix armorstand crashes

## thread:

This section manage thread related things, some feature in asynchronous section are related to this

* better_post_to_sync: This option will modify minecraft postToMainThread method, before it was a queue store all post to sync thing, and run the queue when tick start, this option will always run post to sync while server thread is free

* post_player_action_to_world_thread: This option will post player packet that related to world into world thread, we didn't do much work on it yet, it may not be stable

  > amount

  This section controls thread amount of parallel related things

  * entity_tracking: This option controls how many thread to seperate workload from entity tracking

  * path_search: ImanitySpigot had built in async ai path searching, this option controls how many thread to handle it

  * world_management: This option controls how many thread to seperate workload from parallel world calculation, If there is more world then the thread amount, it will use the thread that been used

## thread_type:

This section manage to configure how some threads to be executed, this normally wouldn't be changed, we suggest to keep default

There are 3 kinds of options:
 - EXECUTOR - Use executor to run directly
 - SCHEDULED_EXECUTOR - Use executor to execute with scheduler ticking
 - JAVA_THREAD - Use java thread to run

  * hit_detection: For Async Hit Detection Thread

## command:

This section provides you the ability to configure or toggle the commands

  * ping_command: Enable/Disable the "/ping" command, this command is used to check their latency of the connection

  * cpu_information_in_tps_command: Enable/Disable to display your cpu information (cores and cpu load), disable it would reduce a LITTLE bit of loads for /tps (basically no different)

  * blocked_server_reload_command: Toggle to disable /reload command in the server, why? first via-version and via-rewind does not support /reload command, so our spigot does not design for reload command and we don't recommend to use reload AT ALL, if you KNOW what you were doing, you can set it to false

  * knockback_aliases: To configure the aliases for /knockback command, it's needs to be changed when there are some plugin command also uses /kb as their command aliases

## cannons:

  * break_obsidian: Toggle the ability for tnt to break obsidians

  * cannon_left_shooting: Toggle the ability for tnt left shooters

  * hide_tnt_entities: Toggle to hide tnt entities (improve client side fps)