# Dependencies

- node.js version 12+
- npm

Install dependencies (here is the command for fedora based distros for reference) 
```sh
sudo dnf install npm
```

# Clone the repo

```sh
git clone https://github.com/itzgoldenleonard/BullseyeGolf-frontend && cd Bullseyegolf-frontend
```

# Install node packages

```sh
npm i
```

# Final steps

Now you're set up for development.

You can run a dev server that auto updates whenever you change anything with this command:

```sh
npm run dev -- --host
```
*Add the -H to test with (self-signed) https*