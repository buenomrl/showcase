[← All projects](../README.md)

# Project SPARK

Lineage 2 running on Unity 6. Client, server, infrastructure and distribution developed by one person.

![Project SPARK](../img/spark-capa.webp)

| 150 | 3,067 | 1,000 | 5 |
| :---: | :---: | :---: | :---: |
| map regions converted | effects rebuilt | characters on screen in tests | languages on the website |

[Watch the video](https://www.brdevstudio.com.br/en/project-spark) · [l2spark.com](https://www.l2spark.com)

## What was built

- **Unity 6 client.** The game world was converted region by region with custom tools: terrain, buildings, water and vegetation.
- **Effects.** A simulator follows the rules of the original particle engine, so one fix improves every effect at once.
- **Crowds.** Distant characters are animated on the GPU and updated less often. In a test with simulated networking, 1,000 characters fought in the same arena.
- **Java server.** Movement, monster pathfinding, bosses and rules tuned for the new client.
- **Launcher.** Downloads the game and updates only the files that changed.
- **Website and accounts.** Sign-up, server status and news.

## Images

| Dion | Crowd test |
| :---: | :---: |
| ![Dion in Unity 6](../img/spark-dion.webp) | ![Crowd test in the coliseum](../img/spark-batalha.webp) |
| ![Texture work](../img/spark-textura.webp) | ![1,000 characters](../img/spark-mil.webp) |

## Credits

The client evolved from **l2-unity**, shnok's open source project, and the server derives from **L2jFrozen**. Starting from them let me spend my time on what did not exist yet.

Fan project, not affiliated with NCSoft. Lineage II and its original artwork belong to NCSoft.
