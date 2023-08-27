# Folder Structure

As we start to implement the CRUD operations on the frondend side, now is a good time to review what folder structure to use.

React is not opinionated, but does have a couple normal ways:

- Group by features or routes with a common folder for cross cutting concerns.
- Group by file type like apis and commponents

To learn more, read this FAQ: https://legacy.reactjs.org/docs/faq-structure.html.

This repo is going to use features to organize by, so create the new folder and file structure under "..\client-app\src":

- app
    - layout
        - Move "App.tsx" file to this location (root component - entry into app)
        - Move "index.css" and then rename to "styles.css"
- features

Delete the "App.css" and "App.test.tsx" files.

Check the imports updated as needed in the "..\client-app\src\index.tsx" by resolving any import errors. E.g. 

- `import App from './App';` should now be `import App from './app/layout/App';`
- `import './index.css';` should now be `import './app/layout/styles.css';`

Confirm the app still runs as expected.

# CRUD

First, while the api is running, view the API documentation via http://localhost:5000/swagger/index.html.

Look at the response for the GET list of activities and copy it and paste it into a free tool like https://transform.tools/json-to-typescript to get the ts version. E.g. 

```json
[
  {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "title": "string",
    "date": "2023-08-18T18:31:22.280Z",
    "description": "string",
    "category": "string",
    "city": "string",
    "venue": "string"
  }
]
```

```ts
export type Root = Root2[]

export interface Root2 {
  id: string
  title: string
  date: string
  description: string
  category: string
  city: string
  venue: string
}
```

Then add a new folder and file under "..\client-app\src\app" called "models\activity.ts". Paste in the above typescript and rename Root2 to Activity

Update "..\client-app\src\app\layout\App.tsx" to use the new model in state and remove the `: any` code in the return. E.g.

```ts
const [activities, setActivities] = useState<Activity[]>([]);

return (
  <div>
      <Header as='h2' icon='users' content='activities'/>
      <List>
        {activities.map(activity => (
          <List.Item key={activity.id}>
            {activity.title}
          </List.Item>
        ))}
      </List>
  </div>
);
```

Tada!! Now there is type safety in our frontend code.

Axios can also inforce type safety if you update the get request as follows:

```ts
axios.get<Activity[]>
```

# Nav Bar

Using Semantic UI's [menu component](https://react.semantic-ui.com/collections/menu), create a new file `..\client-app\src\app\layout\NavBar.tsx` with contents:

```jsx
// Required if we want to return jsx
import React from "react";
import { Button, Container, Menu } from "semantic-ui-react";

// React components are really just functions that return jsx
export default function NavBar() {
    return (
        <Menu inverted fixed='top'>
            <Container>
                <Menu.Item header>
                    <img src="/assets/logo.png" alt="logo" style={{marginRight: 10}} />
                    Reactivities
                </Menu.Item>
                <Menu.Item name='Activities'></Menu.Item>
                <Menu.Item>
                    <Button positive content='Create Activity' />
                </Menu.Item>
            </Container>
        </Menu>
    )
}
```

Then update `..\client-app\src\app\layout\App.tsx` to no longer have header and use the new NavBar component:

``` jsx
// Remove
<Header as='h2' icon='users' content='activities'/>

// Add NavBar with auto imported using statement and return following:
import NavBar from './NavBar';

return (
  // Only allowed to return a single element per React component, so using <Fragment> to group the NavBar and Container into one element.
  // Note: an empty <> element is the shortcut for fragment.
  <>
    <NavBar />
    <Container style={{marginTop: '7em'}}>
      <List>
        {activities.map(activity => (
          <List.Item key={activity.id}>
            {activity.title}
          </List.Item>
        ))}
      </List>
    </Container>

  </>
);
```

Run the app to confirm the new menu is working via two terminals: api --> `dotnet run` and client-app --> `npm start`.

To get the logo image working, add a new "assets" folder under `..\client-app\public` and add `logo.png` along with the other assets needed soon.