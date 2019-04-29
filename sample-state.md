//open questions:
    1. How to reference what I'll get from the google api? 
        Is just an identifying link that can be rendered on the frontend?
    2. What info to include for "session" key?
    3. What to include for errors?//open questions:

entities: {

    users: {
        3: {
            id: 3,
            firstname: "stefan",
            lastname: "dabroski",
            email: "stefan@wave.com",
            birthday: "1991-09-12",
            country: "United States",
            city: "Seattle",
            weight: 195,
            user_activities: [1, 2],
            user_routes: [1, 2]
            user_prof_photos: [12, 13]
        }
    }
    
    activities: {
        18: {
            id: 18,
            type: "cycle",
            name: "Evening Bike",
            description: "went for a ride with Bridget",
            stat_id: 14
            route_id: 1
        },
        2: {
            id: 2,
            type: "run",
            name: "trying to train",
            description: "cramped early, need to drink more water",
            stat_id: 3
            route_id: -1
        }
    }
    
    routes:{
        1: {
            id: 1,
            type: "cycle",
            elevation_total: 1231,
            distance_total: 23.9,
            estimated_time: 4800,
            name: "Hot route",
            description: "along the bank",
            google_id: 431
        },
        7: {
            id: 7,
            type: "run",
            elevation_total: 281,
            distance_total: 8.1,
            estimated_time: 5200,
            name: "Straight and narrow",
            description: "Between two roads",
            google_id: 321
        }
    },
    stats:{
        14: {
            id: 14, 
            activity_id: 18,
            route_id: 1,
            elevation_total: 1231,
            distance_total: 23.9,
            start_time: '2019-04-02 06:05:01',
            end_time: '2019-04-02 08:05:31'
        }
        3: {
            id: 3, 
            activity_id: 2,
            route_id: null,
            elevation_total: 554,
            distance_total: 21.9,
            avg_pace: 10.52,
            start_time: '2019-04-02 06:05:01',
            end_time: '2019-04-02 08:05:31'
        }
    },
    ui: {
        loading: true/false
    },
    session: { currentUserId: 11 }
}