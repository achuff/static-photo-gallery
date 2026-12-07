# static-photo-gallery
This self-contained Python 3 script scans any folder on macOS for photos and videos and generates a modern, responsive index.html photo album with a dark-mode grid, filter tabs, and a full-screen lightbox. It requires no third-party libraries.


How to Use It
Run inside any folder: cd into a folder in Terminal and run the script with no arguments:
Bash
cd ~/Pictures/Trips
python3 ~/make_gallery.py
Run against a specific folder: Pass the path as before:
Bash
python3 ~/make_gallery.py ~/Pictures/Trips
Optional macOS shortcut: Make it runnable from anywhere as a simple make-gallery command:
Bash
chmod +x ~/make_gallery.py
sudo ln -s ~/make_gallery.py /usr/local/bin/make-gallery
Then you can cd into any folder and just type make-gallery.
