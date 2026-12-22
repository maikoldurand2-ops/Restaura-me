# Control_adm-restaura-me — Kit Completo para Antigravity

Este paquete contiene **todos los archivos** del proyecto personal de Google Apps Script de Maiko (`Control_adm-restaura-me`), listo para abrir, editar y desplegar con `clasp` desde **Antigravity**.

> **Idioma obligatorio del app y las planillas:** aunque esta guía está en español para Maiko, **100% de la interfaz, pestañas, encabezados, estados, mensajes y textos del app deben permanecer en portugués de Brasil (PT-BR)**.

---

## 1. IDs exactos del proyecto y planillas

| Recurso | ID exacto |
|---|---|
| **Proyecto Google Apps Script** (`Control_adm-restaura-me`) | `1wHGt7Fx6ROa_qcIzh14hCVNCwl83TGRdaToZ2Ril9k1ahSGT_HIpIRfT` |
| **Planilla Administrativa Local** (`Restaura-me - Controle Administrativo`) | `10WFOxQKClTp28s_yBYTnp5mCNWahkG3iLJIfSlvus10` |
| **Planilla Compartida Dr. Muniz** (`Agenda de Consultas – Dr. Muniz – Restaura-me`) | `1uaqzZw2vkGtwxmrxh1_jGQJ8sAyOlm7mjxaGhWo-J2M` |
| **Web App URL en uso** | `https://script.google.com/macros/s/AKfycbzHPBYmfwS-sDtEBIU2T6A48UHFbL0zMyIi25rpU9N5fqPes7STEOb1Qto9KYEG0TxfZA/exec` |

---

## 2. Archivos incluidos en este kit

| Archivo | Estado | Función |
|---|---|---|
| `Controle_adm-restaura-me.gs` | **Original intacto** | `doGet`, getters de planillas, `inicializarPlanilha`, `salvarRelatorioVisita` y funciones base |
| `Adaptador.gs` | **Original intacto** | `getDadosCompletos`, `adicionarFilaDentista`, `atualizarStatusDentista`, lectura de Agenda y Fila Dentista |
| `Sincronizacao.gs` | **Original intacto** | `salvarPaciente`, `agendarConsultaMedica`, `atualizarStatusConsulta`, sincronización segura con `Pacientes` y `Atendimentos` del Dr. Muniz |
| `ConexaoPacientes.gs` | **Original intacto** | `pacientesDaAgendaComIds_` (vincula `Cadastrados` local con `Pacientes` de la agenda del Dr. Muniz) |
| `Microarea2Import.gs` | **Nuevo módulo** | Importación de planillas Excel/CSV y Google Sheets de la Microárea 2, clasificación automática `Cadastrado` / `Eventual`, `Arquivo Morto` con historial completo, restauración e historial cronológico |
| `Index.html` | **Rediseñado** | Interfaz institucional BOMPAR / Restaura-me, filtros `Todos` / `Microárea 2 (Cadastrados)` / `Eventuais`, modal de importación con pré-visualización (`dryRun`), pestaña `Arquivo Morto` y modal de historial completo imprimible |
| `.clasp.json` | **Plantilla `clasp`** | Apunta al `scriptId` oficial del proyecto |
| `appsscript.json` | **Manifiesto V8** | Zona horaria `America/Sao_Paulo`, runtime V8 |

---

## 3. Contratos `google.script.run` preservados (13 funciones)

### Originales (NO cambiar firma ni nombre):
1. `getDadosCompletos()` — `Adaptador.gs`
2. `salvarPaciente(p)` — `Sincronizacao.gs`
3. `salvarRelatorioVisita(rel)` — `Controle_adm-restaura-me.gs`
4. `agendarConsultaMedica(ag)` — `Sincronizacao.gs`
5. `adicionarFilaDentista(item)` — `Adaptador.gs`
6. `atualizarStatusDentista(idFila, novoStatus, dataAgendada)` — `Adaptador.gs`
7. `atualizarStatusConsulta(chave, novoStatus, observacao)` — `Sincronizacao.gs`

### Nuevas de Microárea 2 y Arquivo Morto (`Microarea2Import.gs`):
8. `getDadosMicroarea2()`
9. `importarPlanilhaMicroarea2(payload)` — `{ linhas, origem, dryRun }`
10. `importarPlanilhaMicroarea2GoogleSheets(urlOuId, nomeAba, dryRun)`
11. `restaurarDoArquivoMorto(idArquivo)`
12. `getHistoricoCompletoPaciente(idPaciente, nomePaciente)`
13. `sincronizarSituacaoPaciente(idOuNome, prontuario)`

---

## 4. Reglas estrictas de planillas y columnas

1. **Planilla compartida del Dr. Muniz (`1uaqzZw2vkGtwxmrxh1_jGQJ8sAyOlm7mjxaGhWo-J2M`):**
   - **NUNCA tocar ninguna pestaña `APP_*`** (pertenecen a la app de toda la equipe).
   - **NUNCA borrar pacientes** de la pestaña `Pacientes` ni escribir en columnas de `ARRAYFORMULA` (`D2` CPF/CNS en `Agenda`).
2. **Planilla local (`10WFOxQKClTp28s_yBYTnp5mCNWahkG3iLJIfSlvus10`) — pestaña `Cadastrados`:**
   - **NUNCA mover ni alterar columnas A–N:**
     `A: ID` | `B: Nome` | `C: Data de nascimento` | `D: Idade` | `E: Sexo` | `F: CPF` | `G: Cartão Nacional de Saúde (CNS/SUS)` | `H: Nº Prontuário` | `I: Nome da mãe` | `J: Telefone` | `K: Endereço` | `L: Alertas/Observações` | `M: Passou Enfermagem?` | `N: Data Última Visita`.
   - Las 3 columnas de metadatos se agregan **después de la columna N**:
     `O: Situação Cadastro` | `P: Microárea` | `Q: Última Atualização Base`.
   - **NUNCA escribir strings vacíos (`""`) sobre datos válidos** ni sobrescribir fórmulas.
   - Toda escritura debe usar `LockService.getScriptLock()` y `SpreadsheetApp.flush()`.
