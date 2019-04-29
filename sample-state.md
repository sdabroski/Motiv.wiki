```javascript
entities: {
    users: {
        3: {
            id: 3,
            firstname: "stefan",
            lastname: "dabroski",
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
            user_id: 3,
            type: "cycle",
            name: "Evening Bike on Hot route",
            description: "went for a ride with Bridget",
            stat_id: 14,
            route_id: 1
        },
        2: {
            id: 2,
            user_id: 3,
            type: "run",
            name: "trying to train",
            description: "cramped early, need to drink more water",
            stat_id: 3,
            route_id: -1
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
            route_id:1 ,
            order: 1,
            lat: "37.802688",
            long: "-122.402335",
        },
        2: {
            id: 2,
            route_id:1 ,
            order: 2,
            lat: "37.802744",
            long: "-122.403112",
        },
        3: {
            id: 3,
            route_id: 7,
            order: 1,
            lat: "37.802732",
            long: "-122.403118",
        },
        4: {
            id: 4,
            route_id: 7,
            order: 2,
            lat: "37.802744",
            long: "-122.403131",
        }
    },
    stats: {
        14: {
            id: 14,
            activity_id: 18,
            route_id: 1,
            elevation_total: 1231,
            distance_total: 23.9,
            avg_pace: 11.95,
            start_time: '2019-04-02 06:05:01',
            end_time: '2019-04-02 08:05:31',
            estimated_time: 10800
        },
        3: {
            id: 3,
            activity_id: 2,
            route_id: null,
            elevation_total: 554,
            distance_total: 4.5,
            avg_pace: 4.15,
            start_time: '2019-04-03 06:00:01',
            end_time: '2019-04-03 07:05:00',
            estimated_time: 3020
        }
    },
    photos: {
        2: {
            id: 2,
            type: "activity",
            user_id: 3,
            activity_id: 18,
            url: "https://cdn6.omidoo.com/sites/default/files/imagecache/1200x630/images/headline/201609/triathleteshl.jpg"
        },
        3: {
            id: 3,
            type: "profile",
            user_id: 3,
            activity_id: null,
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