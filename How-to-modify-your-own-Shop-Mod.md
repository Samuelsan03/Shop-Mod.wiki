Let’s say you want to add a new item, like a Musket. To do this, the mod must first be extracted into a folder. Once unpacked, open that folder and navigate to the Assets directory. Inside, locate a file named Financial.xml—this is where you’ll need to edit the shop settings. You can open it with a text editor like QuickEdit on mobile, or Notepad, Notepad++, Visual Studio Code, or Visual Studio 2022 on PC.

Follow these steps as shown in the screenshots below:

First, the mod must already be extracted into a folder.

<img width="212" height="58" alt="image" src="https://github.com/user-attachments/assets/3da576c1-9cc5-449e-bbc4-9f9ef0f255d1" />

Next, open the folder and locate the Assets folder.

<img width="378" height="121" alt="image" src="https://github.com/user-attachments/assets/aef2280f-d578-4243-9010-cbf9071b1d32" />

Then, find the Financial.xml file, where you will modify it to add the new item.

Once everything is set up and you’re using a format editor like Notepad++, Visual Studio Code, or Visual Studio 2022, you’re ready to start editing.

<img width="747" height="663" alt="image" src="https://github.com/user-attachments/assets/f350d1a3-8c12-4261-80ae-9163c0f6d2bf" />

Once inside the Financial.xml file, copy and paste the following section:

`<Items Name="name of the item or block you want to add" ShopLevel="any level" Money="amount of money to set" ReturnMoney="amount refunded when sold" />`

This serves as a template to guide you through the process.

<img width="789" height="666" alt="image" src="https://github.com/user-attachments/assets/3e4fda40-2d2a-4957-a264-94d9a54b464c" />

Next, scroll down and choose a spot to insert the new item. For example, I placed it just below the section labeled ExperienceBlock.

<img width="1174" height="487" alt="image" src="https://github.com/user-attachments/assets/1ede4d1a-2ef2-42fd-a4b7-ce0b0c2308ec" />

Once you've pasted the template, simply replace the values to match the item or block you want to add. Adjust the name, shop level, price, and return value accordingly.

It should now look something like this:

<img width="675" height="477" alt="image" src="https://github.com/user-attachments/assets/3a262052-3b82-4c07-be8d-90eca9d7c9c3" />

Important note: If you're adding certain items, such as weapons like the Musket, Crossbow, or Bow, remember to append the word "Block" to the item name. If you don't, the item may not appear in the shop. It's always best to add it this way, although the naming conventions may vary depending on the item's ID.

After making these changes, simply save the file. If you're on a PC, press Ctrl + S, and on mobile, hit the save button. After that, all that’s left is to test whether it works or not!

The final result should look something like this:

<img width="675" height="477" alt="image" src="https://github.com/user-attachments/assets/705f030e-900c-42ea-9d38-150f129a7140" />

If you want to add items from other mods, follow the same process: extract the mod into a folder, then locate the .csv file that lists the items and their names. Inside this file, look for the Class Name section, where the item identifiers are listed. For example, I’ll use the Guns Mod as shown in the following screenshot. (You can open the file in Excel by default, or use Visual Studio Code if the Mandarin characters appear corrupted.)

<img width="379" height="178" alt="image" src="https://github.com/user-attachments/assets/4c506be7-bfbe-4c96-a84b-e5a556decad8" />

----

<img width="88" height="417" alt="image" src="https://github.com/user-attachments/assets/37b342b8-15fe-4a06-8d24-5717769fd763" />

Now, simply copy the item name and paste it into the appropriate category, then repeat the same process.

<img width="672" height="368" alt="image" src="https://github.com/user-attachments/assets/de954fe5-fbc0-4bed-bb7c-cc1854285e39" />

After that, save the file and test it to see if it works. Keep in mind that not all items are listed in .csv files—some mods may store them in .dll files or other formats. Therefore, I recommend exploring the mod’s structure to locate where those items are defined.

Now go ahead and try out your custom Shop Mod!