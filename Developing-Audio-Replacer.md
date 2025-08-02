Here's a guide on what you'll need to contribute to Audio Replacer or build the app from its source code:
## Step 1: Download dependencies
### 🪟 Windows
Download and install the following:
1. [Visual Studio 2022](). Select the "Desktop development with C++" workload
2. [Rustup](https://rustup.rs). You will need Visual Studio installed before installing the rust toolchain
3. [NodeJS](https://nodejs.org/en/download/current)
4. [Git for Windows](https://github.com/git-for-windows/git/releases/latest) or [GitHub desktop](https://desktop.github.com/download/)
5. [CMake for Windows](https://cmake.org/download/)
6. [LLVM compiler for Windows](https://github.com/llvm/llvm-project/releases/tag/llvmorg-20.1.8). You may have to scroll a bit to find a binary for Windows

CMake and LLVM are required because of the whisper-rs crate using them exclusively. The Visual studio versions do not appear to work for me either, but if it works for you, you should probably be using that

### 🐧 Linux
First, Install the following packages:

#### Debian-based
```bash
sudo apt install build-essential git cmake rustup llvm clang libwebkit2gtk-4.1-dev curl
```

#### Arch-based
```bash
sudo pacman -S base-devel git cmake rustup llvm clang webkit2gtk-4.1 curl
```

Next, Install NodeJS with nvm (Commands taken from the official [NodeJS website](https://nodejs.org/en/download/current)):
```bash
# Download and install nvm:
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash

# in lieu of restarting the shell
\. "$HOME/.nvm/nvm.sh"

# Download and install NodeJS:
nvm install 24
```

Finally, initialize Rust toolchain:
```sh
rustup default stable # Or run rustup default update if you have the toolchain install and want to update to latest
```
## 📚 Step 2: Clone the repository
Easiest part of this guide
```bash
git clone https://github.com/lemons-studios/audio-replacer.git
```
...Or you can clone the repository from GitHub desktop
## 🚀 Step 3: Run the app

### 💾 Running as dev
Very straightforward:
```bash
npm run tauri dev
```

### 📦 Building a release package
A bit more complicated, here's what you'll have to do:
1. Generate a signing key
2. Change the public key in src-tauri/tauri.conf.json to your public key
3. Save your private key and private key password to your environment variables:

**On Windows:**
1. Open start and search for "edit environment variables" and select "edit environment variables for your account"
2. Add a new variable called **TAURI_SIGNING_PRIVATE_KEY** and set the value to your private key
3. (Optional) Add a new variable called **TAURI_SIGNING_PRIVATE_KEY_PASSWORD** and set the value to the password you chose for your private key. If you choose to omit adding this variable, you will be asked for the private key password each time you build Audio Replacer

**On Linux:**
1. Edit your user shell config file (Typically ``~/.bashrc`` or ``~/.zshrc``) with your text editor of choice
2. At the bottom of the file, add the following line(s):
```bash
export TAURI_SIGNING_PRIVATE_KEY="{Private key}"

# Optional. You will be prompted for your password each time you build if you do not add this variable
export TAURI_SIGNING_PRIVATE_KEY_PASSWORD="{Private key password}"
```
3. Save your configuration and restart your shell

Now, you can finally run the build command:
```bash
npm run tauri build
```