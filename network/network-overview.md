
# Comandos de Rede no Linux (Zsh)

Este README reúne os principais comandos de rede usados no Linux, especialmente no shell Zsh, com exemplos práticos e casos de uso comuns. Útil para administração, troubleshooting e análise de redes.

---

## 1. `ip`

Comando moderno para manipulação de interfaces, rotas e endereços IP.

- Exibir interfaces e endereços IP:
  ```zsh
  ip addr show
  ```
- Exibir tabelas de roteamento:
  ```zsh
  ip route show
  ```
- Adicionar um endereço IP a uma interface:
  ```zsh
  sudo ip addr add 192.168.1.100/24 dev eth0
  ```
- Ativar ou desativar interface:
  ```zsh
  sudo ip link set eth0 up
  sudo ip link set eth0 down
  ```

**Caso de uso:** Verificar o IP atual e ativar/desativar interfaces.

---

## 2. `ping`

Testa a conectividade com outro host.

- Ping básico:
  ```zsh
  ping 8.8.8.8
  ```
- Ping com limite de pacotes:
  ```zsh
  ping -c 4 google.com
  ```

**Caso de uso:** Verificar se um host está acessível e medir latência.

---

## 3. `traceroute`

Mostra o caminho que um pacote percorre até o destino.

- Executar traceroute:
  ```zsh
  traceroute google.com
  ```

**Caso de uso:** Diagnosticar onde ocorrem falhas ou latência em uma rota de rede.

---

## 4. `netstat` *(substituído pelo `ss`)*

Exibe conexões de rede, tabelas de roteamento e estatísticas.

- Listar todas as conexões TCP/UDP:
  ```zsh
  netstat -tuln
  ```
- Listar conexões com processos:
  ```zsh
  sudo netstat -tulpn
  ```

**Caso de uso:** Verificar portas abertas e processos que as utilizam.

---

## 5. `ss`

Ferramenta mais moderna para exibir conexões de rede.

- Exibir conexões TCP:
  ```zsh
  ss -t
  ```
- Mostrar sockets ouvindo:
  ```zsh
  ss -tuln
  ```
- Mostrar processos:
  ```zsh
  sudo ss -tulpn
  ```

**Caso de uso:** Diagnosticar conexões e portas abertas com mais performance que netstat.

---

## 6. `curl`

Faz requisições HTTP e outras para testar serviços.

- Requisitar uma URL:
  ```zsh
  curl https://example.com
  ```
- Ver detalhes da requisição:
  ```zsh
  curl -v https://example.com
  ```
- Baixar arquivo:
  ```zsh
  curl -O https://example.com/file.zip
  ```

**Caso de uso:** Testar APIs, baixar arquivos, verificar respostas HTTP.

---

## 7. `wget`

Alternativa para baixar arquivos via HTTP, HTTPS e FTP.

- Baixar arquivo:
  ```zsh
  wget https://example.com/file.zip
  ```

---

## 8. `dig`

Consulta DNS detalhada.

- Consultar o IP de um domínio:
  ```zsh
  dig example.com
  ```
- Consultar registro MX:
  ```zsh
  dig example.com MX
  ```

**Caso de uso:** Diagnosticar problemas de resolução DNS.

---

## 9. `host`

Consulta simples de DNS.

- Consultar IP:
  ```zsh
  host example.com
  ```

---

## 10. `tcpdump`

Captura pacotes na rede para análise detalhada.

- Capturar pacotes na interface `eth0`:
  ```zsh
  sudo tcpdump -i eth0
  ```
- Salvar captura para arquivo:
  ```zsh
  sudo tcpdump -i eth0 -w captura.pcap
  ```

**Caso de uso:** Analisar tráfego, detectar problemas ou ataques.

---

## 11. `nmap`

Scanner de portas e rede.

- Escanear portas abertas no host:
  ```zsh
  nmap 192.168.1.1
  ```
- Escanear range de IPs:
  ```zsh
  nmap 192.168.1.0/24
  ```

**Caso de uso:** Auditoria de segurança e descoberta de hosts.

---

## 12. `route`

Visualizar e manipular a tabela de roteamento (menos usado hoje).

- Mostrar tabela de rotas:
  ```zsh
  route -n
  ```

---

# Dicas gerais

- Use `sudo` para comandos que requerem privilégios elevados.
- Combine comandos com pipes para análises avançadas, ex:  
  ```zsh
  ss -tuln | grep LISTEN
  ```
- Ferramentas como `ip`, `ss` e `tcpdump` são preferidas hoje em dia em vez de `ifconfig`, `netstat` e `tcpdump` legado.

---

Se quiser, posso ajudar a criar exemplos mais avançados ou scripts para automação dessas tarefas.

---
