Um estado, ou estado de jogo, é o conjunto de todas as informações sobre os objetos no campo de futebol. Esse pacote é enviado pelo VSS-Vision e pelo VSS-Simulator.

### Modelo
```cpp
namespace vss {
    class State {
    public:
        State();
        State(Ball ball, std::vector<Robot> teamBlue, std::vector<Robot> teamYellow);

        friend std::ostream& operator<<(std::ostream& os, const State& state);

        Ball ball;
        std::vector<Robot> teamBlue;
        std::vector<Robot> teamYellow;
    };
}
```

### Obtendo um estado

### Enviando um estado