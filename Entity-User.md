Users are handled by Supabase, and always identified uniquely by their email address.

Users have one (and only one) of the following specific roles:
- System administrator
  - Can create/edit/delete system-wide exercises, workouts, and programs (these are read-only templates for anyone else)
  - Can perform system maintenance
  - Can produce system-wide reports
- Coach
  - Registers in the system via stripe, paid registration and membership
  - Can create teams, and invite other coaches to join those teams
  - Can respond to coach team invitations and join those teams
  - Can invite clients and have them establish a coach-client relationship
  - Can create client groups, and assign clients to them
  - Can create their own repertoire of programs, workouts, and exercises, from scratch or using system ones as templates.
  - Can message their coach team members, or the teams via group chat
  - Can message their clients, or the groups via group chat
- Client
  - Registers in the system via stripe, paid registration and membership
  - Can respond to coach invitations and establish a coach-client relationship
  - Can message their coaches and client group chat
  - Can access their coaches' repertoire of programs, workouts, and exercises
