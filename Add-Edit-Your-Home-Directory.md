# Add/Edit Your Home Directory

#### Changing Permissions

In order for others to be able to take your data, you need to change your permissions for your home directory.

To do this enter the following commands

```bash
#This will take you to the directory outside of your home directory. 
#You need to be here to change the permissions of your home directory
cd home/
#This will set your permissions so that others can copy files from your home directory
chmod 750 [your username]
```

#### Copy ne2mass.pro and idl_startup.pro to Your Home Directory

In order to actually run the GCS measurement program you will need two .pro files. To copy these files into your home directory type the following commands while logged into uhurub.

```bash
cp /home/kgootkin/ne2mass.pro ~/
cp /home/kgootkin/idl_startup.pro ~/
```

#### Edit Your .cshrc File

You will need to edit the .cshrc file in your home directory. To do so type the following command while logged into uhurub.

```bash 
emacs ~/.cshrc
```

Once in your .cshrc file add the following lines

```bash
setenv SECCHI_LZ /service/stereo2/stereo/ins_data/secchi
setenv SECCHI_BKG /service/stereo2/stereo/backgrounds
 
source /usr/local/ssw/gen/setup/setup.ssw
```

Next, open your .bashrc file using the following command

```bash
emacs ~/.bashrc
```

and make sure that the following line is included

```bash
export NRL_LIB=$SSW'/soho/lasco'
```
