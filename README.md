<p align="center">
  <img src="./assets/banner.png" alt="Profile Banner" width="100%" />
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=USERNAME_KAMU&style=for-the-badge&color=1f2937" alt="Profile views" />
</p>

```ts
interface PlayerProfile {
  role: string;
  university: string;
  platform: string[];
  mains: {
    pc: string[];
    mobile: string[];
  };
  playstyle: string;
  currentQuest: string;
}

const playerOne: PlayerProfile = {
  role: "Informatics Student & Builder",
  university: 'UPN "Veteran" Yogyakarta',
  platform: ["Windows PC (SSD + USB 3.0 HDD)", "Mobile"],
  mains: {
    pc: ["Tekken"],
    mobile: ["Mobile Legends", "Free Fire"],
  },
  playstyle: "Skill-based, fast execution, zero pay-to-win patience",
  currentQuest: "JARVIS MVP (Python + SQLite)",
};

console.log(`GGWP — ${playerOne.currentQuest}`);
