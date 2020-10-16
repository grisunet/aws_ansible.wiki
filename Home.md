## Einrichtung AWS Cloud Schulungsumgebung

Alle beschriebenen Schritte mit dem user, der für ansible verwendet werden soll, ausführen. 

1. * Einrichten AWS-Cli
   *   Installation:   apt install awscli
2. * Konfiguration AWS-Cli
   *   mkdir .aws
   *   cd .aws
   *   vi credentials              
   * 	[default]
   *   	`aws_access_key_id=<access key id>`*
   *    `aws_secret_access_key=<access key secret>`
1. * 	vi config
1. * 	[default]
1. * 	region = eu-central-1
1. * 	output = yaml
