
### Creating a CLI Python Program

Install Poetry for Python
```cmd
pip install poetry
```

Run Poetry to initialize the virtual environment
```cmd 
poetry init
```

Name the project and select the version number.
For CLI programs there will be the **"Click"** package dependency.

Add entry point to CLI in pyproject.toml under 

```TOML
[tool.poetry.scripts]
# This will be where you add the entry point
name_of_project = "name_of_project:cli"
```

Then to install the dependencies you would just run 
```cmd 
poetry install 
```


#### Showing a progress bar in CLI 
```Python
import time

def show_progress(percent):
	bar_length = 30
	filled_length = int(bar_length * percent / 100)
	
	bar = "█" * filled_length + "-" * (bar_length - filled_length)
	print(f"\rDownloading: |{bar}| {percent:.1f}%", end="", flush=True)
	

