# Raft Leader Election Simulation

This project is a Go-based simulation of the leader election process in the [Raft consensus algorithm](https://raft.github.io/). It provides a hands-on demonstration of how distributed systems can elect a leader to manage a cluster, handle node failures, and maintain a quorum.

## Features

*   **Raft Leader Election:** Simulates the complete leader election process, including follower, candidate, and leader states.
*   **Dynamic Cluster Size:** Start the simulation with any number of members.
*   **Node Failure Simulation:** Dynamically "kill" members to see how the cluster responds and if it can maintain a quorum.
*   **Real-time Logging:** Verbose, real-time console output shows the state and events of each member, making it easy to follow the election process.
*   **Self-Contained:** No external dependencies are required.

## How to Run

1.  **Clone the repository:**
    ```bash
    git clone <repository-url>
    cd <repository-directory>
    ```

2.  **Run the simulation:**
    Provide the number of members you want in the cluster as a command-line argument.
    ```bash
    go run . <num_members>
    ```
    For example, to start a cluster with 5 members:
    ```bash
    go run . 5
    ```

3.  **Simulate a node failure:**
    To simulate a failure, you can kill a member using the `kill` command followed by the member's ID. The ID is the number assigned to the member when it starts (e.g., `Member 0`, `Member 1`, etc.).
    ```
    > kill <member_ID>
    ```
    For example, to kill member 3:
    ```
    > kill 3
    ```
    The simulation will end if the number of live members falls below the quorum, which is `(n/2) + 1` where `n` is the initial number of members.

## How it Works

The simulation is built around a few key concepts from the Raft algorithm:

*   **States:** Each member can be in one of three states: `Follower`, `Candidate`, or `Leader`.
    *   **Follower:** All members start as followers. They listen for heartbeats from a leader. If they don't hear one within the election timeout, they become a candidate.
    *   **Candidate:** A candidate requests votes from other members. If it gets votes from a majority of the members, it becomes the new leader.
    *   **Leader:** The leader sends heartbeats to all followers to maintain its authority.

*   **Terms:** The simulation progresses in "terms." Each term has a single leader. If a leader fails or a new election starts, the term number increases.

*   **Communication:** Members communicate using Go channels. This is used for sending heartbeats, requesting votes, and casting votes.

*   **Timeouts:**
    *   **Election Timeout:** The time a follower waits for a leader's heartbeat before starting an election. This is randomized to prevent multiple members from becoming candidates at the same time.
    *   **Heartbeat Timeout:** The interval at which a leader sends heartbeats.

## Project Structure

*   `main.go`: The entry point of the application. It initializes the members, starts their goroutines, and handles user input for killing members.
*   `member.go`: Contains the core logic for a member, including state transitions, event handling (voting, heartbeats), and the main run loop.
*   `go.mod`: Defines the Go module and its dependencies (in this case, none).