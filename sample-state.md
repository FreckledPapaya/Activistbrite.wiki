
```javascript... 
{
  entities: {
    events:  {
      1: {
        id: 1,
        title: 'Benefit Concert',
        body: 'Support our local women's crisis center!',
        startDate: 2019-08-02 18:00:00 PT, 
        endDate: null, 
        imageUrl: "active_storage/image1.jpg"
        categoryId: 3
        organizerId: 14
        ticketIds: [2,3]
      }
      2: {
        id: 2,
        title: 'Tree Planting',
        body: 'Volunteer for the day to help the environment.',
        startDate: 2020-04-02 18:00:00 PT, 
        endDate: null, 
        imageUrl: "active_storage/image2.jpg"
        categoryId: 2
        organizerId: 23
        ticketIds: [1]
      }
    }
    categories: {
      2: {
        id: 2,
        name: 'Volunteer',
      }
      3: {
        id: 3,
        name: 'Fundraiser',
      }
    }
    eventTickets: {
      1: {
        id: 1,
        type: 'Registration',
        description: 'Please register to let us know you're coming!',
        price: 0
      }
      2: {
        id: 2,
        type: 'General Admission',
        description: 'Access to main floor',
        price: 20
      }
      3: {
        id: 3,
        type: 'VIP',
        description: 'General Admission + Backstage Pass and afterparty',
        price: 40
      }
    }
    eventLikes: {
      3: {
        id: 3
        eventId: 2
        likerId: 23
      }
    }
    userTickets: {
      3: {
        id: 3
        ticketId: 2
        buyerId: 23
      }
    }
    users: {
      14: {
        id: 14
        fname: 'Tina'
        lname: 'Fey'
        email: 'headwriter@30rock.nbc'
        organizerTitle: 'BossyPants'
        likedEventIds: [1]
        organizedEventIds: [1]
        boughtTicketIds: [3]
      }
      23: {
        id: 23
        fname: 'Amy'
        lname: 'Poehler'
        email: 'parks@pawnee.gov'
        organizerTitle: ''
        likedEventIds: [1]
        organizedEventIds: [2]
        boughtTicketIds: [3]
      }
    }
  },
  session: { currentUserId: 33 },
  errors: {
    login: ["Incorrect username/password combination"]
  } 
} 