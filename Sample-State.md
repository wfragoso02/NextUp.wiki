![alt text](https://github.com/wfragoso02/NextUp/blob/master/app/assets/images/7eafeab6-7e83-4b28-844e-ec51cb2c46b9.png)
# Sample State
```
{
    entities: {
        profiles{
            1:{
                id: 1,
                name: Andrew,
                image_url: "http/(some image)"
            },
            2: {
                id: 2,
                name: Jairo,
                image_url: "http/(some image)"
            },
            3: {
                id: 3,
                name: Jael,
                image_url: "http/(some image)"
            }

        },
        lists: {
            1: {
                id: 1,
                profile_id: 1,
                video_ids = [1, 2, 3, 4]
            },
            2: {
                id: 2,
                profile_id: 3,
                video_ids = [1, 2, 3, 4]
            }
        }
        genres: {
            1: {
                id: 1,
                name: Marvel,
                video_ids: [7, 9, 10]
            },
            2: {
                id: 1,
                name: DC,
                video_ids: [7, 9, 10]                
            }
        }
        users: {
            1: {
            id: 1,
            email: "Anna_Marie@gmail.com",
            profileIds: [1, 2, 3]
            },
            2: {
            id: 2,
            email: "jairo_rodriguez@yahoo.com",
            profileIds: [4, 5, 6]
            }
        }
    },
    ui: {
      loading: true/false
    },
    errors: {
        login: ["Incorrect username/password information"],
        new_user_form: ["Password must be atleast 6 characters"],
    },
    session: { 
        currentUserId: 1 
    }
}