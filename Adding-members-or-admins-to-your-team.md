There are 2 types of users in you team. `member` and `admin`. They are listed in your teams:

![members_1](https://github.com/wingchen/edge-os/assets/798321/5861bf05-da76-4f3b-95f9-6170ac6189c2)

If you are not familiar with the concept of `Teams`, please refer to [Creating a team for your edges](https://github.com/wingchen/edge-os/wiki/Creating-a-team-for-your-edges).

## Adding/removing a member

A member is an user who can view all the existing edges, and establish connections to then. A member cannot make any modification to the edges in the team, or add/remove any edge to/from it.

To modify the member list of your team, you will have to be an admin yourself.

Since EdgeOS does not yet have an invitation feature, to add a member to your team, you will have to first ask the member to create an account via oauth at [https://edgeos.sailoi.com/login](https://edgeos.sailoi.com/login), and pass you her email associated to the oauth account, exp: `somebody@sailoi.com`.

![members_2](https://github.com/wingchen/edge-os/assets/798321/b10ecae4-acd2-4718-815f-655f3f617174)

You will the follow the directions above to add the email into the `Members` field of the team and hit `update`. This `Members` field supports multiple members. All you need to do is to use `,` char to separate them, exp: `somebody@sailoi.com,another_one@sailoi.com`.

## Adding/removing an admin

Similarly, you can use the `Admins` field to edit your admin members of your team:

![members_3](https://github.com/wingchen/edge-os/assets/798321/c1f51ea2-64d0-4a71-b66b-ecbd16b7210a)

An `admin` member can add/edit/remove the edges, as well as the team itself.