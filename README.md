<img width="1122" height="628" alt="2026-12-25_20-30" src="https://github.com/user-attachments/assets/54035b3b-1837-45f3-a9da-c7733e839ed8" /># BEETLE

<img width="1920" height="1158" alt="yolo" src="https://github.com/user-attachments/assets/3b60820a-0c87-4f06-b2d5-945ee67473ea" />

**A CNN architecture model designed for unpaved road segmentation tasks.**

This model uses segmentation to identify unpaved roads, making it useful for robotics rover projects.

However, this model requires a well-lit environment for accurate segmentation. It performs poorly in low-light conditions and on volcanic-red unpaved roads.

- The model was trained using the YOLO framework from Ultralytics, and Roboflow was used for annotation.
- You can use this model and incorporate it into your robot. **The model is exported in ONNX format and is available on the Releases page.**

**Here is an example:**

<img width="1026" height="632" alt="2026-12-25_20-30_1" src="https://github.com/user-attachments/assets/0006c4dd-fdd3-4f44-9d4a-20004d9d9f1f" />


<img width="1952" height="1184" alt="2026-12-13_17-07" src="https://github.com/user-attachments/assets/1abf59dc-36ea-49af-b7f7-e2866addd964" />

*And so on.*

***However, fine-tuning is recommended for use in a wider range of environments.***

The model was trained on **one class**, with the following YOLO class ID and name:

- Class ID: `0`
- Class name: `unpaved_road`

The model requires the following types of pixel values for high accuracy:

<img width="666" height="232" alt="2026-12-13_17-19" src="https://github.com/user-attachments/assets/5aa9bcbb-9553-4a72-94fd-7545fb9ed737" />


And:

<img width="356" height="222" alt="2026-12-13_17-17" src="https://github.com/user-attachments/assets/45ae5bf8-195d-41fa-ab9c-be6fa9b04597" />

though you should fine-tune for a broader use

These correspond to light-reddish unpaved roads.
