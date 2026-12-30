<h1> SQ1: The Unwinnable Game </h1>

Welcome to the side quests of the AoC. <br>
This is the first side quest with the rating easy, lets get it. <br>

After spawning the machines , i usually open terminal and firefox.<br>
Start a NMAP scan in the terminal and just plug the IP on firefox to see if the web is available on default ports.<br>

    nmap -sCV -T5 <IP> 

After the scan we get the response , port 31337 hosting http. <br>
Lets go after it.<br>

<h2> First Win</h2>

So we need to beat the game , so finding a way to post a score!<br>
Open the game, go to **DevTools**.<br>
The firefox browser **Debugger** section holds the *JS files* from the client side perspective. Lets take a look. <br>

<img src="JSfilles.png"/>

**Et Voila!** <br>
There is a secret there which we note for later and look at the code. <br>

<img src="SubmitFunction.png" /><br>

Well here we have how to post a costum made score.<br>
Open the **Console** part of the **DevTools** , paste the like where it computes the hash and write a *console.log(sig)* under it to compute the hash. Or some online JS compiler.<br>

Now we substitute the user input score with a number , i pick 100. So the like goes like : <br>

      const sig = hmacSha256Hex(SCORE_SECRET, String(100));
      console.log(sig)

This will work only on the *Console* of the browser as the *Secret key* is declared there. For online compiler just create a var with the same string as the secret. 

Now we open **BurpSuite , intercep ON , and submit a score.**<br>
The Intercept will get the POST request. Now change the values accordingly:


* score --> 100 
* hash --> < computed hash >

Forward the request and we beat the game.<br>

<h2>Second Win</h2>

Now we get the vault. <br>
We have the flag there and we can search for files<br> 
I tried whta the example says to see how it works. It searches and returns a message of the procedures. <br>

<img src="Thevault.png">

Now i struggled here because thats all u can until i tried to entered a character for piping.<br>
I got a weird message confimring that the input i enter just goes to a terminal. Basically yelling **OS INJECTION**.<br>

So i just piped a command to confim it.  Or just set up a shell<br>

Used the mkfifo to get the reverse shell , bash shells didnt work somehow.<br>

<img src="Reverseshell.png"><br>

Lets upgrade the shell first before moving on.<br>

    python3 -c 'import pty;pty.spawn("/bin/bash")'
        Press : CTRL + Z     ( moving the shell on the backgroud with id 1 )
    stty raw -echo; fg 
    export TERM=xterm 

Now this aint the best upgrade i just care to do the work<br> 
Check this link to learn more for the upgrade.  https://blog.ropnop.com/upgrading-simple-shells-to-fully-interactive-ttys/<br>

Now we can work comfy. <br>
And with a bit of searching around we got the 2nd  flag.<br>

<img src="2ndFlag.png"><br>

<h2>Third Win</h2>

Now i hit the wall. So we do a bit of searching and finding. <br>
Going back , i remember there was a path for a shell script.<br>

<img src="3rdFlag.png"><br>

Found it. Now the 4th. <br>

<h2>Fourth Win</h2>
Well DAYMN.<br>

This was hard. After searching all the way i stayed on **/opt/cypher-stream** and checked those files.<br>
I didnt quite read them , which i recommend doing. because i ended up *cheating* a bit with AI. <br>

I used `cat` for each file and i executed each file.<br>
This `keygen.py` gave a weird looking short line, which ended up being the password for the **operator user**. <br>

As this user u go to home , have a `operator.txt` there with the flag.


<h2>Final Win</h2>

Now honestly my brain died along the way and i used some help.<br>
Here is how it goes tho.<br>

We are operator , we have access to `/maintanance`. We create a shell file that when executed gives us a root bash.<br>

I kinda used this command i got from AI.<br>

```
cat > /home/operator/maintenance/pwn.sh <<'EOF'
#!/bin/bash
cp /bin/bash /tmp/rootbash
chmod u+s /tmp/rootbash
EOF
chmod +x /home/operator/maintenance/pwn.sh
```

From the files we now that a relay-maintanance.py or somethind executes it every 3 seconds or less. <br>

When it executes we go to `/tmp/` and check for our file there.<br>

    cd /tmp/
    rootbash -p 

Now the **-p** is new for me as well , basically its used to keep the priviledges from the SUID bit which is set.<br>
**Running the *rootbash* without the `-p` doesnt work.**


<h1>ET VOILAA!! </h1>