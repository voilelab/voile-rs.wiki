## Dependency

Make sure to have the following dependencies installed before proceeding with the build process:

- [Rust](https://www.rust-lang.org/) (required for the backend)
- [Yarn](https://yarnpkg.com/) (required for the frontend)

## Build

The project consists of two parts: frontend and backend. The backend requires embedding the frontend's build result.

```bash
cargo build
```

During the build process, the `build.rs` script will initiate yarn build before proceeding with the server build.

## Backend Server Development

Once the build is complete, run the backend server using the following command:

```bash
./target/debug/app
```

## Frontend Server Development

To facilitate communication between the frontend and backend, follow these steps:

Start the backend server:

```bash
./target/debug/app
```

Start the frontend server in development mode. This will handle CORS by forwarding requests from port 8080 to 3000 for paths `/api[.*]` and `/login`:

Hence the developer should start the backend server first. Then start yarn dev mode.

```
yarn dev
```

By following these steps, you ensure a seamless development environment with both the backend and frontend servers running concurrently.
