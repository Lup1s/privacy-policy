# Segurança de Dados para Lojas (Data Safety / App Privacy)

Última atualização: 02/10/2025

Este documento auxilia no preenchimento das seções de privacidade das lojas (Google Play e App Store).

## Coleta de dados
- Por padrão, o Recorda.Me não coleta dados pessoais do usuário.
- Todo o conteúdo (notas, categorias, anexos, imagens OCR) é processado e armazenado localmente no dispositivo.

## Tipos de dados processados localmente
- Texto das notas, categorias, tags e anexos (arquivos/imagens) — somente no dispositivo.
- Imagens para OCR — processadas localmente (nativo) ou no navegador via Tesseract.js (Web).
- Datas/horários calculados — gerados localmente por regex/parser.
- Identificadores de notificações locais — gerados localmente para agendar lembretes.

## Compartilhamento
- Não compartilhamos dados com terceiros por padrão.

## Recursos opcionais que podem envolver dados externos
- Backup/Sincronização em nuvem: quando habilitado pelo usuário (premium), notas e metadados podem ser sincronizados com um serviço de nuvem (p. ex. Firebase). Políticas do provedor aplicam-se.
- Assinaturas/Compras: quando o usuário adquire o premium (p. ex. via RevenueCat), dados técnicos de compra e recibos são processados para validação de assinatura.
- Telemetria opcional (se ativada): eventos de uso anônimos podem ser enviados para um provedor (ex.: PostHog). Essa opção pode ser desabilitada/removida.

## Finalidade das permissões
- Câmera/Galeria/Arquivos: importar imagens/arquivos para OCR e anexos nas notas.
- Notificações: alertar o usuário sobre lembretes programados.

## Segurança
- Local: os dados residem no dispositivo. Recomendamos o uso de bloqueio por senha/código/biometria do SO.
- Nuvem (opcional): o provedor usado tem seus próprios controles e certificações. Os dados são transmitidos por TLS e armazenados conforme as práticas do provedor.

## Retenção e exclusão
- Local: o usuário pode excluir notas/anexos; desinstalar o app remove os dados.
- Nuvem (opcional): o usuário poderá solicitar exclusão via mecanismos do app/contato; os dados serão removidos do provedor conforme prazos e políticas.

## Contato
- E-mail de suporte: suporte@recordame.app (exemplo). Substituir pelo seu contato oficial.

---

Observações para o preenchimento nas lojas:
- Google Play (Data Safety): “No data collected” (se mantiver apenas local); descreva permissões e deixe claro que backup/sync é opcional.
- App Store (App Privacy): marque que o app não coleta dados vinculados à identidade; descreva permissões e finalidade; explique que dados ficam no dispositivo.
