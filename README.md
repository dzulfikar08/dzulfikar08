### Hi, I'm Dzulfikar 👋

Industrial software engineer in Malang, Indonesia. I build the software that
sits between plant equipment and the people who run it: SCADA, MES,
maintenance and industrial protocol tools, mostly in Rust and TypeScript.

By day I'm a Solution Engineer at [OpexCG](https://opexcg.com), delivering MES
and maintenance systems to manufacturing plants. Outside of that I build
[Voltrus](https://voltrus.id), an open-core industrial software suite.

### What I'm building

- **[Voltrus SCADA](https://github.com/VoltrusID/voltrus-scada)**: a self-hosted
  SCADA in a single Rust binary. Modbus, OPC UA, S7, EtherNet/IP, MQTT; a
  compressed historian, alarms, a 2D/3D HMI, a flow engine, and an MCP server
  for AI agents. AGPL-3.0 core.
- **[Voltrus Explorers](https://github.com/VoltrusID/voltrus-explorers)**:
  desktop and mobile tools for industrial protocols: Modbus Poll, BACnet,
  DNP3, EtherNet/IP, S7, OPC UA, MQTT, SECS/GEM, MTConnect/FOCAS. Native Rust
  protocol stacks, some of them on the App Store.
- **[OpexMX](https://mx.opexcg.com)** (at OpexCG): a CMMS for plant
  maintenance teams. Work orders, preventive maintenance, spare parts, an
  Android app for technicians, and ISO 20816 vibration alerts.
- **[OpexFlow](https://flow.opexcg.com)** (at OpexCG): an industrial edge
  connector in Rust. Reads machines over Modbus, OPC UA, EtherNet/IP, MQTT and
  FANUC FOCAS, buffers in SQLite, and pushes to the cloud; one binary that runs
  on a Raspberry Pi.
- **[Opex AIO](https://aio.opexcg.com)** (at OpexCG): one multi-tenant
  workspace for project delivery and support: helpdesk, PMO, timesheets, CRM
  and expenses, on Cloudflare Workers and D1.

### Other open source

- [rust-red](https://github.com/dzulfikar08/rust-red): Node-RED reimplemented in Rust
- [JoyoFit](https://github.com/dzulfikar08/joyofit): an open Android companion
  for Huawei watches, syncing over Bluetooth with your data kept on your phone
- [JoyoRogo](https://github.com/dzulfikar08/joyorogo): an AI weight-loss
  companion that counts calories from photos of Indonesian food
- [JoyoArto](https://github.com/dzulfikar08/joyoarto): family finance from bank
  and e-wallet e-statements, with an MCP server so you can ask Claude about it;
  AGPL, self-hostable
- [Kantor](https://github.com/dzulfikar08/kantor): a native office suite for
  Linux in Rust on GPUI: Sheets (`.xlsx`), Docs (`.docx`) and Slides (`.pptx`)
  in one binary, with an MCP server so AI agents can edit open documents
- [rustune](https://github.com/dzulfikar08/rustune): a terminal music player

### Writing

Labs I build to test a design, written up with the numbers on
[dzulfikar.com/articles](https://dzulfikar.com/articles/):

- **[Sensor lab](https://dzulfikar.com/articles/series/sensor-lab/)**: a NestJS
  and MongoDB ingest for battery-free sensors, measured; MQTT, RabbitMQ and
  Kafka in front of the same code, and Kafka on into Flink
  ([repo](https://github.com/dzulfikar08/nestjs-mongodb-sensor-lab))
- **[OEE lab](https://dzulfikar.com/articles/series/oee-lab/)**: OEE for 200
  simulated machines, then many plants, TLS, offline installs and failover
  ([repo](https://github.com/dzulfikar08/oee-lab))
- **[Grid control centre lab](https://dzulfikar.com/articles/series/grid-lab/)**:
  a small EMS/ADMS-style control centre on Kubernetes, and what broke when I
  measured it ([repo](https://github.com/dzulfikar08/control-centre-infra-lab))
- **[Factory systems](https://dzulfikar.com/articles/series/manufacturing-it/)**:
  how MES, ERP and a template for every site fit together
- **[WinCC OA](https://dzulfikar.com/articles/series/winccoa/)**: presales
  demos, ISA-101 screens and an OEE floor on Siemens WinCC OA
- **[My first upstream QEMU patch](https://dzulfikar.com/articles/qemu-ctucan-first-upstream-patch/)**:
  a CAN FD controller bug found while building an edge Linux device
  ([repo](https://github.com/dzulfikar08/edge-yocto-lab))

### Work with

**Industrial:** Modbus, OPC UA, Siemens S7, EtherNet/IP, MQTT, BACnet, DNP3 ·
SCADA/HMI, historians, alarm management, OEE, MES<br>
**Languages:** Rust, TypeScript<br>
**Platforms:** React, Tauri, GPUI, Node/Bun, SQLite, PostgreSQL, SQL Server,
Cloudflare Workers, AWS, Azure

### Contact

[LinkedIn](https://linkedin.com/in/dzulfikar-ats-tsauri) ·
[dzulfikar.com](https://dzulfikar.com) ·
[dzulfikar.at@gmail.com](mailto:dzulfikar.at@gmail.com)

Open to collaboration on industrial software and to remote engineering roles.
