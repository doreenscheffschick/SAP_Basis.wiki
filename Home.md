# Welcome to the SAP_Basis Wiki!

- Download Terraform, https://www.terraform.io/downloads.html
- Anlage des Arbeitsverzeichnis,
-- Terraform schließt beim Lesevorgang alle Dateien mit der Endung *.tf des Arbeitsverzeichnisses mitderinnenliegende Terraform.exe ein
1. Terraform.exe und das MiniExample in *.tf Format im Verzeichnis ablegen, 
2. Systemumgebungsvariablen setzten (Name, Arbeitsverzeichnis)
3. Aufruf cmd > Pfad zur terraform.exe aufrufen und nacheinander terraform.exe  + plan, + destroy, + init, + apply  ausführen
4. Meldung nach erfolgreicher Installation > Terraform has been successfully initialized!< (im Arbeitsverzeichnis befinden sich nun folgende Dateien/Verzeichnisse -> .Terraform, Main.tf , Terraform.exe, terrform.tfstate) 

### Beispiel-MiniExample "Main.tf"
***
`#Provider`
`provider "oci" {`
`access_key = ""`
`secret_key = ""`
`region = "us-west-1"`
`}`




