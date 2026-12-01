# AIM:
To sketch the given drawing with dimensions using fusion 360 tool.

# REQUIREMENTS:
- Autodesk fusion 360
- Windows 10
- 16GB of RAM (integrated graphics recommend 2 GB or more)
- 2.5 Mbps or faster download; 500 Kbps or faster upload

# PROCEDURE:

1. First, click on Document Settings and convert the design from Part Design to Hybrid Design so you can create components.
<img width="376" height="207" alt="Screenshot 2026-11-24 114603" src="https://github.com/user-attachments/assets/135e28bc-1257-4277-86f3-e98d03cb4a7f" />
ㅤㅤㅤㅤㅤㅤㅤㅤㅤㅤㅤㅤㅤㅤㅤㅤㅤㅤㅤㅤㅤ
<img width="316" height="168" alt="Screenshot 2026-11-24 114615" src="https://github.com/user-attachments/assets/d30d9075-80b4-4ecd-8a55-149bbcc722c2" />


2. Create a new sketch on the XY plane, draw an octagonal base with a top horizontal edge of 15.98 mm, bottom horizontal edge of 22.00 mm, left and right vertical edges of 30.30 mm, top slanting edges of 18.85 mm, bottom slanting edges of 20.00 mm, top vertical offset of 14.10 mm, and bottom vertical offset of 17.60 mm. Create six small circles, each with a diameter of 3.00 mm. Position the top two circles 2.75 mm from the vertical centreline and 14.00 mm from the top edge, the middle two circles 7.00 mm from the respective side edges and 10.30 mm from the upper corners, and the bottom two circles 5.00 mm from the bottom edge. Finally, create one large circle with a diameter of 17.00 mm, positioned 13.00 mm from the right vertical edge.
<img width="600" height="721" alt="Screenshot 2026-11-24 132854" src="https://github.com/user-attachments/assets/e6e849f4-fbb3-403d-92bc-986e83c57e56" />

3. Finish the sketch and extrude it by 3 mm. Change the operation to New Component, name the component Base, and apply a red appearance.
<img width="550" height="440" alt="Screenshot 2026-11-24 133014" src="https://github.com/user-attachments/assets/ce5d49a2-6da1-434a-b78b-451c962f4532" />

4. Hide the Base component. Go to Utilities → Add-Ins → Scripts, select Spur Gear, and enter the following dimensions: Gear Module – 1.125 mm, Gear Thickness – 3 mm, Root Fillet Radius – 0.1 mm, and Hole Diameter – 3 mm.
<img width="302" height="150" alt="Screenshot 2026-11-24 133053" src="https://github.com/user-attachments/assets/72ff44e5-9565-4582-a336-9586e6649f17" />
ㅤㅤㅤㅤㅤㅤㅤㅤㅤㅤㅤㅤㅤㅤㅤㅤㅤㅤㅤㅤㅤㅤㅤㅤㅤㅤㅤㅤㅤㅤㅤ
<img width="272" height="291" alt="Screenshot 2026-11-24 133236" src="https://github.com/user-attachments/assets/ef1e1bfb-3b82-4480-b84b-018769081f2c" />


5. Create a new sketch on the spur gear. Draw a centre-to-centre slot with a length of 31 mm and a circle diameter of 8 mm. Also, create a small circle with a diameter of 3 mm at the other end of the slot.
<img width="313" height="488" alt="Screenshot 2026-11-24 133249" src="https://github.com/user-attachments/assets/d3688584-ff34-44d6-83e5-780755e925ab" />

6. Finish the sketch and extrude it by 3 mm. Change the operation to Join.
<img width="262" height="452" alt="Screenshot 2026-11-24 133311" src="https://github.com/user-attachments/assets/2eda7d42-3f6e-498f-a917-554981ba2cbe" />

7. Change the appearance of the spur gear to green. Select the Move/Copy option and rotate the spur gear by 90 degrees so that it lies on the XY plane.
<img width="281" height="225" alt="Screenshot 2026-11-24 142500" src="https://github.com/user-attachments/assets/91de2ebf-aced-4ba2-826f-26cac5f65d70" />

8. Hide the components, create a new sketch, and draw a rod-like structure with an inner diameter of 3 mm, an outer diameter of 7 mm, and a length of 31 mm.
<img width="912" height="307" alt="Screenshot 2026-11-24 133524" src="https://github.com/user-attachments/assets/8f5cf231-b412-44bd-b4e3-a8c8a90f0d11" />

9. Extrude the rod by 3 mm. Change the operation to New Component and apply a blue appearance.
<img width="255" height="173" alt="Screenshot 2026-11-24 142544" src="https://github.com/user-attachments/assets/57ae41d3-d4ec-45be-8309-66cbd46214bf" />

10. Hide the rod component. Create a new sketch and draw a clamp-like structure with suitable dimensions.
<img width="857" height="532" alt="Screenshot 2026-11-24 133938" src="https://github.com/user-attachments/assets/8ae518b6-5b93-410a-a67d-65a3eab24eb1" />

11. Finish the sketch and apply a yellow appearance to the clamp.
<img width="518" height="282" alt="Screenshot 2026-11-24 142708" src="https://github.com/user-attachments/assets/5a110948-0bff-4bf5-b579-f98b7aa935ff" />

12. Copy all the components except the Base by right-clicking each respective component and selecting Copy and Paste to create a second copy of each component.
<img width="702" height="365" alt="Screenshot 2026-11-24 142802" src="https://github.com/user-attachments/assets/8e07cf14-064b-4f9b-88a1-ed5c4c1a1c9d" />

13. Go to Assemble → Joint and join all the components to the Base one by one. Change the joint type to Revolute to allow the components to rotate.
<img width="258" height="456" alt="Screenshot 2026-11-24 115225" src="https://github.com/user-attachments/assets/d4528f0c-50c9-455d-b34a-bbd0d5a2939e" />

# SKETCHES:
<img width="605" height="475" alt="Screenshot 2026-11-24 134637" src="https://github.com/user-attachments/assets/d464f963-b296-48df-8a1c-8ad3929d1998" />

# OUTPUT:
<img width="1088" height="767" alt="Screenshot 2026-11-24 171624" src="https://github.com/user-attachments/assets/b3187a49-9ed7-4743-b470-71c3dea2991c" />

<img width="1147" height="300" alt="Screenshot 2026-11-24 171633" src="https://github.com/user-attachments/assets/54481224-f01e-41f7-906b-edf9d1ba3788" />

# RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done.
