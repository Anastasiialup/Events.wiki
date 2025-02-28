#Prerequisites
- **Node.js** (recommended LTS version)
- **MongoDB** (for database backend)
- **NPM** (for packages)

# Installation

## 1. Clone the Repository
```sh
git clone git@github.com:your-repo/event-platform.git
cd event-platform
```

## 2. Set Up the Backend
```sh
cd event-platform-service
npm install
npm run start:dev
```

## 3. Set Up the Client
```sh
cd ../event-platform-client
npm install
npm run codegen
npm run dev
```

## 4. Access the App
- **Frontend**: [http://localhost:5173/](http://localhost:5173/)
- **Backend GraphQL API**: [http://localhost:3000/graphql](http://localhost:3000/graphql)

#NeedHelp?
For support, contact: **[support@event-platform.com](mailto:support@event-platform.com)**
You can report the issue or submit an idea via **GitHub Issues**.