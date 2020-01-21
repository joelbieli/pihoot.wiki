# Diagrams

## Sequence Diagram

### Image
![sequence_diagram](https://user-images.githubusercontent.com/34673868/72791893-621b1a80-3c38-11ea-93e9-9369ba5fd889.png)

### Code
```mermaid
    sequenceDiagram
        participant F as Frontend
        participant B as Backend
        participant P as Pi
        
        F ->>+ B: Play quiz (/api/quiz/play)
        B -->>- F: Return new game
        B ->> P: Notify about new game (queueingGames)
        loop for every player joining
            P ->>+ B: Join game(/api/game/join)
            B -->>- P: Return player with color
            B ->> F: Send players in game (/ws/game/players)
        end
        F ->> B: Start game (/api/game/start)
        loop for every question
            F ->> B: Begin question (/api/game/question/begin)
            B ->> P: Start taking answers (beginGame)
            loop for every answer
                P ->>+ B: Answer question (/api/game/question/answer)
                B -->>- P: Return whether answer was right or not
                B ->> F: Send player count (/ws/game/answers)
            end
            F ->> B: End question (/api/game/question/end)
            B ->> P: Stop taking answers (endQuestion)
            F ->>+ B: Get score (/api/game/score)
            B -->>- F: Return current score
        end
        F ->> B: End game (/api/game/end)
            F ->>+ B: Get score (/api/game/score)
            B -->>- F: Return current score
```