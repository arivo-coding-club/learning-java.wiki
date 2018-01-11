CUI -> GUI
Player -> Computer, Local, Remote

`Tic Tac Toe` 게임은 3x3 격자에서 서로 번갈아가며 말을 놓고, 일직선으로 같은 말을 놓으면 이기는 게임입니다.
이 게임을 모델링 하려면 다양한 방법으로 할 수 있겠지만, 우리는 조금 더 멋진 틱택토를 만들기 위해 처음부터 설계를 잘 해보려고 합니다.

처음에는 텍스트 기반의 화면(까만 화면에 글자만 있는 - 꼭 까만 화면이 아닐 수도.., CUI)에서 틱택토 게임을 만들어보고,
이 후에 Java AWT나 Swing을 이용해서 코드를 재활용해서 CUI에서 GUI로 조금 더 있어보이도록 만들어 볼 거예요.

그리고 2명이 하는 게임이다 보니 나 혼자 만들고 나 혼자 테스트 하는 것보단 다른 플레이어를 넣어서 게임을 해보는 게 좋을테니
게임을 하는 플레이어의 개념을 확장해서 나혼자(Local), 컴퓨터, 네트워크를 통해 다른 사람과 플레이할 수 있는 Remote로 구분해서 만들어볼까합니다.
Local, Remote라는 용어를 썼는데 Local은 게임을 실행하고 있는 현재 컴퓨터를 의미하고, Remote는 네트워크로 연결된 컴퓨터를 의미한다고 생각하면 됩니다.

위는 앞으로 만들어볼 틱택토 게임의 큰 그림(?)을 그려본 것이고, 시작은 가볍게 CUI 기반, Local 플레이어와 플레이할 수 있도록 만들어볼 예정입니다.
말은 어려워 보이지만 아래와 같이 될 거예요.

```
Tic Tac Toe 게임을 시작합니다.

플레이 모드를 입력해 주세요
1. Local
2. Computer (아직 미지원)
3. Remote (아직 미지원)
입력: 2
Computer 모드는 아직 지원하지 않습니다.

플레이 모드를 입력해 주세요
1. Local
2. Computer (아직 미지원)
3. Remote (아직 미지원)
입력: 1
Local 모드를 시작합니다.

1번 플레이어의 이름을 입력해 주세요: queen
2번 플레이어의 이름을 입력해 주세요: king

|   |   |   |
|   |   |   |
|   |   |   |

queen 님 차례입니다. 좌표를 입력해 주세요: 1,1
| O |   |   |
|   |   |   |
|   |   |   |

king 님 차례입니다. 좌표를 입력해 주세요: 2, 2
| O |   |   |
|   | X |   |
|   |   |   |

...

| O | X | X |
| O | X |   |
| O | O |   |
queen 님이 이겼습니다.
```

Tic Tac Toe 를 본격적으로 시작하기 전에 연습 문제
1. 클래스 모델링
- 2차원 좌표
```
public class Position {
  private int x;
  private int y;
}
```

- 플레이어 인터페이스
```
public interface Player {
  void setName();
  String getName();
  boolean isReady();
  Position play();
}
```

- 로컬 플레이어 클래스
public class LocalPlayer implements Player {

}


```
public class Game {

}
```

```
public class Piece {

}

public class Board {

}
```
1. 3x3 배열을 출력해보기
1. Parsing
글자로만 구성되어 있는 텍스트 데이터를 읽어서 의미 있는 데이터로 만드는 것을 Parse 라고 합니다.
