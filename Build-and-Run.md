Build and run instructions. Make instructions for use with OR without Docker.

# Build and Run Without Docker
Ensure cmake is installed (cmake --version). If not, run (sudo apt install cmake).
<br>From project root-><br>

    cd cpp
    mkdir build && cd build
    cmake .. && make
    cd ..
    ./scripts/run/sample_run.sh
    

<br>


# Build and Run With Docker
## Running with Docker script
From project root-><br>

    ./scripts/run/docker_run.sh

<br>
## Running without Docker script
From project root-><br>

    ```
    docker build -f docker/Dockerfile -t main_image .
    docker run --rm main_image
    ```

<br>