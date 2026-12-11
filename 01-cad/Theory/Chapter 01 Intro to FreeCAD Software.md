## Getting started 

![](<../../attachments/FreeCAD Window.png>)


- Lets get started directly without going into deep theoretical background of CAD.
- The Picture shown above is the interface that opens after the installation process is complete.
- First step is to create a new document ( using `Ctrl` + `N`) and then save the document ( using `Ctrl` + `S` and name it "**firstmodel**" ).
- Next step is to select ***Part Design*** in the dropdown.

![](<../../attachments/Pasted image 20261210201648.png>)

-  Then in the Part Design toolbar select ***New Body*** option

![](<../../attachments/Pasted image 20261210201809.png>)

- This create a Body element in the ***Builder Tree*** as well as new options are visible in the ***task column.*** 

![](<../../attachments/Pasted image 20261210202036.png|300>)     ![](<../../attachments/Pasted image 20261210202050.png|300>)

-  Now click on the ***New sketch*** option under the ***Helper Tools*** section in the Task Column. This creates a Plane System on the screen. Now double-click the XY_Plane to select it as the ***floor*** ( basically the base plane ). This will open a rectangular spreadsheet which can be interpreted as facing the Base Plane from the top.

![](<../../attachments/Pasted image 20261210202856.png|300>)      ![](<../../attachments/Pasted image 20261210203309.png|300>)

-  Now Let's create our first sketch,  A ***Rectangle !*** 
-  Select the rectangle tool and make a random shape, anywhere. ( make sure to press `Esc` Button once after using any sketching tool )

> Note : Whenever we create any shape inside FreeCAD, it is floating unless and until we constrain it using the constraints and remove all its doFs ( explained later )

![](<../../attachments/Pasted image 20261210203901.png>)

- We can see a sketch has been added to the builder tree. Also the Sketch Edit section shows 4 Degrees of freedoms :
	1. The x position 
	2. The y position
	3. The Length 
	4. The width 

- In order to generate the sketch we need to remove all the doFs. First click on the longer edge to select it, and then choose ***Horizontal Dimension*** within the Constraints section ( Later on we will be using Keyboard shortcuts instead of manually finding the constraints. ) and set the value to 100 mm. ( 1 dOF removed, 3 remaining ! )

![](<../../attachments/Pasted image 20261210204412.png>)

-  Now select the shorter edge and press ` I ` to set ***vertical dimension*** constraints and set value to 50 mm.  ( 2 doFs removed, 2 remaining !)

![](<../../attachments/Pasted image 20261210204856.png>)

-  Now want to coincide the Left bottom vertex ( corner ) to the origin, this will impose both the position constraints at once. Select the point ( be carefull ! dont select the line ) and press and hold `Ctrl` and while holding the key click on origin and release and press ` C ` ( or you can search in the constraints section in toolbar )
-  Our sketch turns green !, this means we have successfully removed all the doFs. 

![](<../../attachments/Pasted image 20261210205343.png>)

-  Now click on the green check button to confirm and draw the sketch.
-  Again save using `Ctrl` + ` S ` . This brings us to the end of this section !!