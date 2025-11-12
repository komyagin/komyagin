flowchart TD
    A([Start]) --> B[Set N = 2^24]
    B --> C[Allocate float array: data[N]]
    C --> D[Initialize array: for i = 0..N-1, data[i] = 1.0]
    D --> E[Record start time]
    E --> F[Call processData(data, N)]
    F --> G[Record stop time]
    G --> H[Compute duration = stop - start (ms)]
    H --> I[Print execution time]
    I --> J[Delete data array]
    J --> K([End])

    subgraph S[Function: processData(pointer data, int size)]
        S1[For i = 0..size-1] --> S2[data[i] = data[i] * 2.0]
    end

    F --> S
