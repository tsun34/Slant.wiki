```javascript
{
    entities: {
        users: {
            1: {
                id: 1, 
                email: user1@email.com,
                fullName: "User One",
                displayName: "user1",
                title: Null,
                avatar: Null, 
                description: "i am a user alpha",
                status: 1 
            },
            2:{
                id: 2, 
                email: user2@email.com,
                fullName: "User Two",
                displayName: Null,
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
                authorId: 1,
                receiverType: "direct",
                receiverId: 2,
                parentId: Null
            },            
            11: {
                id: 11,
                body: "Woah I can chat in Slant channels",
                authorId: 1,
                receiverType: "channel",
                receiverId: 19,
                parentId: Null
            }
        },
        channels: {
            19: {
                id: 19,
                name: "General",
                description: "this is a main channel for the workspace, feel free to discuss whatever is in your mind",
                adminId: 1,
                isPrivate: false   
            },
            23: {
                id: 23,
                name: "coffee-match-donut",
                description: "meet a new friend every week by grabbing coffee or donuts together",
                adminId: 2,
                isPrivate: true   
            }
        },
        subscriptions: {
            31: {
                id: 31,
                userId: 1, 
                channelId: 19
            },
            37:{
                id: 37,
                userId: 2, 
                channelId: 23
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
                userId: 1,
                conversationId: 47
            },
            54: {
                id: 54,
                userId: 2,
                conversationId: 47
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