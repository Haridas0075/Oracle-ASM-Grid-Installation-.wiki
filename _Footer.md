![Add  asmdba as secondary group to Oracle user](https://github.com/user-attachments/assets/59ee3e1e-b54b-462d-9b8a-49044373ae81)

Add  asmdba as secondary group to Oracle user 
usermod -a -G asmdba oracle 
Create Grid User 
useradd -u 54331 -g oinstall -G dba,asmdba,asmoper,asmadmin,racdba grid 