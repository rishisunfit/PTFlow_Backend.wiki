Users are handled by Supabase, and always identified uniquely by their email address.

Users have one (and only one) of the following specific roles:
- System administrator
  - Can create/edit/delete system-wide exercises, workouts, and programs (these are read-only templates for anyone else)
  - Can convert a Client into a Coach
  - Can perform system maintenance
  - Can produce system-wide reports
- Coach
  - Can create their own repertoire of programs, workouts, and exercises, from scratch or using system ones as templates.
- Client