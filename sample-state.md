 ```
{
  entities: {
    users: {
      4: {
        id: 4,
        username: "Chudley Cannons Fan",
        tag: "Chudley Cannons Fan#5943"
      },
      25: {
        id: 25,
        username: "Harry Potter",
        tag: "Harry Potter#1234"
      },
      5673: {
        id: 5673,
        username: "Hermione",
        tag: "Hermione#8888"
      }
    },
    servers: {
      10: {
        id: 10,
        name: "Quidditch Mania",
        ownerId: 4
      },
      79: {
        id: 79,
        name: "SPEW",
        ownerId: 5673
      }
    },
    serverMemberships: {
      36: {
        id: 36,
        userId: 4,
        nickname: "Ron",
        serverId: 10
      },
      52: {
        id: 52,
        userId: 25,
        serverId: 79
      },
      80: {
        id: 80,
        userId: 5673,
        nickname: "Freedom for Elves",
        serverId: 79
      },
      81: {
        id: 81,
        userId: 25,
        serverId: 10
      },
      127: {
        id: 127,
        userId: 4,
        nickname: "SPEW is a bloody awful name",
        serverId: 79
      }
    },
    channels: {
      299: {
        id: 299,
        name: "general",
        serverId: 10
      },
      384: {
        id: 384,
        name: "general",
        topic: "All sentient beings deserve freedom",
        serverId: 79
      },
      385: {
        id: 385,
        name: "rules",
        topic: "Rules of the server",
        serverId: 79
      }
    },
    channelPermissions: {
      587: {
        id: 587,
        channelId: 299,
        read: true,
        send: true,
        permissibleId: 398,
        permissibleType: "Role"
      },
      605: {
        id: 605,
        channelId: 384,
        read: true,
        send: true,
        permissibleId: 466,
        permissibleType: "Role"
      },
      607: {
        id: 607,
        channelId: 385,
        read: true,
        send: false,
        permissibleId: 4,
        permissibleType: "User"
      }
    },
    roles: {
      398: {
        id: 398,
        name: "everyone",
        color: "#FFFFFF",
        order: 1,
        admin: false,
        serverId: 10
      },
      399: {
        id: 399,
        name: "server admin",
        color: "#FF0000",
        order: 2,
        admin: true,
        serverId: 10
      },
      466: {
        id: 466,
        name: "everyone",
        color: "#FF0000",
        order: 1,
        admin: false,
        serverId: 79
      }
    },
    roleAssignments: {
      433: {
        id: 433,
        userId: 4,
        roleId: 398
      },
      446: {
        id: 446,
        userId: 25,
        roleId: 398
      },
      447: {
        id: 447,
        userId: 25,
        roleId: 399
      },
      517: {
        id: 517,
        userId: 5673,
        roleId: 466
      },
      518: {
        id: 518,
        userId: 25,
        roleId: 466
      },
      521: {
        id: 521,
        userId: 4,
        roleId: 466
      }
    },
    dmConversations: {
      653: {
        id: 653
      }
    },
    dmMemberships: {
      1306: {
        id: 1306,
        userId: 4,
        dmId: 653
      },
      1307: {
        id: 1307,
        userId: 5673,
        ownerId: 653
      }
    },
    messages: {
      17308: {
        id: 17308,
        userId: 5673,
        body: "Join SPEW, Ron!!",
        messagableId: 653,
        messagableType: "dmConversation",
        createdAt: "02/08/2001 22:44 UTC +0"
      },
      17309: {
        id: 17309,
        userId: 4,
        body: "NO!!",
        messagableId: 653,
        messagableType: "dmConversation",
        createdAt: "02/08/2001 22:48 UTC +0"
      },
      17310: {
        id: 17310,
        userId: 4,
        body: "OK FINE!!",
        messagableId: 653,
        messagableType: "dmConversation",
        createdAt: "02/08/2001 22:48 UTC +0"
      },
      17350: {
        id: 17350,
        userId: 5673,
        body: "Do you like the SPEW server?",
        messagableId: 384,
        messagableType: "Channel",
        createdAt: "02/09/2001 10:48 UTC +0"
      }
    }
  },
  session: {
    id: 25
  },
  errors: [],
  ui: {
    focus: {
      @me: undefined,
      10: 299,
      79: 385
    }
  }
}