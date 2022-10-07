To start/enable quests run `/quests enable` or activate questing in the server settings

* ✔️ works
* ⚠️ progression possible but bugs happen, see note
* ❌ no natural progression possible, see notes
* ❓ unknown 
* bw = scripts in bigworld server config
* m = main quest

The Outlander Who Caught the Wind (Prologue Act 1 - https://genshin-impact.fandom.com/wiki/The_Outlander_Who_Caught_the_Wind) | works<br />(bw-on) | works<br />(bw-off) | logout<br />login<br />works | Problems \ Notes
-- | -- | -- | -- | --
m351 : Wanderer's Trail [500 CExp, 225 AExp, 975 Mora] | ✔️ | ⚠️ | ⚠️ | completion possible without commands, but with some bugs
35104 : Wanderer's Trail - Traveler and Paimon Intro Cutscene | ✔️ | ✔️ | ✔️ |
35100 : Wanderer's Trail - Go to Paimon | ✔️ | ❓ | ⚠️ | If you log out and log back in, Paimon will be shown as at 0,0,0 going to the intended location where paimon should stay still works though
35107 : Wanderer's Trail - #QUEST_HIDDEN | ✔️ | ❓ | ⚠️ | If you log out and log back in, Paimons location will be shown as 0,0,0 following the intended path still works though
35101 : Wanderer's Trail - Follow Paimon | ✔️ | ❓ | ⚠️ | If you logout, you will be reset to quest 35100 and you will not see paimon, progression still works
35106 : Wanderer's Trail - Unlock the Teleport Waypoint | ✔️ | ✔️ | ⚠️ | If you didn't log out, Paimong will move and the quest marker will be in the right position, if not, the quest marker remains at 0,0,0.
35105 : Wanderer's Trail - Go to the foot of the cliff | ✔️ | ❓ | ⚠️ | If not relogging, Paimon will now be with you and move with you.
35103 : Wanderer's Trail - [N/A] 469284815 #QUEST_HIDDEN | ✔️ | ❓ | ⚠️ |
35102 : Wanderer's Trail - Climb to the top of the rock face | ✔️ | ❓ | ⚠️ | Quest 35200 was automatically added to the In Progress list. All quest markers are now gone from the screen.
  |   |   |   |  
m352 : Bird's Eye View (Teyvat Archon Quest Prologue: Act 1 - 1) [500 CExp, 225 AExp, 975 Mora] | ✔️ | ⚠️ | ⚠️ | completion possible without commands, but with some bugs
35200 : Bird's Eye View - Follow the path | ✔️ | ❓ | ⚠️ | No new quest marker is automatically added. Opening the quest journal and selecting navigate will added it to the screen in the correct location. If relogged, quest marker updated in the correct location. https://i.ibb.co/cw9Qwfm/image.png
35201 : Bird's Eye View - Go to Paimon  | ✔️ | ❓ | ⚠️ | Paimon will stay with the player. If relogged, Paimons' model will remain at 0,0,0. At 9m from marker which is supposed to start the cutscene where Paimon signals to the Statue of the Seven. TODO check
35202 : Bird's Eye View - Talk to Paimon | ✔️ | ❓ | ⚠️ | TODO
35203 : Bird's Eye View - Follow Paimon | ✔️ | ❓ | ⚠️ | When following the path and reaching the edge of the lake, LUA Script error on console: https://i.ibb.co/prfYC9N/image.png which is supposed to play the small cutscene focusing the Statue of the Seven that plays when using "quest finish 35203". Quest markers remain in the same positions. Reaching the island in Starfell Lake causes LUA Script error: https://i.ibb.co/nBsdD4z/image.png Using "quest finish 35204" does nothing because this statue is unlocked by default when using Grasscutter. Login out of the game in this spot will render the account useless. Infinit white screen after login back in, new account is needed.
35204 : Bird's Eye View - Swim to the island in Starfell Lake | 35203 |   |   | Reaching the island will cause LUA Script error: https://i.ibb.co/YZV5gqJ/image.png , use "/quest add 35205" to fix the softlock from 35204 and will play the cutscene before the Traveler touches the Statue of the Seven, which is possibly the cause for the script error. After the cutscene, the camera might be very far away, just moving the camear fixes it. The ending of the cutscene should have unlocked the area of the map that is currently unlocked, which is possibly the cause for the softlock on 35204.
35205 : Bird's Eye View - Statue of The Seven (I) unlocked | 35204 |   | 500 CExp, 225 AExp, 975 Mora |  
  |   |   |   |  
Unexpected Power (Teyvat Archon Quest Prologue: Act 1 - 2) |   | /quest finish 35301 |   |  
35301 : Unexpected Power - Talk to Paimon | 35205 | /quest add 35312/quest finish 35312 |   | Paimon has detached from the player. Quest 35301 will was not added automatically. Using "/quest finish 35205" will cause LUA Script error: https://i.ibb.co/LCSDdNt/image.png Using "/quest add 35301" will cause LUA Script error: https://i.ibb.co/2qR0Q0K/image.png. Use "/quest finish 35302" to fix softlock. A new entry should appear in quest log.
35312 : Unexpected Power - Exit area rollback failed (Player exits area before triggering 35301, you can call add 35312 which will trigger cutscene, but you will have a UI bug) | 35205, F 35301 | /quest finish 35302 |   | It is possible that the slime were killed or died to the environment before getting here. Spawning Pyro Slimes doesn't work. ("/spawn 20011201 3 1"). Use "/quest finish 35309" to continue.
35302 : Unexpected Power - Unleash Your Elemental Skill | 35301 | Kill Slimes |   | Holding your Elemental Skill will do nothing. Use "/quest finish 35303" to continue.
35309 : Unexpected Power - Defeat the slimes | 35302 | /quest finish 35309 |   | Just like before, we are softlocked. Use "/quest finish 35310" to continue.
35303 : Unexpected Power - Hold Elemental Skill | 35309 | /quest finish 35303 |   | Just like before, we are softlocked. Use "/quest finish 35304" to continue.
35310 : Unexpected Power - Defeat the slimes | 35303 | /quest finish 35310 |   | Just like before, we are softlocked. Use "/quest finish 35311" to continue. This will automatically add quest 35501 to quest log. New quest marker will appear on screen.
35304 : Unexpected Power - Use Elemental Burst | 35310 | /quest finish 35304 |   |  
35311 : Unexpected Power - Defeat the slimes | 35304 | /quest finish 35311 | 20 Primo, 575 CExp, 250 AExp, 1100 Mora, 10 Sweet Madame, 10 Teyvat Fried Egg |  
  |   |   |   |  
Forest Rendezvous (Teyvat Archon Quest Prologue: Act 1 - 3) |   |   |   |  
36100 : Cutscene Trigger - #UNKOWN |   |   |   |  
36101 : Cutscene Trigger - Dvaling Flying over. | 36100 | Use /quest finish 36100, if it fails, use /quest add 36101. Try again /quest finish 36100. |   |  
35501 : Forest Rendezvous - Go to Mondstadt | 35311, 36101 | Wait until Dvalin flies over. If nothing happens after 30s, use /quest add 36101 again. Use /quest finish 35501 |   | Trying to leave the lake or teleporting will send you back to the island. LUA Script error: https://i.ibb.co/8MXjbMz/image.png Use "/quest add 35502" followed by "/quest finish 35502" this will play the cutscene were you see Venti and Dvalin. You will get teleported, and a conversation will start. The Teardrop Crystal seen in the cuscene will not be there after it ends. Possibly related LUA Script error: https://i.ibb.co/0fRBhjt/image.png
35502 : Forest Rendezvous - Advance to the heart of the forest | 35501 | /quest finish 35502 watch cutscene and finish conversation |   | Give yourself a Teardrop Crystal using "/give 100158 x1". Use "/quest finish 35504" to continue to the cutscene. After the cutscene quest 35401 will be automatically added to the quest log and a new quest marker will appear.
35503 : Forest Rendezvous - Talk to Paimon | 35502 | walk to the marker location, /quest finish 35504 |   |  
35504 : Forest Rendezvous - Investigate what Paimon has found | 35503 | /spawn 100135 |   |  
35505 : Forest Rendezvous - Talk to Paimon | 35504 |   | 575 CExp, 250 AExp, 1100 Mora |  
  |   |   |   |  
Wind-Riding Knight (Teyvat Archon Quest Prologue: Act 1 - 4) |   | Walk until you see the bridge, /quest finish 35401 |   |  
35405 : Wind-Riding Knight - Expose hidden trigger to start driving #QUEST_HIDDEN | 35404 | /quest add 35405 |   | At 25m from quest mark LUA Script error: https://i.ibb.co/NVPrLMQ/image.png Walking up to around 20m and then walking back to 25m will cause LUA Script error: https://i.ibb.co/m6PmSc0/image.png probably in charge of Ambers intro cutscene Use "/quest finish 35401" to continue.
35401 : Wind-Riding Knight - Keep heading towards Mondstadt | 35505 | /give 10000021 lv1 c0 |   | 2 new quest markers will appear on screen. Walking towards the closest one will trigger LUA Script error: https://i.ibb.co/ydyDz99/image.png Probably in charge of Ambers chat cutscene. Use "/quest finish 35402" to continue.
35402 : Wind-Riding Knight - Talk to the perky girl | 35401 | /quest finish 35405 then /quest finish 35404 |   | Give yourself Amber with "/give 10000021 lv1 c0". The airborne Anemo Slimes will not have spawned. So far, spawning chests doesn't work and chests that spawn after a quest completiong will also not spawn. Give yourself the chest items loot with "/give 11201 1" "/give 104012 1" "/give 104011 3" use "/quest finish 35404" to continue.
35404 : Wind-Riding Knight - Use Amber to defeat the airborne slimes | 35402 | Go to quest marker around 100m |   | There will probably be 4 quest markers on your screen. The one that is around 100m is the correct one. Around 7-8m distance from quest marker LUA Script error: https://i.ibb.co/c237MpC/image.png which is in charge of a camera focus and a conversation with Amber. Use "/quest finish 35403" to continue. All markers should be gone from your screen. Quest 36001 will not be added automatically.
35403 : Wind-Riding Knight - Go to the location designated by Amber | 35404 | /quest finish 35403 | 625 CExp, 275AExp, 1200 Mora |  
  |   |   |   |  
Going Upon the Breeze (Teyvat Archon Quest Prologue: Act 1 - 5) |   | No enemy for 36001. Just walk to the hilichurl camp and defeat them. |   |  
36001 : Going Upon the Breeze - Defeat the nearby hilichurls | 35403 | /quest add 36004 |   | Using "/quest add 36001" causes LUA Script error: https://i.ibb.co/GWSKMN0/image.png Using "/quest finish 36001" causes LUA Script error: https://i.ibb.co/CsxtGQg/image.png Using "/quest add 36003" causes LUA Script error: https://i.ibb.co/yqhG5vL/image.png Use "/quest finish 36003" to fix softlock and move into the cutscene that should play after defeating the enemies in the hilichurl camp.
36003 : Going Upon the Breeze - Clear out the nearby hilichurl camp | 36001 | /quest add 36005 |   | After the cutscene, quest 36004 requires talking to Amber, her model is missing, but the interaction prompt is near Paimon. If for some reason Paimon is missing, this is the position "/teleport 2221.637 224.49202 -1185.0071". Interacting with the prompt restarts the same cutscene we just saw. Since the Exquisit Chest is currently not there, use the following to give yourself the rewards "/give 102 20", "/give 201 3", "/give 305 1", "/give 60120 1", "/give 202 800" and "/give 104002 3" Using "/quest finish 36004" causes LUA Script error: https://i.ibb.co/0CjyZJH/image.png Use "/quest add 36005" to fix softlock and continue.
36004 : Going Upon the Breeze - Talk to Amber | 36003 | Go to Mondstadts entrance then use /quest finish 36005 |   | Reaching the quest marker will cause multiple LUA Script errors: https://i.ibb.co/Yjk3wP1/image.png Use "/quest finish 36005" to continue. This will start the cutscene. After that you will be in a conversation with Amber. This cutscene means that quest 35601 has been added to the quest log.
36005 : Going Upon the Breeze - Keep heading towards Mondstadt | 36004 |   | 20 Primo, 972 CExp, 275 AExp, 1800 Mora, 8 EnOre, 1 Recurve Bow |  
  |   |   |   |  
City of Freedom (Teyvat Archon Quest Prologue: Act 1 - 6) |   |   |   | You will start in the conversation that starts automatically from the ending of the previous quest. Finish it to continue.
35601 : City of Freedom - Talk to Amber | 36005 | Watch cutscene and the finish Ambers conversation. |   | Reaching the quest marker will cause LUA Script error: https://i.ibb.co/0tLzgLz/image.png Use "/quest finish 35603" to continue.
35602 : City of Freedom - [CHS] - (test)跟随安柏#QUEST_HIDDEN (Ambers conversation trigger) | 35601 | Go to the marker location, /quest finish 35603 |   | There will be no Amber to talk to, for now. Use "/quest finish 35604" to continue.
35603 : City of Freedom - Go to the location designated by Amber | 35601 | /quest add 35602, then finish conversation with Amber |   | The gluiding guide works, just follow through until you reach the quest marker location, or TP to the waypoint down below, Amber will be there waiting. Walking near Amber will trigger LUA Script error: https://i.ibb.co/WyMjfTs/image.png Talking to Amber will trigger the cutscene from quest 35604 and will TP you back up top. Just use "/quest finish 35606" to continue instead. This will start the Dvaling cutscene.
35604 : City of Freedom - Talk to Amber | 35603 | Glide down and stand next to Amber, /quest finish 35606 |   |  
35605 : City of Freedom - [CHS] - (test)开始飞行教学#QUEST_HIDDEN | 35604 |   |   |  
35606 : City of Freedom - Meet Amber at the fountain plaza | 35605 |   | 850 CExp, 250 AExp, 1625 Mora, 7 EnOre |  
  |   |   |   |  
Dragon Storm (Teyvat Archon Quest Prologue: Act 1 - 7) |   | Watch the cutscene and then wait to be airborne |   |  
35721 : Dragon Storm - Dvalin's Assault #QUEST_HIDDEN (This is usually auto triggered when finishing 35606. Only use if it failed to auto start) | 35606 | Use /killall to kill Dvalin |   | If it didn't auto start, use "/quest add 35721" to start Dragon Storm questline. Cutscene will play. Server console error when doing this: https://i.ibb.co/YTbbG3K/image.png
35722 : Dragon Storm - Fend off Stormterror | 35721 | /quest finish 35722 |   | After being teleported to Dungeon 2004, you will be thrown inmediately into the Dvaling airborne fight. The fight doesn't work, so just use "/killall" this will trigger Ventis dialog.
35725 : Dragon Storm - [CHS] - (test)地城内cs#QUEST_HIDDEN (Only use to progress from 35722, it will play the cutscene after the first damage phase) | 35722 | /teleport 2310 249 -772 3 to return to the overworld and then /quest finish 35725 to trigger the cutscene |   | No cutscene will play when fending off Dvalin as we are killing it instead of just lowering its health. Use "/quest finish 35722" and then use "/teleport 2310 249 -772 3" to move back to the overworld, follow it with "/quest finish 35725" to trigger the cutscene.
35723 : Dragon Storm - Talk to Amber | 35725 | Finish conversation with Amber and Kaeya, the go the KoF Headquarters |   | Near the stairs of the KoF Headquarters we get LUA Sciprt error: https://i.ibb.co/yYK4pvm/image.png
35724 : Dragon Storm - Go to the Knights of Favonius Headquarters | 35723 | /quest finish 35724 | 20 Primo, 1250 CExp, 275 AExp, 2400 Mora, 2 FineEnOre |  
  |   |   |   |  
Knights of Favonius (Teyvat Archon Quest Prologue: Act 1 - 8) |   | /quest add 35801, then walking into KoF Headquarters |   |  
35800 : Knights of Favonius - #QUEST_HIDDEN (Trigger for the cutscene when entering KoF Headquearters after using 35801) | 35724 | Watch cutscene and then finish the conversation. |   | After entering the KoF Headquarters, LUA Script error: https://i.ibb.co/L1FJxCy/image.png Use "/quest finish 35724" to fix the softlock, doing so trigger another set of errors in the server console: https://i.ibb.co/rvDDWQH/image.png
35801 : Knights of Favonius - Enter the Knights of Favonius Headquarters | 35800 |   |   | For some reason 358 questline (Knights of Favonius) is stored in MongoDB after 35724 is finished. If you relog the cutscene will auto play with LUA Script error on console: https://i.ibb.co/xDyxGgY/image.png Might want to attempt "/quest add 35800" and see if it works if you don't want to relog.
35802 : Knights of Favonius - Talk to Jean | 35801 |   | 1025 CExp, 225 AExp, 1950 Mora, 43 EnOre |  
  |   |   |   |  
Winds of the Past (Teyvat Archon Quest Prologue: Act 1 - 9.1) |   |   |   |  
30600 : Winds of the Past - Meet Amber at the temple | 35802 | Walk near the domain and use /quest finish 30600 |   | Doors and interactables don't work at all.
30601 : Winds of the Past - Talk to Amber | 30600 | /quest finish 30601 |   | There are a lot of LUA Script errors, but it has been really time consuming, so I will not continue grabbing them. They are all basically disantance or zone triggers for quest add or finish.
30602 : Winds of the Past - Enter the temple | 30601 | Use /dungeon 1001 to go inside dungeon, then /quest finish 30602  if it didn't auto complete |   | The console doesn't work, there are 2 options:- Move forward with /teleport -39.720013 -7.9830933 97.814545 20009- Finish domain with /quest finish 30603
30607 : Winds of the Past - [CHS] - (test)到教学点1#QUEST_HIDDEN | 30602 | The console doesn't work, there are 2 options:- Move forward with /teleport -39.720013 -7.9830933 97.814545 20009- Finish domain with /quest finish 30603 |   | After killing the 1st hilichurl, a trigger should happen that spawns another set of enemies. This doesn't happen here, so TP is the only option.
30608 : Winds of the Past - [CHS] - (test)到教学点2#QUEST_HIDDEN (Tutorial on how to aim and fire using Amber) | 30602 | If you continued, use /quest add 30608 and /quest add 30612 to see Ambers tutorial |   |  
30609 : Winds of the Past - [CHS] - (test)到教学点3#QUEST_HIDDEN | 30602 | Kill the hilichurl and move forward with with /teleport -105.43826 -12.477159 125.96655 20009 |   |  
30612 : Winds of the Past - [CHS] - (test)到垂直风场#QUEST_HIDDEN (Tutorial on how to burn stuff with Pyro) | 30602 | Kill the small group of hilichurls and move forward with /teleport -146.91986 14.49692 74.76826 20009 since the Pyro Totem doesn't work. |   |  
30611 : Winds of the Past - [CHS] - (test)地城失败#QUEST_HIDDEN (Seems to be in case the dungeon is failed) | 30602 | Walk forward and detroy the Dragon's Breath. Use /quest finish 30603 |   |  
30603 : Winds of the Past - Explore the temple's depths | 30602 | Leave the domain with /teleport 2135.7817 207.24687 -1169.445 3 then /quest finish 30604 |   |  
30610 : Winds of the Past - Talk to Amber | 30603 |   |   |  
30604 : Winds of the Past - Leave Domain (Will not show on HUD) | 30603 |   | 20 Primo, 1550 CExp, 275 AExp, 3000 Mora, 3 FineEnOre |  
  |   |   |   |  
Crash Course (Teyvat Archon Quest Prologue: Act 1 - 9.2) |   |   |   |  
30700 : Crash Course - Meet Kaeya at the temple | 35802 | Walk near the domain and use /quest finish 30700 |   | After talking to Kaeya inside the domain, the game should add Kaeya as a temporary character. Currently not possible in Grasscutter.
30701 : Crash Course - Talk to Kaeya | 30700 | /quest finish 30701 |   | Sadly, the interactable doesn't work after taking the wind current, use /teleport 476.83282 -28.540524 266.0446 20008 to move forward or noClip through the door with Akebi.
30702 : Crash Course - Enter the temple | 30701 | Use /dungeon 1 to enter the domain, then /quest finish 30702  if it didn't auto complete |   | Progressing through the spikes section is impossible without Kaeya. 3 options:- Move forward with /teleport 440.28906 -25.378126 207.3817 20008- Get early Kaeya with /give 10000015 lv1 c0- Finish domain with /quest finish 30703
30710 : Crash Course - Talk to Kaeya | 30702 | Walk forward and talk to Kaeya |   |  
30707 : Crash Course - [CHS] - (test)到教学点1#QUEST_HIDDEN | 30702 | Defeat the first pack of hilichurls to open the door. |   |  
30708 : Crash Course - [CHS] - (test)到教学点2#QUEST_HIDDEN (Cryo freezing tutorial) | 30702 | Ride the wind current and the use /teleport 476.83282 -28.540524 266.0446 20008 |   |  
30709 : Crash Course - [CHS] - (test)到教学点3#QUEST_HIDDEN | 30702 | Reach the spikes, 3 options:- Move forward with /teleport 440.28906 -25.378126 207.3817 20008- Get early Kaeya with /give 10000015 lv1 c0- Finish domain with /quest finish 30703 |   |  
30712 : Crash Course - [CHS] - (test)到教学点4#QUEST_HIDDEN (Hydro Amber tutorial) | 30702 | Continue forward, the door should open. |   |  
30711 : Crash Course - [CHS] - (test)地城失败#QUEST_HIDDEN (Seems to be in case the dungeon is failed) | 30702 | Destroy the Dragons Breath and use /quest finish 30703, a conversation and a cutscene will play. |   |  
30703 : Crash Course - Explore the temple's depths | 30702 | Leave the domain with /teleport 2157.322 235.09303 -1641.8893 3 |   |  
30715 : Crash Course - Talk to Kaeya | 30703 | If for some reason the quest is not completed after the TP, use /quest finish 30704 |   |  
30713 : Crash Course - Kaeya cutscene | 30715 |   |   |  
30704 : Crash Course - Leave Domain | 30713 |   | 20 Primo, 1550 CExp, 275 AExp, 3000 Mora, 3 FineEnOre, 1 Traveler's Handy Sword, Kaeya lv1 c0 |  
  |   |   |   |  
Sparks Amongst the Pages (Teyvat Archon Quest Prologue: Act 1 - 9.3) |   | Get close to the domain and use /quest finish 30800 |   | After talking to Lisa inside the domain, the game should add Lisa as a temporary character. Currently not possible in Grasscutter.
30800 : Sparks Amongst the Pages - Meet Lisa at the temple | 35802 | /quest finish 30801 |   | Progressing through the Electro Totem door is impossible without Lisa, 2 options:- Move forward with /teleport 406.40826 -22.08467 84.990875 to move forward- Give yourself Lisa early with /give 10000006 lv1 c0.
30801 : Sparks Amongst the Pages - Talk to Lisa | 30800 | Use /dungeon 1003 to teleport inside the domain. Then use /quest finish 30802 if it didn't auto complete |   | After fighting the hilichurls and the Hydro Slime, there should be a trigger that opens the door and spawns the moving platforms. This doesn't work so just /teleport 532.80914 -7.784603 198.70395 20011 or /quest finish 30803
30802 : Sparks Amongst the Pages - Enter the temple | 30801 | Walk forward and talk with Lisa. Continue through the domain normally. |   |  
30810 : Sparks Amongst the Pages - Talk to Lisa | 30802 | Take the windcurrent, approach the door and use /teleport 466.69324 -21.388327 68.558395 20011 |   |  
30807 : Sparks Amongst the Pages - [CHS] - (test)到教学点1#QUEST_HIDDEN | 30802 | Continue forward. 3 options when reaching the Electro Totem:- Move forward with /teleport 406.40826 -22.08467 84.990875 to move forward- Give yourself Lisa early with /give 10000006 lv1 c0.- Finish domain with /quest finish 30803 |   |  
30808 : Sparks Amongst the Pages - [CHS] - (test)到教学点2#QUEST_HIDDEN | 30802 | Fight the Hydro Slime and other and then choose:- Move forward with /teleport 532.80914 -7.784603 198.70395 20011- Finish domain with /quest finish 30803 |   |  
30809 : Sparks Amongst the Pages - [CHS] - (test)到教学点3#QUEST_HIDDEN | 30802 | If you continued, walk forward to the Dragons Breath and detroy it then use /quest finish 30803 |   |  
30812 : Sparks Amongst the Pages - [CHS] - (test)到教学点#QUEST_HIDDEN | 30802 | Leave the domain with /teleport 1660.5924 258.20935 -1431.3524 3 and then use /quest finish 30804 |   |  
30811 : Sparks Amongst the Pages - [CHS] - (test)地城失败#QUEST_HIDDEN (Seems to be in case the dungeon is failed) | 30802 |   |   |  
30803 : Sparks Amongst the Pages - Explore the temple's depths | 30802 |   |   |  
30814 : Sparks Amongst the Pages - Talk to Lisa | 30803 |   |   |  
30804 : Sparks Amongst the Pages - Leave Domain | 30803 |   | 20 Primo, 1550 CExp, 275 AExp, 3000 Mora, 3 FineEnOre, 1 Otherworldly Story, Lisa lv1 c0 |  