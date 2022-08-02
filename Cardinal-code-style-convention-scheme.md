**General information:**
Main idea of our code style is to make is **as readable as possible**. To achieve this goal we are **separating code into logic blocks**. Block separators for classes is **access modifiers** as for functions and methods is **empty line** .

Some blocks can share same functionality and must be wrapped into **block collection**. To define it we use **#pragma region**.
Each region must be separated be empty line.

**Combination of block openings doesn't need to be separated.**

**Object description:**
- All objects is considered as blocks and must have empty line between them.
- All **public** class, structure, enum, etc. **must be commented**(Except testing subsystem objects).

**Class:**
- If there is too many inheritance objects you need to write every one of them in new line.
- Each block is defined by **access modifier** or/and **#pragma region**(block openings). 
- Before next block opening empty line **must** be entered.
- Each method inside block must be separated by **one empty line from another**. 
- First method **must not** have to be separated from block opening. 
- Every **method or property** inside public block **must be commented**.
- Friend classes declaration **doesn't** have to be separated one from another but it can have some separation if it **can improve readability**.
- At class ending and beginning empty line **must not** be present.

**Some examples:**

Inheritance:
![image-81bb7a11-9a30-43cf-b725-08c2ce7d5ba0](https://user-images.githubusercontent.com/33624022/182361619-0fe11c1a-c068-4ff2-ae0e-1c2df3730a2f.png)

Access modifier blocks scheme:
![image-daf0a8cc-f1a6-445d-95d8-e04a053f88bc](https://user-images.githubusercontent.com/33624022/182361781-fbd3b497-66e0-4659-958b-102dbcabdac8.png)

Public block internal scheme example:
![image-f87f9a68-1781-416d-b861-4814d52270c5](https://user-images.githubusercontent.com/33624022/182361859-be758910-e9ae-444c-81ae-b96a1486598d.png)

Friend classes layout example:
![image-77e52d5d-4b5d-474a-8381-38f6881f644d](https://user-images.githubusercontent.com/33624022/182361938-6c5b0a33-624b-4c88-9e70-99cace7f980c.png)

Block openings combination and separations scheme
![image-be694bfe-89d1-47ee-a6d2-8658ba4634de](https://user-images.githubusercontent.com/33624022/182362168-5961553c-126c-47ef-9b97-c5a1d3a330f2.png)

**Structures:**
Our programming logic defines two types of structures: public and internal. They have different description styles.

**Internal structures:**
- Comments **not required**.
- Variables are **not separated** by empty line.

**Public structures:**
- Structure and all properties **must be** commented.
- Empty line after **each** property.
- **No empty line** at end of structure.

**Some examples:**
Public structure:
![image](https://user-images.githubusercontent.com/33624022/182376250-daf76324-6a00-4be6-81bb-fffdac92f4e8.png)

Internal structure:
![image](https://user-images.githubusercontent.com/33624022/182376405-55eb4e07-1388-45aa-8b4c-5b5f382567f5.png)

**Enum:**
- Enum must be commented.
- All possible enum states **must be** commented.
- Empty line after **each** state.
- **No empty line** at end.

**Example:**
![image](https://user-images.githubusercontent.com/33624022/182377883-34afab19-0ee8-4d60-a75a-6ff7de7ea77a.png)

**Service variables:**
In some cases you need to include a special "service variables" to your objects (Most common case is inheritance from IDisposable). This variables have unique style, which ignores style of object where it's located. You can find this styles [here](https://github.com/oratu0908/Cardinal/wiki/Service-variables-code-style)