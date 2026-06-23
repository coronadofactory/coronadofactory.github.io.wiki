# Unix
 
Espacio en disco
        
       find / -xdev -type f -size +100M -exec ls -lh {} \; 2>/dev/null



Restore files

       mkdir /backups/restore
       cd /backups/restore
       tar -tzf nombre-del-fichero.gz | grep algo-que-buscar
       tar -xvzf nombre-del-fichero.gz path-que-nos-aparece-en-la-busqueda-anterior-que-queremos-recuperar-agregando-/

Clean file


      truncate -s 0 /logs/file.log

To search big files

	find . -type f -size +100M

Size dir

	du -s `directory`

Size dir (dir by dir)

	du -h `directory`

To edit crontab

	   crontab -e

To find chains

	   find . -name "*.js" -print | xargs grep "connector"
	   
	   
To grep with lines

		grep -n champions catalina.out | grep MyTeam | awk -F: '{print $1}' | head -n 15
		cat catalina.out | sed -n '58234,60000p' | more
		
To chain sudoers

		visudo
		
Tail from any line

		
		tail -n +70000

Create classpath with awk

	ls -g | awk '{ printf "cp=$cp:$wl%10s \n", $8}

Create users

	sudo adduser newuser
	
SFTP Jaula

[Restrict SFTP users to home folder](https://bensmann.no/restrict-sftp-users-to-home-folder/)


Restart 

	sudo shutdown -r now
	
	
DMG

	hdiutil create file.dmg -encryption -volname "vol" -size 50M -fs JHFS+
	
	
Create temp file

	echo "backup.$(date +%Y%m%d.%H%M)"


Copier multilanguage

	for doc1 in *-en*; do
	for lang in es pt fr; do
	doc2=`echo $doc1 | sed 's/-en.html//'`
	doc3="$doc2-$lang.html"
	if ! [ -s $doc3 ]
	 then echo "cp $doc1 $doc3"
	fi
	done
	done
	
	
Replace

	find . -name "*.html"  -exec sed -i 's/"\/find/"replace/g' {} \;


Library
* [Awk by example, Part 1](http://www.ibm.com/developerworks/linux/library/l-awk1)
* [Script to stop process](http://oracleflash.com/20/How-to-kill-all-processes-with-one-command-in-Linux.html)
* [Trap Errors, Exit Codes and Line Numbers within a](http://phaq.phunsites.net/2010/11/22/trap-errors-exit-codes-and-line-numbers-within-a-bash-script/)

