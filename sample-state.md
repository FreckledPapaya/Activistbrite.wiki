
```javascript... 
{
  entities: {
    events:  {
      1: {
        id: 1,
        title: 'Benefit Concert',
        body: 'Support our local women's crisis center!',
        dateTime: 2019-08-02 18:00:00 PT, 
        categoryId: 3
        ticketIds: [2,3]
      }
    }
    categories: {
      3: {
        id: 3,
        name: 'Fundraiser',
      }
    }
    eventTickets: {
      2: {
        id: 2,
        type: 'General Admission',
        description: 'Access to main floor',
        price: 20,
      }
      3: {
        id: 3,
        type: 'VIP',
        description: 'General Admission + Backstage Pass and afterparty',
        price: 40,
      }
    }
    eventLikes: {}
    users: {}
  },
  session: { currentUserId: 3 },
  errors: {
    login: ["Incorrect username/password combination"]
  } 
} 