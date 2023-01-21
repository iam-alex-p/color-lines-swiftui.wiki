# Color Lines
**Color Lines** is a simple yet funny board game.

The goal is to stay in the game as long as possible by building horizontal, vertical or diagonal lines of five or more balls of the same color in order to make these balls disappear.

Sounds simple, doesn’t it? But the challenge is that three new balls of random color are added after each turn when same-colored line was not formed.

## **Rules**
* Field size is 9x9
* The goal is to build horizontal, vertical or diagonal lines of five or more balls of the same color
* In order to build the line, a player can move one ball per turn if there is horizontal or vertical path exists between two points
* Player earns points after each move when same-colored line of at least five balls was formed
* Points are earned based on the formula: _**(n - 5 + 1) * n**_ where _**n**_ - amount same-colored balls in assembled line
* Each turn when line is not formed, three new balls of random color are added to the field
* Game is over when there are no free squares on the field left

## **Features**
* Written in Swift & SwiftUI
* Ball movements are animated
* Player can revert the last move if same-colored line was not formed after the turn
* Balls which will appear after next unsuccessful turn are shown above the field
* Works both with Dark & Light Modes

## **Requirements**
* Works on iPads and iPhones
* Minimum OS version is iPadOS 16.0 or iOS 16.0

## **Screenshots:**
![Screenshot - Light](https://user-images.githubusercontent.com/122329267/213590189-8441b87d-0350-464a-9d27-0bebba9ee45a.png)

![Screenshot - Dark](https://user-images.githubusercontent.com/122329267/213590213-28b546c6-ace7-438a-956b-130b6eee0604.png)
