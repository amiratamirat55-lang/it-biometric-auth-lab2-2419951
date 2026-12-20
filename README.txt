Lab 2 starter files - CYSE304 Biometric Authentication
Put this folder in Documents/biometrics_labs/lab2_face and start Jupyter from inside it.

face_data/                           400 photos: P01-P30 (enrolled people), S01-S10 (strangers); 10 photos each
face_tools.py                        helper functions (import face_tools as ft)
haarcascade_frontalface_default.xml  trained face detector (OpenCV)
scene_astronaut.png                  test picture for face detection

Requires: conda env 'biometrics', scikit-learn, opencv-python-headless==4.10.0.84

Credit: the face photos come from the AT&T Laboratories Cambridge (Olivetti Research Laboratory)
database of faces, 1992-1994. Used here for teaching. Please keep this credit.
