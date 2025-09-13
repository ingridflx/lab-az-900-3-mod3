# Laboratório 3 - Módulo 3 | Curso AZ-900 (DIO)

## Descrição
Este laboratório explorou *o Cloud Shell do Azure, a prática com **templates Bicep e JSON* e uma introdução ao *Azure Arc*. O objetivo é mostrar como gerenciar recursos e infraestrutura de forma automatizada e híbrida.

---

## Tópicos Abordados

### 1. Cloud Shell
- *O que é:* Um terminal online fornecido pelo Azure que permite *gerenciar recursos via CLI ou PowerShell* sem precisar instalar nada localmente.
- *Acesso:*  
  - Pode ser acessado pelo portal do Azure (ícone de Cloud Shell no canto superior).  
  - *Necessário criar uma conta de armazenamento* para persistir arquivos e scripts.
- *Benefícios:*  
  - Ambiente pronto com Azure CLI e PowerShell.  
  - Permite trabalhar com templates, scripts e automação diretamente no navegador.

---

### 2. Templates Bicep e JSON na prática
- *Objetivo:* Criar recursos do Azure usando Infrastructure as Code (IaC).  
- *Atividade prática:*  
  - Escrever e executar *templates Bicep* para criar recursos de forma simples e modular.  
  - Comparar com *templates JSON*, que são mais verbosos, mas nativos do ARM.  
- *Benefícios:*  
  - Automatização da criação de recursos.  
  - Repetibilidade e consistência.  
  - Facilidade para versionamento e documentação da infraestrutura.

---

### 3. Azure Arc
- *Objetivo:* Gerenciar recursos *fora do Azure* como se fossem recursos do Azure.  
- *Atividade prática:*  
  - Conectar servidores on-premises ou clusters Kubernetes ao portal do Azure via Arc.  
  - Aplicar políticas e monitoramento unificado usando o mesmo portal.  
- *Benefícios:*  
  - Gestão centralizada de ambientes híbridos.  
  - Aplicação de políticas e monitoramento consistentes.  
  - Integração com templates e automação via Cloud Shell.

---

## Conclusão
O laboratório mostrou como *Cloud Shell, templates Bicep/JSON e Azure Arc* trabalham juntos para permitir *gerenciamento eficiente e automatizado de recursos*, tanto na nuvem quanto em ambientes híbridos.
