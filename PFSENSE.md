# INSTALL
## Dans system advanced miscallenous
 1. Activer AES-NI
 2. Do not send to netgate
 3. Passer en mode RAM
## Dans system advanced admin access
 1. activer ssh
 2. connexion ssh en admin@ippfsense
 3. ```plaintext
    pkg install qemu-guest-agent
    ```
 4. ```plaintext
    pkg install nano
 5. ```plaintext
    service qemu-guest-agent start
    ```
 6. ```plaintext
    nano /etc/rc.conf.local
    ```