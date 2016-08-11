## in-game

**server --> client**

    {
        players: [], //array of Player objects
        ai: [],
        asteroids: [],
        items: []
    }

**Player object:**

	{
		id: 0,
		n: "bob",     //nick
		p: {x:0,y:0}, //position
		v: {x:0,y:0}, //velocity
		a: 0,         //alpha (orientation)
		h:100         //health
	}