# Frontend: Deployment to Firebase

### 1. Install Firebase Tools

```bash
pnpm add -g firebase-tools
```

### 2. Create a new project on Firebase

[Login to Firebase Console](https://console.firebase.google.com/) and create a new empty project.

### 3. Init your project and associate with the Firebase project

```bash
pnpm frontend:deploy:init
```

Chose your newly created Firebase project from the list.
Once you're asked for a project alias, enter "default".

### 4. Deploy to Firebase

```bash
pnpm frontend:deploy
```

## Links

- [Get started with Firebase Hosting ](https://firebase.google.com/docs/hosting/quickstart)