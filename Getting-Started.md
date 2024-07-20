## Requirements
* Windows 10/11
* 1920x1080 Screen Resolution
* Roblox client on fullscreen
* Large GUI in SCR
* SCR in English language

## Installing ATOmatic
1. Navigate to https://python.org/downloads and click `Download Python 3.12.4`
2. Open the downloaded file
3. Check `Add Python 3.12 to PATH`
4. Click `Install Now`
5. Navigate to https://github.com/SCR-ATOmatic/ATOmatic-Installer/releases
6. Scroll down a little bit
7. Under `Assets` click `Installer.py`
8. Place the file in a dedicated directory
9. Run the Installer _Installer.py_ and follow the instrucions*
10. After the installer finished, create a new folder called **`Tesseract-OCR`** in the new directory

### Tesseract
11. Navigate to https://github.com/UB-Mannheim/tesseract/releases/latest
12. Download the setup file
12. Go through the installer as instructed, but change the `Destination Folder` to the folder you created in step 10 (mine is `Desktop > SCR-ATOmatic > ATOmatic > Tesseract`)

### Python Modules/Libraries
13. Hit `Win + R`
14. Type `cmd` in there and hit OK
15. Paste the following into the command prompt
```
pip install -r https://raw.githubusercontent.com/SCR-ATOmatic/ATOmatic-Installer/main/requirements.txt
```
_The command installs required modules for ATOmatic to work._
16. After the installing progress finishes, close the command prompt

## Updating ATOmatic
### Updating from any version
1. Go to the dedicated SCR-ATOmatic directory
2. Run _Updater.py_*

## Opening & Closing ATOmatic
### Opening ATOmatic
1. Open the ATOmatic folder inside the dedicated SCR-ATOmatic directory
2. Run _main.py_*

### Closing ATOmatic
To shutdown ATOmatic, you just close the window that popped up when you started ATOmatic.

## Uninstalling ATOmatic
Go to "Apps & features" by searching it in Windows
Search for "Python" and uninstall it by clicking on it and clicking on the uninstall button
Search for "Tesseract" and uninstall it by clicking on it and clicking on the uninstall button
Delete the dedicated SCR-ATOmatic folder
***
## Extras
### Executing Alternatives
*You can run it by double clicking it or running it through the command:
```
python FILE_NAME.py
```
_Keep in mind to open the command prompt in the directory where your file is located to run_
### Can't find the 1920 x 1080 res?
To change the resolution of your screen or add more variations, you can use the Custom Resolution Utility ([CRU](https://www.monitortests.com/forum/Thread-Custom-Resolution-Utility-CRU)) by ToastyX
> [!IMPORTANT]
> I will not provide support if you want to use the CRU, the internet exists for some reason