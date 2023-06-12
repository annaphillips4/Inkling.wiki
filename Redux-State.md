# Example Redux State

```javascript
{
   notebooks: {
      1: {
         id: 1,
         ownerId: 1,
         name: "Recipes",
      },
      2: {
         id: 2,
         ownerId: 1,
         name: "Quotes",
      }
   },
   notes: {
      1: {
         id: 1,
         name: "Homemade Pizza Dough",
content: "<p>Sample Content</p>",
notebookId: 1
      },
      2: {
         id: 2,
         name: "Inspiring Quotes for Daily Motivation",
         content: "<p>Sample content</p>
notebookId: 2
      },
   },
   session: {
      user: {
         id: 1,
         firstName: "Demo",
         lastName: "Lition",
         username: "Demo",
         email: "demo@aa.io"
      }
   },
   errors: [
         "Unauthorized",
         "Incorrect username/password combination",
      ]
}
```