# 1. Find command in history
Instead of spamming the up arrow key to find a command that was run moments ago, press `Ctrl` + `R`.
The terminal prompt switches to `reverse-i-search`.
Then, we can type a piece of the desired command like `git` and the most recent match appears instantly.
To jump in an older match, we should press `Ctrl` + `R` again.
To run it, press `Enter`.
To put it in the terminal, press the right arrow key.
This replaces commands like:
```bash
history | grep "git" | tail -n 10
```




# 2. Forgot `sudo`
If we typed a command like `cat /etc/shadow` that requires root privileges, but we forgot `sudo`, we can run:
```bash
sudo !!
```
The `!!` replaces the last typed command.




# 3. Arguments of last command
If we typed:
```bash
ls /var/log/nginx/
```
and then we want to type:
```bash
cd /var/log/nginx
```
we can instead type `cd` and then press `Alt` + `.`, since this combo brings the last argument that was used in this terminal.




# 4. Jump quickly in the start of a big command
Instead of spamming the left arrow key to move in the start of a big command, just press `Ctrl` + `A`.
To quickly jump in the end again, press `Ctrl` + `E`.
To delete a single word, click `Ctrl` + `W`.




# 5. Extend `sudo` with `tee`
Instead of appending some lines in a file that is owned by root like:
```bash
sudo echo "10.0.0.5 db" >> /etc/hosts
```
that would give a `Permission denied` error, run:
```bash
echo "10.0.0.5 db" | sudo tee -a /etc/hosts
```




# 6. Ranges
If we want to create test files with odd numbers prefix, run:
```bash
touch file{1..100..2}.txt
```
**Output:**
```
file1.txt  file3.txt  ...  file97.txt  file99.txt
```




# 7. Braces and asterisk
To clear out all image files from downloads, run:
```bash
cd ~/Downloads
rm *.{png,jpg,svg}
```




# 8. Background tasks
Run a *live* command:
```bash
tail -f /var/log/syslog
```
Press `Ctrl` + `Z` to pause the program **without stopping the process though.**
This gives us the terminal back for typing new command. Suppose that we run some `cd` or `ls` commands, and now we want to see what is happening with the live process.
Bring back (foreground) the paused/background program, by running:
```bash
fg
```
If we have paused several programs, we can view them with:
```bash
jobs
```
If we are in a terminal in which we paused a program and type `exit` to log out from the terminal, Bash warns us with the message `There are stopped jobs.` and does not let us log out.