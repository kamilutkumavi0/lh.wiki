Customization file looking for the lh.toml file inside of the .config file in your home directory.
## Default 
```toml
[[file_type]]
		name = "dir"
		symbol = ""
		color = "White"
		track = ["dir"]
		
		[[file_type]]
		name = "default"
		symbol = ""
		color = "White"
		track = ["default"]
				
		[[file_type]]
		name = "python"
		symbol = ""
		color = "Yellow"
		track = ["*.py", "*.pyc"]
		
		[[file_type]]
		name = "git folder"
		symbol = ""
		color = "BrightRed"
		track = [".git", ".gitignore"]
		
		[[file_type]]
		name = "rust"
		symbol = ""
		color = "BrightRed"
		track = ["*.rs"]
		
		[[file_type]]
		name = "toml"
		symbol = ""
		color = "Blue"
		track = ["*.toml"]

		[[file_type]]
		name = "c"
		symbol = ""
		color = "Blue"
		track = ["*.c","*.h"]

		[[file_type]]
		name = "docker"
		symbol = ""
		color = "BrightBlue"
		track = ["Dockerfile"]

		[[file_type]]
		name = "go"
		symbol = "󰟓"
		color = "BrightBlue"
		track = ["*.go"]

		[[file_type]]
		name = "haskel"
		symbol = ""
		color = "Magenta"
		track = ["*.hs"]

		[[file_type]]
		name = "java"
		symbol = ""
		color = "Red"
		track = ["*java"]

		[[file_type]]
		name = "julia"
		symbol = ""
		color = "Green"
		track = ["*.jl"]

		[[file_type]]
		name = "kotlin"
		symbol = ""
		color = "Cyan"
		track = ["*.kt", "*.kts"]

		[[file_type]]
		name = "lua"
		symbol = ""
		color = "Blue"
		track = ["*.lua"]

		[[file_type]]
		name = "ocaml"
		symbol = ""
		color = "BrightRed"
		track = ["*.opam"]

		[[file_type]]
		name = "perl"
		symbol = ""
		color = "BrightBlue"
		track = ["*.pl"]

		[[file_type]]
		name = "php"
		symbol = ""
		color = "Blue"
		track = ["*.php"]

		[[file_type]]
		name = "ruby"
		symbol = ""
		color = "Red"
		track = ["*.rb"]
		
		[[file_type]]
		name = "r"
		symbol = ""
		color = "Blue"
		track = [".*R","*.Rd","*.Rmd", "*.Rproj", "*.Rxs"]

		[[file_type]]
		name = "swift"
		symbol = ""
		color = "BrightRed"
		track = ["*.swift"]

		[[file_type]]
		name = "zig"
		symbol = ""
		color = "Yellow"
		track = ["*.zig"]

		[[file_type]]
		name = "javascript"
		symbol = ""
		color = "Yellow"
		track = ["*.js"]

		[[file_type]]
		name = "html"
		symbol = ""
		color = "BrightCyan"
		track = ["*.html"]

		[[file_type]]
		name = "css"
		symbol = ""
		color = "BrightYellow"
		track = ["*.css"]

		[[file_type]]
		name = "C++"
		symbol = ""
		color = "Blue"
		track = ["*.cpp"]

		[[file_type]]
		name = "C#"
		symbol = "󰌛"
		color = "BrightYellow"
		track = ["*.cs"]
```

currently if there is a config file you need to apply every file extension in it an you can apply new extensions in it and can change every output very easily just for now my advise you should copy default and make changes you wanted on it.