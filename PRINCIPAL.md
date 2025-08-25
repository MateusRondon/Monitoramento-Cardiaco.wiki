# ❤️ Monitoramento Cardíaco – Wiki

Bem-vindo(a) à Wiki do **Monitoramento Cardíaco**!  
Aqui você encontrará todas as informações necessárias para entender, configurar e contribuir com o projeto.

---

## 📖 Sobre o Projeto
O **Monitoramento Cardíaco** é um sistema desenvolvido com **ESP32** e sensor **MAX3010x** para medir:
- Batimentos cardíacos (BPM)
- Saturação de oxigênio no sangue (SpO₂)

Além disso, o sistema permite:
- 📡 Transmissão de dados em tempo real via Wi-Fi  
- ☁️ Integração com Firebase para armazenamento e monitoramento remoto  
- 📊 Visualização de gráficos em tempo real na interface web  
- 🔒 Autenticação de usuários e perfil personalizado  

Nosso objetivo é facilitar o monitoramento da saúde de forma acessível, prática e inteligente.

---

## 🚀 Como Começar
1. **Clone o repositório**  
   ```bash
   git clone https://github.com/seu-usuario/Monitoramento-Cardiaco.git
Configure o ESP32

2. Instale o Arduino IDE

 ou PlatformIO
.

Adicione a placa ESP32 e configure as dependências.

3. Conecte os Sensores

MAX3010x → ESP32 (I2C)

Opcional: Display OLED para feedback local.

4. Configure o Firebase

Crie um projeto no Firebase.

Adicione as credenciais no código do ESP32.