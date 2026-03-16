# NixOS Wallpapers

My NixOS wallpaper repository.

## Directory Structure

```
.
├── Meumy/          # Meumy series wallpapers
├── Hazel/          # Hazel series wallpapers
└── LockWallpapers/ # Lock screen wallpapers
```

## Usage

Add to your main configuration's `flake.nix`:

```nix
inputs = {
  nixos-wallpapers = {
    url = "github:L-Trump/nixos-wallpapers";
    flake = false;
  };
};
```

Then reference in Home Manager configuration:

```nix
{ inputs, ... }:
let
  wallpaper_hazel_qu = builtins.path { 
    path = "${inputs.nixos-wallpapers}/Hazel/hazel_qu.png"; 
  };
in
{
  services.hyprpaper.settings.wallpaper = [
    { monitor = "HDMI-A-1"; path = wallpaper_hazel_qu; }
  ];
}
```

## Adding New Wallpapers

1. Place image files in the appropriate directory
2. `git add . && git commit -m "add: xxx wallpaper"`
3. `git push`
4. Update references in main configuration
