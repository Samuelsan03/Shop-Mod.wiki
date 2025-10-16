Let’s say you want to add a new item, like a Musket. To do this, the mod must be extracted into a folder. Once it’s unpacked, open that folder and go to the Assets directory. Inside, look for a file named Financial.xml—that’s where you’ll need to edit the shop settings. You can open it using a text editor like QuickEdit on mobile, or Notepad, Notepad++, Visual Studio Code, or Visual Studio 2022 on PC.
Follow the steps in these screenshots:
First the mod must already be unzipped into a folder.

<img width="212" height="58" alt="image" src="https://github.com/user-attachments/assets/3da576c1-9cc5-449e-bbc4-9f9ef0f255d1" />

Second, go in there and see where the Assets folder is.

<img width="378" height="121" alt="image" src="https://github.com/user-attachments/assets/aef2280f-d578-4243-9010-cbf9071b1d32" />

Third, go to the Financial.xml file, there you must modify it to add the new item you want.


Now that everything is ready with the format editor like notepad++ or vs code or visual studio 2022 and that's it, all that's left is to go in and edit it and start the process.

<img width="747" height="663" alt="image" src="https://github.com/user-attachments/assets/f350d1a3-8c12-4261-80ae-9163c0f6d2bf" />


Once you're inside, just copy the following section:

`<Items Name="name of the item or block you want to add" ShopLevel="any level" Money="amount of money to set" ReturnMoney="amount refunded when sold" />`

This serves as a template to help guide you.

<img width="789" height="666" alt="image" src="https://github.com/user-attachments/assets/3e4fda40-2d2a-4957-a264-94d9a54b464c" />

Next, scroll down and choose a spot to insert the new item you want to add. In my case, I placed it just below the section labeled "ExperienceBlock".

<img width="1174" height="487" alt="image" src="https://github.com/user-attachments/assets/1ede4d1a-2ef2-42fd-a4b7-ce0b0c2308ec" />

Once you've pasted the template, simply change the values to match the item or block you want to add. Adjust the name, shop level, price, and return value as needed.

It would look like this

<img width="675" height="477" alt="image" src="https://github.com/user-attachments/assets/3a262052-3b82-4c07-be8d-90eca9d7c9c3" />

Important note: Before placing your favorite items, it depends on some of them. If you will put some weapons like the Musket, Crossbow, Bow and others. Remember to put the "Block" at the end of the item because if you only put their name, it will not appear. It is better to place it that way and with other items too, although it depends on their ID.

Now simply save the change. If you're on a PC, press Ctrl + S and that's it. On mobile, just hit the save button and you're done. All that's left is to test whether it works or not, and that's it.

This is the final result:

![Screenshot_20251016_165256_com_candy_survivalcraftAPI1_5_MainActivity_edit_215127535551975](https://github.com/user-attachments/assets/705f030e-900c-42ea-9d38-150f129a7140)

Now, if you want to add items from other mods, just follow the same process: extract the mod into a folder, then look for the .csv file that lists the items and their names. In that file, go to the Class Name section this is where the item identifiers are listed. For example, I’ll use the Guns Mod as shown in the following screenshot. (You can open the file with Excel by default, or use Visual Studio Code if the Mandarin characters appear corrupted.)

<img width="379" height="178" alt="image" src="https://github.com/user-attachments/assets/4c506be7-bfbe-4c96-a84b-e5a556decad8" />

----

<img width="88" height="417" alt="image" src="https://github.com/user-attachments/assets/37b342b8-15fe-4a06-8d24-5717769fd763" />

Now, just copy that item name into the appropriate category and repeat the same process.

<img width="672" height="368" alt="image" src="https://github.com/user-attachments/assets/de954fe5-fbc0-4bed-bb7c-cc1854285e39" />

After that, just save the file and test it to see if it works. Keep in mind that not all items are listed in .csv files—some mods may include them in a .dll or other types of files. That’s why I recommend exploring the mod’s structure on your own to locate where those items are defined. Now go ahead and try out your custom Shop Mod!