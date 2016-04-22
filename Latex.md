#Para resolver o erro ao abrir  o arquivo em PDF no TeXnicCenter
http://tex.stackexchange.com/questions/250472/texniccenter-adobe-reader-dc

Can be solved by proper setting in TeXnicCenter:

Go to menu: "Build"-> "Define Output Profiles."
choose profile "LateX to PDF".
Switch to "Viewer" tab
Set-up parameters:
"Executable path" should be something like (check, where have you installed Adobe Reader):

    C:\Program Files (x86)\Adobe\Acrobat Reader DC\Reader\AcroRd32.exe
Parameters: "Command", "Server" and "Topic" appears three-times on settings page - be sure to change ALL three appearence correctly.

"Server" parameter should be always:

acroviewR15
"Topic" parameter should be always:

control
"Command" parameter should be twice:

[DocOpen("%bm.pdf")][FileOpen("%bm.pdf")]
Last instance of "Command" parameter (in "close document..." section) should be:

[DocClose("%bm.pdf")]
After setting everything, confirm "Profiles" dialog and it is done.