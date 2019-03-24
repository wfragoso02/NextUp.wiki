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
        },
        Videos: {
            7: {
                id: 7,
                title: Captain America: The First Avenger,
                year: 2011,
                description: In the present day, scientists in the Arctic uncover an old, frozen aircraft. In March 1942, 
                             Nazi officer Johann Schmidt and his men steal a mysterious relic called the Tesseract, 
                             which possesses untold powers, from the town of Tønsberg in German-occupied Norway...,
                rating: PG-13,
                cast: [Chris Evans, Hayley Atwell, Sebastian Stan, Tommy Lee Jones, Hugo Weaving ],
                creator: Marvel Studios,
                image_url: https://www.flicks.co.nz/movie/captain-america-the-first-avenger-3d/poster/,
                video_url: https://www.youtube.com/watch?v=8Pcj-Ww5fG4
            },
            9: {
                id: 9,
                title: Avenger: Infinity War,
                year: 2018,
                description: Having acquired the Power Stone, one of the six Infinity Stones, from the planet Xandar, Thanos 
                             and his lieutenants—Ebony Maw, Cull Obsidian, Proxima Midnight, and Corvus Glaive—intercept a 
                             spaceship carrying the surviving Asgardians. As they extract the Space Stone from the                                                           
                             Tesseract, Thanos subdues Thor, overpowers Hulk, and kills Loki. Heimdall sends Hulk to Earth 
                             using the Bifröst before being killed. Thanos departs with his lieutenants and obliterates the 
                             ship....,
                rating: PG-13,
                cast: [	Robert Downey Jr., Chris Hemsworth, Mark Ruffalo, Chris Evans, Scarlett Johansson ],
                creator: Marvel Studios,
                image_url: https://superclub.videotron.com/en/avengers-infinity-war,
                video_url: https://www.youtube.com/watch?v=6ZfuNTqbHE8&t=24s
            },
            10: {
                id: 10,
                title: Black Panther,
                year: 2018,
                description: Thousands of years ago, five African tribes war over a meteorite containing vibranium. One 
                             warrior ingests a "heart-shaped herb" affected by the metal and gains superhuman abilities, 
                             becoming the first "Black Panther". He unites all but the Jabari Tribe to form the nation of 
                             Wakanda. Over centuries, the Wakandans use the vibranium to develop advanced technology and 
                             isolate themselves from the world by posing as a Third World country. In 1992, Wakanda's King 
                             T'Chaka visits his brother N'Jobu, who is working undercover in Oakland, California. T'Chaka 
                             accuses N'Jobu of assisting black-market arms dealer Ulysses Klaue with stealing vibranium from 
                             Wakanda. N'Jobu's partner reveals he is Zuri, another undercover Wakandan, and confirms 
                             T'Chaka's suspicions....,
                rating: PG-13,
                cast: [Chadwick Boseman, Michael B. Jordan, Lupita Nyong'o, Danai Gurira, Martin Freeman ],
                creator: Marvel Studios,
                image_url: https://en.wikipedia.org/wiki/Black_Panther_(film)#/media/File:Black_Panther_film_poster.jpg,
                video_url: https://www.youtube.com/watch?v=xjDjIWPwcPU&t=42s
            }
        },
        users: {
            1: {
            id: 1,
            email: "Anna_Marie@gmail.com",
            profileIds: [1, 2, 3]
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