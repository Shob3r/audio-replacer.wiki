Here's a guide on what you'll need to contribute to Audio Replacer or build the app from its source code:
## Step 1: Download dependencies

### 🪟 Windows
Download and install the following:
1. [Visual Studio 2026](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community&channel=Stable&version=VS18&source=VSLandingPage&cid=2500&passive=false). Select the "Desktop development with C++" workload
2. [Rustup](https://rustup.rs). You will need Visual Studio installed before installing the rust toolchain
3. [NodeJS](https://nodejs.org/en/download/current)
4. [Git for Windows](https://github.com/git-for-windows/git/releases/latest) or [GitHub desktop](https://desktop.github.com/download/)
5. [CMake for Windows](https://cmake.org/download/)
6. [LLVM compiler for Windows](https://github.com/llvm/llvm-project/releases/latest). You may have to scroll a bit to find a binary for Windows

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
nvm install node
```

Finally, initialize Rust toolchain:
```sh
rustup default stable
```

## 📚 Step 2: Clone the repository
```bash
git clone https://github.com/lemons-studios/audio-replacer.git
```
...Or you can clone the repository from GitHub desktop or any other GUI based application

## 🚀 Step 3: Run the app

Very straightforward:
```bash
npm run tauri dev
```
