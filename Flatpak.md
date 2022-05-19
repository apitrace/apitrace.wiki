# HOWTO Trace apps in Flatpaks

For this example, I'll use
 - game `net.unvanquished.Unvanquished`
 - with the executable binary called `unvanquished`

## Prepare
You should create folder, shared between flatpak and the system, in my example I'll use
 `/home/okias/projects/collabora/flatpak_shared`.

## Enter the flatpak environment
```
flatpak run --filesystem=/home/okias/projects/collabora/flatpak_shared --command=sh --devel net.unvanquished.Unvanquished
cd projects/collabora/flatpak_shared
```

## Setup apitrace (only 1st time)
```
git clone --depth 1 https://github.com/apitrace/apitrace
cd apitrace
git submodule update --init --depth 1 --recursive
cmake .
make -j$(nproc)
cd ..
```
## Record the game or application
```
cd apitrace
./apitrace trace -o my_game.trace unvanquished  # replace with your game binary name
exit  # from the flatpak environment
```

Now the trace file can be accessible trough regular filesystem from `/home/okias/projects/collabora/flatpak_shared` folder.
