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

...