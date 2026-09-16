Step 1: Install the Brazilian Portuguese Language Pack

Fedora splits languages into individual packages. Tell the system to download the pt_BR definitions:

bash

sudo dnf install glibc-langpack-pt

Use code with caution.

Step 2: Inject the Variable Into the systemd User Environment

GNOME ignores standard shell exports for LC_CTYPE upon graphical login. Force it into the systemd user manager so every application inherits the rule:

bash

echo "ManagerEnvironment=LC_CTYPE=pt_BR.UTF-8" >> ~/.config/systemd/user.conf

Use code with caution.

Step 3: Configure GNOME’s Local Desktop Locale Profile

Ensure GNOME’s local configuration explicitly recognizes the character rule alongside your primary English display settings:

bash

nano ~/.config/locale.conf

Paste these exact lines into the file, then save (Ctrl + O, Enter) and exit (Ctrl + X):

text

LANG=en_US.UTF-8
LC_CTYPE=pt_BR.UTF-8

Step 4: Inject Directly into the Live Session (Optional Fix)

If you want to apply the rule to your active graphical environment without waiting for a machine power cycle:

bash

systemctl --user set-environment LC_CTYPE=pt_BR.UTF-8
