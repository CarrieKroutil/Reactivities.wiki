# Add CSS Lib

To use the v2.5 or newer [Semantic UI](https://semantic-ui.com) libaray, install the React component of it at https://react.semantic-ui.com.

Follow the instructions on https://react.semantic-ui.com/usage to install both Semantic UI and the CSS. Highlights below:

- Install the React components in the app folder, so make sure to `cd client-app` in the terminal first.
    - Run `npm install semantic-ui-react semantic-ui-css`
- Update the `..\client-app\src\index.tsx` file, just above the existing index.css import statement to import the Semantic CSS file, which will also allow the index.css file to override any styles from semantic as needed:
    - `import 'semantic-ui-css/semantic.min.css';` 