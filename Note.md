# DB Object Schema

## Backend
OAuth logic:
- User Object with a User DB
```TypeScript
export interface User {
  id: string;
  name: string;
  password: string;
  hashPW: string;
  friendslist: string
}
```
## Frontend

## Game Logic

### Combat
```TypeScript
export interface Player {
  name: string;
  class: string;
  abilities: Ability[];
  hp: number;
  maxHp: number;
  mp: number;
  maxMp: number;
  statusEffects: string[];
}

export interface Ability {
  name: string,
  description: string,
  damageType: string,
  damageMultiplier: string;
}
```
