Welcome to the SAP_Basis Wiki!


- Download Terraform, https://www.terraform.io/downloads.html
- Anlage des Arbeitsverzeichnis
-- Teraform ließt alle Dateien des terraform.exe - Verzeichnis welche mit der Endung *.tf versehen sind. 
1. Exe im Verzeichnis ablegen
2. Systemumgebugsvariablen setzten



Beispiel-MiniExample "Main.tf"
# Provider
provider "oci" {
access_key = ""
secret_key = ""
region = "us-west-1"
}

Output nach initialisierung
![](C:\Users\Schedor\Documents\Terraform.png)


- Installation Terraform
- Github Ablagestruktur
...
