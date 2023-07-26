# Check Environment

Though no longer the recommended path by [reactjs.dev](https://react.dev/) to spin up a new react up, this tut will use [create-react-app.dev](https://create-react-app.dev) to get started quickly. Prerequisites are node>=14 needs to be installed and npm>=5.6 needs to be installed.

- Check the versions of each by running these commands: `node --version` & `npm --version` in a shell.

# Create React App

To create a project called my-app, at the root folder, run this command: `npx create-react-app client-app --use-npm --template typescript`

If you receive `npm ERR! code UNABLE_TO_GET_ISSUER_CERT_LOCALLY` error, try running: `npm config set strict-ssl false` to disable SSL first.

When finished, if successful, a new "client-app" folder with contents should exist in the root folder.

## Launch UI

Switch into the new folder and start the new app: `cd client-app` & `npm start` that will launch the browser at http://localhost:3000.