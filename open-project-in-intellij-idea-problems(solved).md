1- when u open project in inteliij idea
   file -> new -> project from version control -> github
   paste github url in the prompt apear

2- run the file CommandLineRunner.java and edit the config file. then in configuration tab in place of Program
   Arguments: type any argument u want to pass to the program. for ex:
   --account +989028670773 --debug --no-media
   or
   -l
   or
   --login
3. if u get below error: 
`
16:00:46 DEBUG Utils.getNewestVersion             : Requesting current release info from https://api.github.com/repos/fabianonline/telegram_backup/releases
16:00:48 DEBUG Utils.getNewestVersion             : Found current release version 1.0.6
Exception in thread "main" java.lang.ExceptionInInitializerError
	at de.fabianonline.telegram_backup.Utils.getNewestVersion(Utils.java:93)
	at de.fabianonline.telegram_backup.CommandLineRunner.main(CommandLineRunner.java:63)
Caused by: java.lang.NullPointerException
	at java.util.Properties$LineReader.readLine(Properties.java:434)
	at java.util.Properties.load0(Properties.java:353)
	at java.util.Properties.load(Properties.java:341)
	at de.fabianonline.telegram_backup.Config.<clinit>(Config.java:52)
	... 2 more

Process finished with exit code 1

`

then 
u must fine `build.properties` in the project folder and copy it to the folder `out/production/resources/build.properties`


