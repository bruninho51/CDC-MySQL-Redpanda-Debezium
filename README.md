# Redpanda Operator - Instalação Básica

Este projeto tem como objetivo **realizar Change Data Capture (CDC)** de um banco de dados **MySQL** utilizando **Debezium Kafka Connect** integrado ao **Redpanda**, tudo orquestrado em **Kubernetes** via **Redpanda Operator**.

A configuração cria um ambiente completo de mensageria e captura de alterações, pronto para replicar eventos de banco de dados em tempo real.

---

## 🧱 Estrutura do Projeto

```
.
├── k8s
│   ├── kafka-connect
│   │   ├── config-map.yaml          # Configuração do conector Debezium MySQL
│   │   ├── deployment.yaml          # Deployment do Kafka Connect com TLS habilitado
│   │   ├── job.yaml                 # Job para criar o conector automaticamente via API REST
│   │   └── service.yaml             # Service para expor o Kafka Connect
│   └── redpanda
│       └── redpanda.yaml            # Definição do cluster Redpanda via Operator
└── README.md
```

---

## 📋 Comandos Essenciais

### 1. Adicionar Repositório Helm

```bash
helm repo add redpanda https://charts.redpanda.com
```

### 2. Atualizar Repositórios

```bash
helm repo update
```

### 3. Instalar Operator

```bash
helm upgrade --install redpanda-controller redpanda/operator \
 --namespace kafka \
 --create-namespace \
 --version v25.1.3 \
 --set crds.enabled=true
```

### 4. Aplicar Configuração do Cluster Redpanda

```bash
kubectl apply -f ./k8s/redpanda
```

Isso criará o cluster Redpanda e habilitará o **Redpanda Console**, com suporte nativo à integração de clusters de **Kafka Connect**.

---

## ⚙️ Configurar Kafka Connect

Após o Redpanda estar em execução, aplique os manifests do **Kafka Connect**:

```bash
kubectl apply -f ./k8s/kafka-connect
```

Esse comando cria:

- Um **Deployment** com a imagem `debezium/connect:3.0.0.Final`;
- Um **Service** para expor a API REST do Connect (`http://kafka-connect:8083`);
- Um **ConfigMap** com o arquivo `connector.json` (configuração do Debezium MySQL Connector);
- Um **Job** que automaticamente registra o conector via requisição HTTP (`PUT /connectors/mysql-connector/config`).

---

## 🔐 Conexão Segura (SSL/TLS)

O Kafka Connect é configurado para se comunicar com o Redpanda usando **SSL (PEM)**, utilizando o **certificado TLS gerado automaticamente pelo Operator**.
O certificado é montado no container através do Secret `redpanda-default-cert` e referenciado em todas as propriedades `ssl.truststore.location`.

Exemplo de configuração:

```yaml
CONNECT_SECURITY_PROTOCOL: "SSL"
CONNECT_SSL_TRUSTSTORE_LOCATION: "/etc/tls/certs/ca.crt"
CONNECT_SSL_TRUSTSTORE_TYPE: "PEM"
```

Isso garante que o tráfego entre **Connect** e **Redpanda** seja criptografado de ponta a ponta.

---

## 🔄 Conector MySQL (Debezium)

O conector MySQL captura mudanças no banco de dados definido em `connector.json` e as publica em tópicos Kafka (Redpanda).
Trecho da configuração:

```json
{
  "connector.class": "io.debezium.connector.mysql.MySqlConnector",
  "database.hostname": "mysql-service.orcamentos-app.svc.cluster.local",
  "database.user": "root",
  "database.password": "root",
  "topic.prefix": "orcamentos",
  "database.include.list": "orcamentos"
}
```

Cada mudança (INSERT, UPDATE, DELETE) no schema `orcamentos` é propagada para tópicos como:

```
orcamentos.<tabela>
```

---

## 🔍 Observando o Redpanda Console

O **Redpanda Console** é habilitado automaticamente e pode ser usado para:

- Visualizar tópicos e mensagens do CDC;
- Monitorar o cluster e os brokers;
- Gerenciar e inspecionar conectores Kafka Connect.

A configuração do console inclui o Kafka Connect:

```yaml
console:
  config:
    connect:
      enabled: true
      clusters:
        - name: "kafka-connect"
          url: "http://kafka-connect.kafka.svc.cluster.local:8083"
```

---

## ✅ Verificar Instalação

```bash
kubectl get pods -n kafka
```

Deve listar algo semelhante a:

```
NAME                                            READY   STATUS    RESTARTS   AGE
redpanda-0                                      2/2     Running   0          2m
redpanda-console-6d645f9bf6-xm2vn               1/1     Running   0          2m
kafka-connect-7d96d79c5d-xxxx                   1/1     Running   0          1m
create-connector-xxxxx                          0/1     Completed 0          30s
```

---

## 🗑️ Remover

Para remover o ambiente completamente:

```bash
helm uninstall redpanda-controller -n kafka
kubectl delete namespace kafka
```

---

## 🧩 Tecnologias Utilizadas

- **Redpanda Operator** → Gerencia o cluster Redpanda no Kubernetes
- **Debezium Kafka Connect** → Faz CDC do MySQL para Kafka
- **Redpanda Console** → UI para tópicos e conectores
- **Kubernetes Jobs e ConfigMaps** → Automatizam o deploy e registro do conector
- **TLS (PEM)** → Garante comunicação segura entre Connect e Redpanda
