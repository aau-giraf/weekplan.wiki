# Prerequisites 
Ensure that the [weekplanner-api](https://github.com/aau-giraf/weekplanner-api) is setup prior to starting this process.

# Get started

1. Install one of the following:
* [Development build](https://docs.expo.dev/develop/development-builds/introduction/)
* [Android emulator](https://docs.expo.dev/workflow/android-studio-emulator/)
* [iOS simulator](https://docs.expo.dev/workflow/ios-simulator/) (Mac only)
* [Expo Go](https://expo.dev/go), a limited sandbox for trying out app development with Expo (Won't work on the AAU network, use network sharing or simulator instead) 
2. Install [Node.js](https://nodejs.org/en/download/package-manager)
3. Install dependencies for the project by running the following command in your terminal: `npm install` 
4. In your terminal, run the command: `cp env.example env.` this creates a copy of the env.example file and names it .env
5. Inside the env. file, change the `EXPO_PUBLIC_API_URL` to your local ip address. To find your local ip use on of the following commands in either you terminal for Mac or Command Prompt for Windows:
* `ipconfig` (for Windows). look for ipv4
* `ipconfig getifaddr en0` (for Mac) 
6. Furthermore, make sure that the port from the env. file matches the port from the weekplanner-api.
7. Start the app with one of the following:
* `npm run web`
* `npm run android`
* `npm run iOS`
> **Make sure to have the simulator opened before running the command**
# Ressources
* Expo docs
* TanStack Query docs
* React Docs
* Typescript Docs