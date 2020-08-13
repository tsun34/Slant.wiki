```javascript
{
    entities: {
        users: {
            1: {
                id: 1, 
                email: user1@email.com,
                full_name: "User One",
                display_name: "user1",
                title: Null,
                avatar: Null, 
                description: "i am a user alpha",
                status: 1 
            },
            2:{
                id: 2, 
                email: user2@email.com,
                full_name: "User Two",
                display_name: Null,
                title: "Mr. Beta",
                avatar: "./assets/images/user2.jpg", 
                description: Null,
                status: 0                 
            }
        },
        messages: {
            7: {
                id: 7,
                body: "First message on Slant ever!!",
                author_id: 1,
                receiver_type: "direct",
                receiver_id: 2,
                parent_id: Null
            },            
            11: {
                id: 11,
                body: "Woah I can chat in Slant channels",
                author_id: 1,
                receiver_type: "channel",
                receiver_id: 19,
                parent_id: Null
            }
        },
        channels: {
            19: {
                id: 19,
                name: "General",
                description: "this is a main channel for the workspace, feel free to discuss whatever is in your mind",
                admin_id: 1,
                is_private: false   
            },
            23: {
                id: 23,
                name: "coffee-match-donut",
                description: "meet a new friend every week by grabbing coffee or donuts together",
                admin_id: 2,
                is_private: true   
            }
        },
        subscriptions: {
            31: {
                id: 31,
                user_id: 1, 
                channel_id: 19
            },
            37:{
                id: 37,
                user_id: 2, 
                channel_id: 23
            }
        },
        conversations: {
            47: {
                id: 47
            }
        },
        memberships: {
            53: {
                id: 53,
                user_id: 1,
                conversation_id: 47
            },
            54: {
                id: 54,
                user_id: 2,
                conversation_id: 47
            }
        }
    },
    ui: {
        loading: false;
    },
    errors: {
        login: ["Email and password doesn't match."]
    },
    session: {
        currentUserId: 1234
    }
}

```