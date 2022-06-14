

# Requirements & Installation
<br>

- Webhosting.
- Minimum of PHP 7.
- MySQL database.
- RaceRoom(R3E) Dedicated Server.
<br>

Download the **[latest version](https://github.com)** of RaceRoom Marshal and unpack the .zip on the root of your webserver. ***Or github install sleyar?*** We advice you, to maintain a separate folder structure e.g. `https://yourdomain.com/marshal/`

You can now visit the system e.g. `https://yourdomain.com/marshal/`. If all requirements are met, you will automatically be send to the <i><a href="../blob/main/install.php" title="GitHub">`install.php`</a></i> file. If not, you should be getting a message with the [error](Error-index). Please open an [issue](../issues/new) if the error isn't about the requirements or, if none of this all happens.

For the installation you need to connect with your MySQL database and afterwards with the R3E server. Fill in all the details, the last two fields are your new admin login for marshal. For now these can only be set while installing. If all fields should be good, you can start the install. When successful, go to the index and don't forget to delete the `install.php & .zip` file.

Now the system is up and running. But we haven't checked for a good connection with the R3E server yet. Therefor go visit the <i><a href="../blob/main/systemsettings.php" title="GitHub">`systemsettings.php`</a></i> page (top menu on the right side). Here you can add a R3E server ProcessID, please follow the instructions on how to. When submitting a new process, the connection gets checked. If all is okay, it will show the server name and the current online players. Else you need to double check the reported, [error](Error-index). Cheers and enjoy! You can now explore the [features](https://github.com/) Marshal has to offer you. 
<br><br>


# Features

- [In-game discord report](../). <sup>_[[GitHub]](../blob/main/systemsettings.php)_</sup>
- ~~Automated messages~~.
- ~~Website results integration (CSS customizable?)~~.
<br><br><br>
