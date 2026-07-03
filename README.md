**Step 1**: open the National Weather Service (NWS) Radar. In the top left hamburger menu, enable dark canvas basemap and disable labels.

https://radar.weather.gov/

<img width="600" height="645" alt="image" src="https://github.com/user-attachments/assets/446ad702-0894-4f96-b5f8-af9ffa5be358" />

-----

**Step 2**: locate a weather pattern that looks interesting and take a screenshot.

<img width="1893" height="1203" alt="image" src="https://github.com/user-attachments/assets/773ef1c7-08ae-4846-9251-5851e12486b8" />

-----

**Step 3**: open the screenshot in GIMP. In **Image > Mode > Indexed...** set the color count ('Maximum number of colors') to a desired number. 16-28 is a good range. The higher your color count, the smoother height transitions in the final map will be. This example uses 16.

If your screenshot has any UI elements from the radar, it's best to paint over them with the background gray (use the color picker) before this step. 

<img width="1883" height="1191" alt="image" src="https://github.com/user-attachments/assets/0eb8a298-9319-42cb-9f39-2bf2ce2c931a" />

-----

**Step 4**: set the image mode back to RGB. In **Layer > Transparency > Color to Alpha** disable Preview. Pick the dominant background color, then enable Preview again. Turn the Opacity threshold to 0 and increase the Transparency threshold until background elements (water, roads, state lines) disappear but the heightmap colors are not affected. Usually this happens at around 0.075 to 0.130.

<img width="1885" height="1195" alt="image" src="https://github.com/user-attachments/assets/c2fb1a80-68b3-47ce-979c-aaac828a9a4a" />

-----

**Step 5**: create a new background layer and paint it completely black (#000000). This will be the lowest part of your heightmap.

<img width="1883" height="1193" alt="image" src="https://github.com/user-attachments/assets/c42c28dc-78c3-47cc-afca-4860b97e2601" />

-----

**Step 6**: select your foreground layer. In **Colors > Map > Color Exchange...** use the dropper to select the color you're changing ('From color'). This will be the lowest part of your landmass. Change it ('To color') to a shade slightly above black. The goal here is to create steps from complete black (lowest) to complete white) highest.

<img width="1883" height="1194" alt="image" src="https://github.com/user-attachments/assets/044f1d61-5d10-4584-b3d1-33044158d0dc" />

-----

**Step 7**: press Ctrl + Shift + F to reopen the Color Exchange tool and select the next lowest color. Set it to a shade slightly lighter than the previous one.

<img width="1881" height="1191" alt="image" src="https://github.com/user-attachments/assets/515ccff0-f473-4077-8e11-4ba7f687e3a2" />

-----

**Step 8**: do this for every height level, making sure that the highest is pure white (#ffffff). The resulting image should be completely monochrome. You may move or stretch the landmasses around if you like.

<img width="1885" height="1193" alt="image" src="https://github.com/user-attachments/assets/04f84b3c-1b2a-4d61-86ad-f6157c074f57" />

-----

**Step 9**: for best results, crop the image to a 16:9 aspect ratio. Use the **Rectangle Select Tool** and check Fixed Aspect ratio in the tool options. Then go to **Image > Crop to Selection**.

<img width="2198" height="1249" alt="image" src="https://github.com/user-attachments/assets/0515b160-9d07-416a-9095-55abc1d623ea" />

-----

**Step 10**: in **File > Export As...** save the heightmap image to a convenient location like the Desktop.

-----

**Step 11**: open Azgaar's Fantasy Map Generator. In Options, select your desired points count and generate a new map. This example will use 60K. Then go to Tools > Heightmap > Erase > Image Converter and select your new monochrome heightmap.

<img width="2557" height="1261" alt="image" src="https://github.com/user-attachments/assets/54fd2e85-33ec-4e13-88f1-9a6b07ab268c" />

-----

**Step 12**: in the Image Converter window, select the second option from the top left ('Auto-assign colors based on luminosity')

<img width="2558" height="1269" alt="image" src="https://github.com/user-attachments/assets/75705f49-03f7-499c-8a1f-75d115fb7686" />

-----

**Step 13**: make sure all intended terrain is above water (height level 20). Adjust as necessary by selecting a color and then a height on the scale above.

<img width="2554" height="1270" alt="image" src="https://github.com/user-attachments/assets/63cbc3c9-6d7d-476f-aafe-74fb8a4a32aa" />

-----

**Step 14**: complete the conversation and exit the heightmap customization. Enjoy your new map.

<img width="2560" height="1271" alt="Nanavala 2026-07-04-00-59" src="https://github.com/user-attachments/assets/3a0b165b-e8a2-420e-9d0d-3ccb3082b15e" />
