```json
{
  authentication: {
    1: {
    id: 1,
    name: "Demo-lition",
    email: "demo@example.com",
    createdAt: "2020-089-27T23:10:24.991Z",
    updatedAt: "2020-09-29T16:21:07.669Z",
    },
  }
  users: {
   1: {
    id: 1,
    username: "Demo-lition",
    description: "Number one Artist on the East Coast",
    profile_url:"https://some_img_link/url/amazon#"
   }
  }

  songs: {
    1: {
      id: 1,
      artistId: 1,
      name: "pay me now",
      description: "My childhood friends"
      category: "Hip Hop",
      likes: 0,
      public:true,
      image_url:"https://some_img_link/url/amazon#"
      waveform_url:"https://waveform_link/url/amazon#"
      createdAt: "2020-089-27T23:10:24.991Z",
      updatedAt: "2020-09-29T16:21:07.669Z",
    }
  }
  
  comments: {
   1: {
    id: 1,
    likes: 1,
    description: "our song was awesome",
    user_id: 1,
    song_id: 2,
   }
  }
  
  playlists: {
   1: {
    id: 1,
    name: "returning home",
    image_url:"https://some_img_link/url/amazon#"
    likes: 1,
    createdAt: "2020-089-27T23:10:24.991Z",
    updatedAt: "2020-09-29T16:21:07.669Z",
   }
  }
}
````



***
[Home](./home) - [Feature List](./feature-list)  - [User Stories](./user-stories)   - [Frontend Routes](./frontend-routes)  -  [API Routes](./api-routes)  - [Database Schema](./database-schema)  - - [Wireframes](./wireframes)