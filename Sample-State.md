{

* auth

  ```
  {
     id: 1,
     email: "demo@example.com",
     username: "Demo-lition",
     createdAt: "2020-09-07T22:10:11.899Z",
     updatedAt: "2020-09-07T22:10:11.899Z",
  }
  ```
* routes

  ```
  {
    id: 23,
    name: "Soler",
    mpId: 105714830,
    areaId: 3,
    location: "Wyoming>Devils Tower>South and East Faces",
    locationIds: "50,2,3",
    grade: "5.9",
    rating: "3.6",
    type: "Trad",
    length: null,
    pitches: "2",
    creatorId: 1,
    firstAscent: "unknown",
    isTopRope: false,
    approach: null,
    description: null,
    createdAt: "2020-09-07T22:10:14.935Z",
    updatedAt: "2020-09-07T22:10:14.935Z",
    Area: {
      id: 3,
      name: "South and East Faces",
      elevation: "4,601 ft",
      approach: "lorem ipsum...",
      description: "lorem ipsum...",
      stateId: 50,
      parentId: 2,
      location: "Wyoming>Devils Tower"
      locationIds: "50,2"
      createdAt: "2020-09-07T22:10:12.220Z"
      updatedAt: "2020-09-07T22:10:12.220Z"
    },
    User: {
      username: "Demo-lition",
      id: 1,
    },
  }
  ```
* area
  ```
  {
     id: 3,
     name: "South and East Faces",
     elevation: "4,601 ft",
     approach: "lorem ipsum...",
     description: "lorem ipsum...",
     stateId: 50,
     parentId: 2,
     location: "Wyoming>Devils Tower",
     locationIds: "50,2",
     createdAt: "2020-09-07T22:10:12.220Z",
     updatedAt: "2020-09-07T22:10:12.220Z",
     State: {
       name: "Wyoming",
       id: 50,
     },
     Routes: [ {}, {}, {}, ...]
  }
  ```