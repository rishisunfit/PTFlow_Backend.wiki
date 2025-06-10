A coach is a user who is a personal trainer for client users, or who assists with their personal training.

## Coach roles
Coaches have a primary or typical role, which is one of the following:
* head coach
* assistant
* admin
* nutritionist

Each of the above roles may have unique features, requirements and attributions in the app.
Each team membership is defined with one or more coach roles, so roles are not fixed for coaches.

## Registration and Sign-up

Coaches should sign up through a [registration flow](Entity-Subscription). They pay to be a coach (the method will likely be through [Stripe](Stripe)).

Coach subscriptions have the following options:
- Starter plan: $29 per month, for up to 10 clients
- Premium plan: $99 per month, for up to 20 clients
- Tiered plan: pay as you scale

## Coach Teams

Coaches can [belong](Entity-Team-Member) to [teams](Entity-Team), e.g. multi-coach businesses or organisations, and can belong to multiple teams, e.g. freelance coaches supporting different orgs. Each team member will exercise one or more roles in the team, not necessarily the coach's primary role.

[Client groups](Entity-Group) are assigned to Coach Teams. A coach may be the sole member of a Team, in order to have client groups.

## Coaches visibility

Coaches can be seen by:
- system administrators
- themselves
- other members in their coach teams
- their clients
