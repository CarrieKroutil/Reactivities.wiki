# Tips and Tricks

- Turn on ‘Auto Save’ under File main menu.

- In *.csproj file:
    - The TartgetFramework is specified, `net7.0`
    - Setting for `<ImplicitUsings>enable</ImplicitUsings>`
        - Which allows for global using statements to live ./{projectName}/obj/debug/net7.0/API.GlobalUsings.g.cs
- Under main menu: Code → Settings → Settings → search for “exclude” and under Files: Exclude
    - Click “Add Pattern” and save `**/bin` and `**/obj`.

# Keyboard Shortcuts

- Remember under main menu: Code → Settings → "Keyboard Shortcuts" or type [cmd + k + cmd + s].
    
Handy shortcuts to remember:
- [command + p] = type file or folder name to go to, used for quick navigation
- [control + `] = opens terminal
- [shift + opt + down] = copy line down

## Command Pallet 

- [shift + command + p] = opens command pallet. 
    - Then type: “Shell command: Install 'code' command in PATH”

# Test dotnet CLI

1. Type `dotnet new list` to see available templates from the CLI.
2. Create new console app: `dotnet new console -o MyApp -f net7.0`
3. Switch to new directory: `cd MyApp`
4. Run code: `dotnet run` → Displays “Hello, World!”