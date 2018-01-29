```js
{
  entities: {
    suggestedFriends: [
      {
        user_id: 207,
        match%: 98
      },
      {
        user_id: 55,
        match%: 97
      },
      {
        user_id: 400,
        match%: 97
      },
      {
        user_id: 183,
        match%: 95
      }
      ]
    users: {
      55: {
        id: 55,
        name: "Sarah",
        location: "Oakland, CA",
        distance: 8,
        img_url: '/images/something.jpg'
      }
      183: {
        id: 183,
        name: "Tommy",
        location: "San Francisco, CA",
        distance: 2,
        img_url: '/images/something.jpg'
      },
      207: {
        id: 207,
        name: "Gillian",
        location: "Hayward, CA",
        distance: 13,
        img_url: '/images/something.jpg'
      },
      400: {
        id: 400,
        name: "Brandon",
        location: "San Mateo, CA",
        distance: 6,
        img_url: '/images/something.jpg'
      }
    }, 
    messages: {
      322: {
        id: 322,
        author_id: 207,
        recipient_id: 57,
        title: "You seem cool",
        body: "I love playing Pokemon Go too! Want to play together sometime?"
        sent: "Jan 18 2018, 16:09:44"
      }, 
      502: {
        id: 502,
        author_id: 57,
        recipient_id: 55,
        title: "Want to play doubles?",
        body: "My friend and I have been looking for some friends to play doubles tennis against. Would you like to play against us?"
        sent: "Jan 20 2018, 20:40:56"
      }, 
      581: {
        id: 581,
        author_id: 183,
        recipient_id: 57,
        title: "Let's get coffee",
        body: "I have been wanting to find a friend that I could talk about physics with. Want to get coffee sometime?"
        sent: "Jan 21 2018, 19:23:08"
      } 
    }, 
    question: {
      id: 39,
      text: "How much time per week do you spend playing video games?",
      options: ["<2 hours", "2-5 hours", "5-15 hours", ">15 hours"]
    }, 
    profiles: 
      57: {
        user_id:  57, 
        name: "Theo", 
        age: 29,
        gender: "Male",
        location: "Alameda, CA",
        about_me: "A web developer in the San Francisco Bay Area who enjoys hiking, playing tennis, and browsing Reddit."
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    questionForm: ["You must select an answer or skip this question", "You must choose an importance for the question or select 'all choices'"]
  },
  session: {
    id: 57,
    name: "Theo",
    image_url: '/images/abc123.jpg'
  }
}
```