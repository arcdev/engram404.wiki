originally posted 2016-10-09 at https://engram404.net/how-to-add-users-in-windows-10-home-from-the-command-prompt/

I got really comfortable with creating user accounts in Windows 7 and then came Windows 10 Home.  
There’s a set of dialogs you can go through, but it’s pretty miserable.  
Instead, I came across a StackOverflow [post](https://stackoverflow.com/questions/15167069/powershell-create-local-user-account) on how to do it from the command prompt.

```sh
NET USER username "password" /ADD  
NET LOCALGROUP "group" "username" /ADD  
```

Here’s the actual [MSDN reference](https://technet.microsoft.com/en-us/library/cc771865(v=ws.11).aspx).
