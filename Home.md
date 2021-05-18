We separate the code of project into 6 parts:
* Hang(folder)
* UI(folder)
* PrimitiveGenerator
* FreeCameraEntity
* PacmanScript
* CageScript

# Hang
## Cable
## TrolleyJointBody
## Hook
## Jib
## Trolley

# UI
## HangGame
## GameUI
Here we specify the Text and make the score display on the window.

```
[SerializeField] Text m_Score;
public void ShowScore(int score)
    {
        m_Score.text = score.ToString();
    }
```

# FreeCameraEntity
# PacmanScript
# CageScript