3. **Nota técnica sobre `ConexaoPacientes.gs`:**
   - `getDadosCompletos()` llama a `pacientesDaAgendaComIds_(ssLocal, ssDr)`, que lee la pestaña `Pacientes` del Dr. Muniz y copia a `Cadastrados` a quien no esté allí.
   - Al archivar un paciente en `Arquivo Morto`, **no** se borra de la planilla compartida del Dr. Muniz (para no afectar al equipo), y el front-end `Index.html` filtra los registros archivados para que no reaparezcan como activos en la vista personal de Maiko.

---

## 5. Reglas de reconciliación de Microárea 2

- **Prioridad de emparejamiento:** `CPF` (dígitos) → `CNS` (dígitos) → `Nº Prontuário` → `Nome normalizado + Data de nascimento` → `Nome normalizado exato`.
- **`Eventual` → `Cadastrado`:** cualquier paciente existente sin `Nº Prontuário` (o marcado `Eventual`) que aparezca en la planilla actualizada de la Microárea 2 se promueve automáticamente a `Cadastrado`, completando `Nº Prontuário` y campos nuevos sin borrar su `ID` ni su historial.
- **`Eventual` mantenido:** quien no tiene `Nº Prontuário` y **no** aparece en la planilla de Microárea 2 sigue en `Cadastrados` como `Eventual` (no va al `Arquivo Morto`).
- **`Arquivo Morto`:** cualquier paciente que ya era `Cadastrado` y **no** aparece en la nueva planilla de Microárea 2 se mueve a la pestaña `Arquivo Morto` (creada automáticamente si no existe) con **todos sus registros de principio a fin** (`Relatórios de Visita`, `Agenda`, `Atendimentos`, `Fila de Espera Dentista`, línea de tiempo legible y respaldo JSON) y puede restaurarse en cualquier momento con `restaurarDoArquivoMorto(idArquivo)`.
- **Pré-visualización obligatoria (`dryRun: true`):** el modal muestra exactamente quién entra, quién se promueve, quién queda `Eventual` y quién va al `Arquivo Morto` antes de confirmar.

---

## 6. Identidad visual institucional BOMPAR / Restaura-me

- **Azul Navy:** `#0B2545` (oscuro `#071A31`, suave `#153864`)
- **Rojo Carmesí BOMPAR:** `#C81E25` (oscuro `#A5171D`)
- **Verde Azulado / Teal:** `#0EA5A4` (oscuro `#0B8382`)
- **Superficie / Fondo:** `#F8FAFC` | Tarjetas: `#FFFFFF` | Bordes: `#E2E8F0`
- **Tipografía:** `Plus Jakarta Sans` (títulos, marca, KPIs) + `Inter` (cuerpo, formularios, tablas)

---

## 7. Cómo desplegar con `clasp` desde Antigravity

```bash
# 1. Inicia sesión con la cuenta de Google dueña del proyecto
clasp login

# 2. Antes de subir cambios, crea un respaldo/versión en Apps Script
clasp push
clasp version "Upgrade BOMPAR/Restaura-me + Microárea 2 + Arquivo Morto"

# 3. Actualiza la implantación existente (mantiene la misma URL /exec)
clasp deploy -i AKfycbzHPBYmfwS-sDtEBIU2T6A48UHFbL0zMyIi25rpU9N5fqPes7STEOb1Qto9KYEG0TxfZA -d "BOMPAR/Restaura-me + Microárea 2"
```

---

## 8. Prompt listo para pegar en Antigravity

```text
Estoy editando mi proyecto personal de Google Apps Script "Control_adm-restaura-me" (Script ID: 1wHGt7Fx6ROa_qcIzh14hCVNCwl83TGRdaToZ2Ril9k1ahSGT_HIpIRfT), conectado a mi planilla local (10WFOxQKClTp28s_yBYTnp5mCNWahkG3iLJIfSlvus10) y a la planilla compartida del Dr. Muniz (1uaqzZw2vkGtwxmrxh1_jGQJ8sAyOlm7mjxaGhWo-J2M).

Lee primero ANTIGRAVITY_README.md en esta carpeta antes de tocar cualquier archivo.

Reglas obligatorias:
1. Mantén 100% intactos los 4 archivos .gs originales (Controle_adm-restaura-me.gs, Adaptador.gs, Sincronizacao.gs, ConexaoPacientes.gs).
2. Cualquier nueva lógica de servidor va únicamente en Microarea2Import.gs y cualquier cambio visual en Index.html.
3. Todo texto visible en la interfaz, pestañas, encabezados y mensajes debe estar en portugués de Brasil (PT-BR).
4. Mantén la identidad visual BOMPAR / Restaura-me (#0B2545, #C81E25, #0EA5A4, #F8FAFC, Plus Jakarta Sans + Inter).
5. Nunca toques pestañas APP_* del Dr. Muniz, nunca muevas las columnas A–N de Cadastrados, nunca sobrescribas fórmulas ni escribas strings vacíos sobre datos válidos, y usa siempre LockService + SpreadsheetApp.flush().
6. Antes de desplegar, valida sintaxis con node --check y muéstrame qué archivos cambiaste.
```
