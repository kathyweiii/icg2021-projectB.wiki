We separate the code of project into 6 parts:
* Hang(folder)
* PrimitiveGenerator
* FreeCameraEntity
* PacmanScript
* CageScript
* food

# Hang
## Cable
## TrolleyJointBody
## Hook
## Jib
## Trolley


# FreeCameraEntity
# PacmanScript
# CageScript

Here we specify the Text and make the score display on the window.

```C#
[SerializeField] Text m_Score;
public void ShowScore(int score)
    {
        m_Score.text = score.ToString();
    }
```
# food