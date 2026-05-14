# Running Locally on localhost
- This is the simplest way to run Morpheus MD
- After cloning the repo you can essentially use the **base features** such as Markdown to PDF conversion **totally offline**
- The **AI features** would require an **internet connection** to access Gemini API

## Steps to run locally on localhost
### 1. Installing dependencies

- You need to have the following dependencies installed on your system:
	- `uv` 
		- If `uv` is not in your package manager then you would need `curl` 
	- `git`
	- `pandoc`
	- `weasyprint`
	- `WSL` if on Windows
		- I use Windows too, but I prefer WSL because I strongly dislike how PowerShell or CMD are not Unix like.
		- Thus I haven't tested it on Windows myself.
		- In theory the code should work on bare Windows but you would have to iron out a few quirks. Feel free to send a PR if you do though. 😊
	- `homebrew` if on macOS
		- I'm assuming you're using `homebrew` as your package manager


#### On Debian/Ubuntu based distros
```bash
sudo apt update
sudo apt install git curl pandoc weasyprint -y
curl -LsSf https://astral.sh/uv/install.sh | sh
```

#### On Fedora/Red Hat based distros
```bash
sudo dnf install git curl pandoc weasyprint -y
curl -LsSf https://astral.sh/uv/install.sh | sh
```

#### On Arch(btw) and Arch based distros
```bash
sudo pacman -Syu --needed git pandoc python-weasyprint uv 
```

#### On macOS
- To install `homebrew`
```zsh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
- To install the packages
```zsh
brew install git pandoc weasyprint uv 
```


### 2. Clone the repo and installing python packages
- Clone the repo
```bash
git clone --depth 1 https://github.com/BhaswarDutta/morpheus_md.git
```

- `cd` into the `backend` directory
```bash
cd morpheus_md/backend
```

- Use `uv` to sync the python packages in a virtual environment
```bash
uv sync
```

### 3. Setup your Gemini API Key
- Inside the `backend` directory you need to create a file called `.env`
```bash
touch .env
```

- Go to [[Google AI Studio](https://aistudio.google.com/)](https://aistudio.google.com/) and get your free API key
- Add the API key to the `.env` file
-  The following should be the contents of the file
```
GOOGLE_API_KEY=your_api_key
```

- Test if your API key works, you might need to wait a few minutes if you just created it
```bash
uv run test_gemini_api.py
```

- If you get the following output, congrats your API is working
```
✅ CONNECTION SUCCESSFUL!
🤖 Gemini 3 says: Morpheus is online.
```

### 4. Run the project
- Use `uv` to run the project
```bash
uv run fastapi dev main.py
```

- Open your browser and go to the following URL to use the app [http://localhost:8000/](http://localhost:8000/)
- Congrats you can now use the WebApp on your computer locally