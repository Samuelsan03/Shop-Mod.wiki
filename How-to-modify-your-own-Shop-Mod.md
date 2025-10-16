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

<img width="755" height="664" alt="image" src="https://github.com/user-attachments/assets/053a45fc-1d6f-4036-be48-dcdd7ef13695" />


