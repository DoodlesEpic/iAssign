# Experimento de Reprodução do MDL-84907

Validação prática da hipótese sobre o backup corrompido de 2026 (`error/restore_unknown_restore_type` com XMLs vazios e binários preservados em `files/`) comparando duas versões consecutivas do Moodle na série 4.4: **logo antes** (`v4.4.7`) e **logo depois** (`v4.4.8`) do patch do **MDL-84907**.

## 1. Ambiente Controlado

A imagem oficial `moodlehq/moodle-php-apache:8.3` compila o PHP com PCRE2 embutida (`10.42`), que ainda aceitava a regex antiga do Moodle. Em servidores Linux atualizados, o PHP empacotado pela distribuição usa a biblioteca **PCRE2 do sistema (10.45 ou superior)**, que passou a rejeitar o escape `\x-` sem dígito hexadecimal.

Para reproduzir exatamente esse cenário de forma isolada, foi criado `docker/Dockerfile.mdl84907` baseado em **Alpine 3.22** com:

- **PHP:** `8.3.36` (já corrigido contra PHP2Shell e com `session.upload_progress.enabled = Off`)
- **PCRE2:** `10.46 2025-08-27`
- **Banco de dados:** MariaDB `11.4`
- **Versões do Moodle testadas:**
  - **Antes do patch:** `v4.4.7` (`xml_safe_utf8()` usa `preg_replace('/[\x-\x8\xb-\xc\xe-\x1f\x7f]/is', '', $content ?? '')` na linha 263 de `backup/util/xml/xml_writer.class.php`)
  - **Depois do patch:** `v4.4.8` (`xml_safe_utf8()` usa `core_text::trim_ctrl_chars($content ?? '')`)

## 2. Curso Mock Criado (`docker/create-mock-course.php`)

Em ambas as instâncias foi criado o mesmo curso via CLI (`shortname = MAC0499_PQ`), espelhando a estrutura dos cursos de MAC110:

- **Título:** Introdução à Programação Quântica
- **Professor (`editingteacher`):** Big Brother (`bigbrother`)
- **Alunos (`student`):** Winston Smith (`winston`), Julia Dixon (`julia`) e Tom Parsons (`parsons`)
- **Estrutura:** Seção geral (fórum, página e URL) + 4 aulas temáticas com páginas (`page`), arquivos (`resource`: `resumo_aula01_qubits.txt`, `roteiro_algoritmo_grover.txt`), pasta (`folder`: `porta_hadamard.py`, `porta_cnot.py`), tarefa (`assign`: EP1) e **3 blocos do iTarefa (`mod_iassign`)** contendo **5 enunciados** (4 arquivos `.ivph` para `iVProg` e 1 arquivo `.iq` para `iQuestion` armazenados na File API) e submissões de exemplo.

## 3. Resultados Comparativos

| Aspecto avaliado | Moodle `4.4.7` (antes do MDL-84907) | Moodle `4.4.8` (depois do MDL-84907) |
| --- | --- | --- |
| PHP e PCRE2 | PHP `8.3.36` / PCRE2 `10.46` | PHP `8.3.36` / PCRE2 `10.46` |
| Execução de `admin/cli/backup.php` | Conclui com `exit=0` (`Backup completed.`), mas emite **3.872 warnings** `preg_replace(): Compilation failed: digits missing after \x` em `xml_writer.class.php:263` e `Passing null` na linha `264` | Conclui com `exit=0` e **0 warnings** |
| Tamanho do `.mbz` gerado | `12.764 bytes` | `17.883 bytes` |
| XMLs internos (178 arquivos) | **0** valores ou atributos preenchidos (100% em branco: `<moodle_release></moodle_release>`, `<course id="" contextid="">`, `<iassign id="">`) | **1.816** valores e atributos preenchidos corretamente |
| Binários reais em `files/` do `.mbz` | **9** arquivos preservados (4 `.ivph`, 1 `.iq`, 2 `.py` e 2 `.txt`), mas sem metadados em `files.xml` | **9** arquivos preservados (`5/5` exercícios do iTarefa e `4/4` recursos/pasta) com metadados íntegros em `files.xml` |
| Restauração via `admin/cli/restore_backup.php` | Falha com **`Exception - error/restore_unknown_restore_type`** | Restaura com sucesso (`Course ID 3`), recuperando **3/3 blocos iTarefa**, **5/5 enunciados** e **5/5 arquivos `.ivph`/`.iq` íntegros no `moodledata`** |

## 4. Conclusão

O experimento reproduziu ponto por ponto o comportamento observado no backup de 2026:

1. **O MDL-84907 é de fato a causa raiz** dos XMLs completamente vazios e do erro `error/restore_unknown_restore_type`. Como o `preg_replace()` falha na compilação sob PCRE2 10.45+ e retorna `null`, a linha seguinte converte o resultado em string vazia (`""`) para toda tag e todo atributo XML do backup, enquanto `backup.php` ainda finaliza com código de saída `0` e empacota os arquivos binários em `files/`.
2. **A exportação do iTarefa funciona normalmente** assim que o Moodle possui o patch do MDL-84907 (ou PCRE2 anterior a 10.45): na `v4.4.8`, todos os 5 arquivos de exercício (`.ivph` e `.iq`) foram empacotados em `files/` e restaurados de volta no `moodledata` sem nenhuma alteração adicional no código de backup do plugin.

## 5. Como Reproduzir

```bash
# Subir as duas instâncias em portas separadas
POD_NAME=iassign-mdl84907-before PORT=8081 ./docker/moodle-env.sh up 4.4.7
POD_NAME=iassign-mdl84907-after  PORT=8082 ./docker/moodle-env.sh up 4.4.8

# Criar o curso mock e gerar o backup em cada instância
podman cp docker/create-mock-course.php iassign-mdl84907-before-app:/tmp/create-mock-course.php
podman exec -u www-data iassign-mdl84907-before-app php /tmp/create-mock-course.php
podman exec -u www-data iassign-mdl84907-before-app php /var/www/html/admin/cli/backup.php --courseid=2 --destination=/tmp

podman cp docker/create-mock-course.php iassign-mdl84907-after-app:/tmp/create-mock-course.php
podman exec -u www-data iassign-mdl84907-after-app php /tmp/create-mock-course.php
podman exec -u www-data iassign-mdl84907-after-app php /var/www/html/admin/cli/backup.php --courseid=2 --destination=/tmp
```
