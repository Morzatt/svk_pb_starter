# Development Environment Setup

(Assuming you've already downloaded Pocketbase's binary and placed it in the `./server/pocketbase` path)

To start a local development enviroment first run Pocketbase's migrations to get the database schema up to date and populate it with any initial data.

`./server/pocketbase migrate up`

Then, you should install the dependencies for the SvelteKit client application. Navigate to the `client` directory and run the following commands:

`npm install` -> For installing all dependencies

--------------------------

Once Pocketbase is up to date and SvelteKit's dependencies are installed, you can start the Docker development enviroment by running the following command:

`docker compose -f docker-compose.yaml -f docker-compose.dev.yaml up`

Then, you can access Pocketbase admin panel at `http://localhost:8080/_/` and the SvelteKit application at `http://localhost:5173/`.

--------------------------

Alternatively, you can launch both applications locally without Docker, by running:

`./server/pocketbase serve --http=0.0.0.0:8080`

Which will start the server on `http://0.0.0.0:8080`
(Refer to [[https://pocketbase.io/docs/]] for more information about Pocketbase.)

`cd client`
`npm run dev`

Which will start the Sveltekit app on `http://0.0.0.0:5173/`
