# EX No.6.2.DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE
## DATE: 23-11-2026
## NAME: Alan Rodger A
## REFERENCE No.: 26014503
## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## COMMANDS USED:
### Align: 
The Align tool allows you to align, distribute or organize selected elements, annotations, tags and text along the axis you specify. Furthermore, the Arrange feature will automatically neatly place your tags around the current view.
The Align plug-in for Autodesk® Revit® can help to save time while producing complex drawings with large sets of annotation.
Just select a few elements and the Align tool will sort them for you.

### Derive:
Insert design elements such as Components, Bodies, Sketches, Work geometry, Flat patterns or parameters from another design.
The inserted elements update with changes to the original design

### Move: Moves the selected face, body, sketch, or construction geometry a specified distance or angle.
Select the objects to modify then specify the distance or angle. Use set pivot to reposition the manipulator

## PROCEDURE:

### **Step 1: Create a New Design**

• Open Autodesk Fusion 360.

• Click on **File → New Design**.

• Set the units to millimetres (mm).

• Select **Part Design** and convert Design type: **Hybrid**.

### **Step 2: Create the Rectangular Base Component (Chair Seat)**

• Select the **Top View**.

• Click on **Create Sketch**.

• Select the Rectangle tool (**2-Point Rectangle**).

<img width="635" height="248" alt="Screenshot 2026-11-29 193414" src="https://github.com/user-attachments/assets/22c623a8-7df7-4bc6-97b4-1d4ead903648" />

• Draw a rectangle of **49 mm × 47 mm**.

• Click on Finish Sketch.

<img width="270" height="145" alt="Screenshot 2026-11-29 193423" src="https://github.com/user-attachments/assets/209ec685-7f43-4aaf-b6de-6d2431d1b6f3" />

• Select the rectangle profile.

• Click on **Create → Extrude**; Set Distance = **6 mm**, Operation = **New Component**.

<img width="230" height="292" alt="Screenshot 2026-11-29 193433" src="https://github.com/user-attachments/assets/77b126a8-0dab-47ff-9b59-5b373cbd4c0a" />

### **Step 3: Create Front Vertical Legs**

• Select the **Top View**.

• Click on **Create Sketch**.

• Select the Rectangle tool (**2-Point Rectangle**).

• Draw a square of **6 mm × 6 mm**.

<img width="585" height="237" alt="Screenshot 2026-11-29 193444" src="https://github.com/user-attachments/assets/6436adf5-12c2-4316-81aa-24a7f722c1da" />

• Select the rectangle profile.

• Click on **Create → Extrude**; Set Distance = **40 mm**, Operation = **New Component**.

<img width="220" height="281" alt="Screenshot 2026-11-29 193454" src="https://github.com/user-attachments/assets/af7c90df-6695-4877-a54f-12f821e447c7" />

• Select the first leg from the Browser panel.

• Click on **Move/Copy**.

<img width="225" height="230" alt="Screenshot 2026-11-29 193502" src="https://github.com/user-attachments/assets/e90b7273-f4a2-46c3-a5ab-f520d7e5556e" />

• Create a copy of the first leg.

• Position the second leg at the opposite end.

• Check that all legs are vertically aligned.

### **Step 4: Create the Back Legs**

• Click on **Create Sketch** and choose Top View.

• Choose the Rectangle tool.

• Draw a rectangular profile of dimension **46 mm × 6 mm**.

<img width="412" height="162" alt="Screenshot 2026-11-29 193512" src="https://github.com/user-attachments/assets/a3f0688d-ce95-4d38-b6c1-d53be5dc1126" />

• Draw an inclined line from the rear leg towards the upper portion of the backrest at a horizontal distance of **56 mm** and horizontal distance = **9 mm from bottom**.

• Draw an inclined line from the rear leg towards the upper portion of the backrest.

• Click on Finish Sketch.

<img width="270" height="142" alt="Screenshot 2026-11-29 193517" src="https://github.com/user-attachments/assets/1b0d8d35-506d-40fb-af30-489641e9b245" />

• Click on **Create → Extrude**; Set Distance = **6 mm**, Operation = **New Component**.

<img width="233" height="297" alt="Screenshot 2026-11-29 193522" src="https://github.com/user-attachments/assets/25441915-cfb8-45df-b302-0de21f54eda9" />

• Click OK.

• Click **Mirror** or **Copy** command to create the opposite backrest support.

<img width="340" height="201" alt="Screenshot 2026-11-29 193532" src="https://github.com/user-attachments/assets/ed1770a3-7b44-4d90-a50a-53180eb35d2c" />

• Position both supports parallel to each other.

### **Step 5: Create the Horizontal Backrest Bar**

• Click on **Create Sketch** and choose Top View.

• Select the Rectangle tool.

<img width="437" height="176" alt="Screenshot 2026-11-29 193541" src="https://github.com/user-attachments/assets/5f1dd8a7-d7a1-46f2-b741-1a0dab330cc9" />

• Draw a rectangular profile of dimension **6 mm × 4 mm**.

• Click on Finish Sketch.

• Click on **Create → Extrude**; Set Distance = **6 mm**, Operation = **New Component**.

• Click OK.

• Position the bar at the required height.

• Click on **Move/Copy**.

<img width="231" height="230" alt="Screenshot 2026-11-29 193547" src="https://github.com/user-attachments/assets/cf484530-8a39-4cf9-be71-4171d0d02145" />

• Create a copy of the first backrest bar.

• Position the second backrest bar at the opposite end.

### **Step 6: Apply Fillet to the Edges**

• Click on the **Modify** menu.

• Select the **Fillet** command.

• Select the sharp edges of the seat.

• Enter a suitable radius of **2 mm and 3 mm**.

• Apply fillets to the upper corners of the backrest supports.

• Click OK.

### **Step 7: Assemble All the Components**

• Identify all the individual chair components.

• Select the **Joint** command.

• Choose the **Rigid Joint** option.

<img width="295" height="442" alt="Screenshot 2026-11-29 193556" src="https://github.com/user-attachments/assets/a10d1d6b-5332-4ec8-851c-9a0cfd3a406e" />

• Connect the four legs to the horizontal supporting members.

• Attach the seat to the supporting frame.

• Connect the backrest supports to the rear legs.

• Attach both horizontal backrest bars to the backrest supports.

• Check the alignment and positioning of all components.

, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done.

## INPUT: 

![image](https://user-images.githubusercontent.com/113594316/199641859-1ebade5e-7bb4-4047-aa4b-89ae1d934ba0.png)

## OUTPUT:

<img width="881" height="631" alt="Screenshot 2026-11-29 193607" src="https://github.com/user-attachments/assets/7a24f2aa-b789-47c9-9274-fe534fc12931" />

## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
