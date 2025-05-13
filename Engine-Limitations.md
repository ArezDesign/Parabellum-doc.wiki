### 3D Models Tris Count:

Model compiler starts splitting SMDs into smaller parts at **32k tris**. If model can be split into solid parts, it will be, if it cannot, it will randomly select triangles to split.

MDL stops compiling and starts crashing somewhere between **380k** and **570k triangles**.