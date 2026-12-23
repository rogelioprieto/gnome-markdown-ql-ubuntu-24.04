
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

1\. Install Prerequisites

Install GNOME Sushi, WebKit2GTK (for HTML rendering), and Python's `pip` (on Ubuntu/Debian):
```bash
sudo apt install gnome-sushi libwebkit2gtk-4.1-dev python3-pip
```

### Update install.sh
Open the `install.sh` file and replace `master` by `main` after the line `# Download main files`, in the curl command.

### Create the virtual environment

1. Point the script to a dedicated virtual environment

If your system restricts `pip install --user`, or if `uv` installed the dependencies into a temporary/isolated `.venv` folder, create a permanent virtual environment and update the first line of the script: 

-   **Create a persistent virtual environment and install the packages:**

    ```bash
    python3 -m venv ~/.local/share/sushi-markdown-venv
    ~/.local/share/sushi-markdown-venv/bin/pip install markdown pygments pymdown-extensions commonmark markdown-it-py python-markdown-math
    ```

-   **Update the shebang on line 1 of `sushi-markdown-converter`:** 
    
    ```bash
    sed -i '1s|.*|#!/home/rogelio/.local/share/sushi-markdown-venv/bin/python|' ~/.local/bin/sushi-markdown-converter
    ```
    

-   **Verify the Fix**

    Run the help command again to confirm all modules load cleanly: 
    ```bash
    sushi-markdown-converter --help
    ```





It is **Ubuntu's AppArmor blocking WebKitGTK's Bubblewrap sandbox (`bwrap: setting up uid map: Permission denied`), which crashes `org.gnome.NautilusPreviewer` (`Failed to fully launch dbus-proxy: Child process exited with code 1`)**.⁠GitHub +1 [](https://github.com/DevToys-app/DevToys/issues/1373)


Because you are on Ubuntu (`apt install gnome-sushi libwebkit2gtk-4.1-dev` in the log), Ubuntu's AppArmor policy restricts unprivileged user namespaces for `/usr/bin/bwrap`. When `markdown.js` opens a WebKit2 view, WebKit tries to sandbox the renderer with `bwrap` and immediately crashes. 

Fix: Allow `/usr/bin/bwrap` to create user namespaces in AppArmor

1.  **Create an AppArmor profile for `bwrap`**:
    
    ```bash
    sudo tee /etc/apparmor.d/bwrap << 'EOF'
    abi <abi/4.0>,
    include <tunables/global>
    
    profile bwrap /usr/bin/bwrap flags=(unconfined) {
      userns,
    
      include if exists <local/bwrap>
    }
    EOF
    ```
    
2.  **Reload AppArmor**:
    
    
    
    ```bash
    sudo systemctl reload apparmor
    ```
    
3.  **Restart the Sushi background daemon** so it picks up the change immediately: 

    ```bash
    killall org.gnome.NautilusPreviewer 2>/dev/null || true
    ```
    
    
    ### Optional: Clean Up the Minor `markdown.js` Log Warnings

Your log also shows two harmless warnings from `markdown.js`: 

-   `Failed to detect theme: method Gio.Subprocess.communicate_utf8: At least 2 arguments required, but only 1 passed` (in GJS, `communicate_utf8(null, null)` requires two `null` arguments for stdin and cancellable).
    
-   `WebKit2.Settings.enable-plugins` and `enable-java` are deprecated properties in `libwebkit2gtk-4.1`.
    
    


Lines 1–85 cover the WebKit2 initialization, while **the `communicate_utf8` theme detection call sits further down in `~/.local/share/sushi/viewers/markdown.js`**. However, we can already clean up the deprecated `WebKit2` properties on lines 75–76 and patch `communicate_utf8` in one step. 

1\. Fix `communicate_utf8` and Remove Deprecated Properties

Run this `sed` command to patch both issues automatically in `~/.local/share/sushi/viewers/markdown.js`: 

bash

```
sed -i.bak \
  -e '/settings\.enable_plugins = false;/d' \
  -e '/settings\.enable_java = false;/d' \
  -e 's/communicate_utf8(null)/communicate_utf8(null, null)/g' \
  ~/.local/share/sushi/viewers/markdown.js
```

Use code with caution.

Copy code text to clipboard.

-   **What this changes:**
    -   Creates a backup at `~/.local/share/sushi/viewers/markdown.js.bak`.
    -   Removes `settings.enable_plugins = false;` and `settings.enable_java = false;` (lines 75–76) to eliminate the WebKit2 4.1 deprecation stack traces.
    -   Replaces `communicate_utf8(null)` with `communicate_utf8(null, null)` so GJS receives both required arguments (`stdin_buf` and `cancellable`) and properly detects your system dark/light theme. 

2\. Restart Sushi to Apply Changes

Kill the existing preview daemon so Nautilus reloads the updated JavaScript file: 

bash

```
killall org.gnome.NautilusPreviewer 2>/dev/null || true
```


Sources:\
<https://github.com/noboomu/gnome-markdown-ql>
