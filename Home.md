# PTFlow_Backend wiki - Main Page

## Entities

- [Users](Entity-User) (Role-based)
  - [System Administrators](Entity-Admin)
  - [Coaches](Entity-Coach)
    - [Invitations](Entity-Invitation)
  - [Clients](Entity-Client)
- [Coach Teams](Entity-Team)
  - [Coach Team Members](Entity-Team-Member)
- [Client Groups](Entity-Group)
  - [Client Group Members](Entity-Group-Member)
- [Exercises](Entity-Exercise)
- [Workouts](Entity-Workout)
- [Programs](Entity-Program)
- [Subscription](Entity-Subscription)
- [Chatrooms](Entity-Chatroom)
- [Messages](Entity-Message)

## Relationships overview

- Supabase handles authentication (email/pwd and/or OAuth) and authorisation (via JWT + RLS)
- Users login to the system with their specific role (system admins / coaches / clients)
- Coaches have one or more coach roles, can belong to coach teams as one or more of those roles
- Clients can be in one or more client groups, and can have one or more coaches
- The system has a collection of programs, workouts, and exercises, and each of them can belong to the system, a coach/coach-team, or a client. Each of these can serve as templates for creating new ones.
- A workout is an ordered list of exercises
- A program is an ordered list of workouts

## Tables