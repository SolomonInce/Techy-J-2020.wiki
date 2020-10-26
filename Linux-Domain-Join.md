# Joining Linux to a Domain
This was rather easy, all you have to do is install realmd with the following command.  
  
sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd  
  
From there, once everything is installed, you want to run this command.  
  
realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local
  
Once these commands are ran, you can join using this command.  
  
ssh domain-user@yourdomain.local@linux-domain-computer