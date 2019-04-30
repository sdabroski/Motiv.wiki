```javascript
entities: {
    users: {
        3: {
            id: 3,
            firstName: "stefan",
            lastName: "dabroski",
            email: "stefan@wave.com",
            birthday: "1991-09-12",
            gender: "male",
            country: "United States",
            city: "Seattle",
            weight: 195
        }
    },
    activities: {
        18: {
            id: 18,
            userId: 3,
            type: "cycle",
            name: "Evening Bike on Hot route",
            description: "went for a ride with Bridget",
            statId: 14,
            routeId: 1
        },
        2: {
            id: 2,
            userId: 3,
            type: "run",
            name: "trying to train",
            description: "cramped early, need to drink more water",
            statId: 3,
            routeId: -1
        }
    }
    routes: {
        1: {
            id: 1,
            type: "cycle",
            name: "Hot route",
            description: "along the bank"
        },
        7: {
            id: 7,
            type: "run",
            name: "Straight and narrow",
            description: "Between two roads",
        }
    },
    waypoints: {
        1: {
            id: 1,
            routeId:1 ,
            order: 1,
            lat: "37.802688",
            long: "-122.402335",
        },
        2: {
            id: 2,
            routeId:1 ,
            order: 2,
            lat: "37.802744",
            long: "-122.403112",
        },
        3: {
            id: 3,
            routeId: 7,
            order: 1,
            lat: "37.802732",
            long: "-122.403118",
        },
        4: {
            id: 4,
            routeId: 7,
            order: 2,
            lat: "37.802744",
            long: "-122.403131",
        }
    },
    stats: {
        14: {
            id: 14,
            activityId: 18,
            routeId: 1,
            elevationTotal: 1231,
            distanceTotal: 23.9,
            avgPace: 11.95,
            startTime: '2019-04-02 06:05:01',
            endTime: '2019-04-02 08:05:31',
            estimatedTime: 10800
        },
        3: {
            id: 3,
            activityId: 2,
            routeId: null,
            elevationTotal: 554,
            distanceTotal: 4.5,
            avgPace: 4.15,
            startTime: '2019-04-03 06:00:01',
            endTime: '2019-04-03 07:05:00',
            estimatedTime: 3020
        }
    },
    photos: {
        2: {
            id: 2,
            type: "activity",
            userId: 3,
            activityId: 18,
            url: "https://cdn6.omidoo.com/sites/default/files/imagecache/1200x630/images/headline/201609/triathleteshl.jpg"
        },
        3: {
            id: 3,
            type: "profile",
            userId: 3,
            activityId: null,
            url: "https://upload.wikimedia.org/wikipedia/commons/6/69/June_odd-eyed-cat_cropped.jpg"
        },
    },
    ui: {
        loading: true
    },
    session: { 
        currentUserId: 11 
    }
}