# Command Line Interface (CLI)

## Wat is een CLI?

![GUI-vs-CLI_Hero-1600x800-1](https://user-images.githubusercontent.com/56074363/231896786-69a01b4b-ffb8-4b2b-9263-5374e0097257.png)


Een **command line interface (CLI)** is een tekstgebaseerde methode om te communiceren met een computerprogramma of besturingssysteem. Het stelt gebruikers in staat om opdrachten in te voeren om taken of bewerkingen uit te voeren, in plaats van een visueel aantrekkelijke interface te gebruiken zoals een **grafische gebruikersinterface (GUI)**. CLI's zijn vooral populair bij ontwikkelaars en systeembeheerders vanwege hun snelheid en efficiëntie.

Veel mensen associëren de terminal vaak met hackers en vinden het er intimiderend uitzien als ze er voor het eerst mee te maken krijgen. Als je onervaren bent en niet weet welke commando's je moet invoeren. Maar na verloop van tijd valt het eigenlijk best wel mee. Net als bij alle andere dingen, hoe vaker je het doet, hoe makkelijker het wordt en hoe meer je vertrouwd raakt met de verschillende commando's en mogelijkheden.

**Voorbeeld terminal**
<img width="769" alt="Screenshot 2023-04-13 at 21 19 29" src="https://user-images.githubusercontent.com/56074363/231896837-afc4751c-a603-4efc-83e0-5e4ffa783983.png">


### Bekende commando’s

**1. List — ls**
ls shows the files and directories in your current directory.

**2. Change Directory — cd**
**cd** is how you move around.  
**cd ..** will take you to the parent directory.  
**cd Documents** will take you into the **Documents** directory. For this to work, you need to be currently in a location that contains a **Documents** directory.

**3. Move — mv**
**mv** is used to move files from one directory to another.  
**mv file.txt new/file.txt** moves a file from your current directory to the new directory.  
**mv file.txt new.txt** will rename **file.txt** to **new.txt**.

**4. Create — touch**
**touch** is used to create files.  
**touch hello.md** creates a file named **hello.md** in your current directory.

**5. Make Directory — mkdir**
**mkdir** creates a directory.  
**mkdir images** creates a directory named **images** in your current directory.

**6. Remove — rm**
**rm** removes a file.  
**rm -d** removes a directory.  
**rm -rf node_modules** will recursively delete the **node_modules** directory and every file/directory inside of it. Most commands you run in your terminal are harmless. Be careful with this command. Deleted objects aren't stored in Trash, and there's no undo.

**7. Open — open**
**open** will open a file in the using the default program for that file type.  
**open index.html** will launch your default browser with the html page in the location bar.  
**open README.md** will open up your default markdown editor.