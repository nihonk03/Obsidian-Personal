David

1. Activar/desactivar la visibilidad de tiendas en ventas meta.
2. Agregar la columna con el nombre de la promoción aplicada a la DB de ventas que alimenta Locker.
3. Dejar de anclar la gráfica de proyección de despacho a la semana 553, porque las proyecciones de stock mínimo de ese momento no son realistas.

4. Habilitar el nombre de la tienda, y no solo el código, en la consulta de compras de caja.
5. Agregar la cuenta y la subcuenta a la DB de despachos costeados.
6. no mapea producto despacho de presentacion_producto para costo en el caso de la naranja entera 
7. Claudia, puedes investigar con miguel porque hay 2 OC con la misma numeracion 6837


Miguel
1. Estandarizacion de herramientas
2. Ai Keyault
	2. guardar token ia por cuenta
	3. detectar veriicacion de aouth con cuentas logueadas
	4. proceso completo de codex

 
Facturacion de bolonia hecho mal 
asignacion lideres y anc sincronizados en edicion

Revisar pedido 180 en revision de conteo ciclico eliminar pendientes

MOdifcar proceso de ferias y apeturas
Despacho hacia centor de costos y no locales


MIguel
- Comandas de tripleberry y limonada con calala al seleccionar normal de azúcar indica agregar 4 1/2 onz de azúcar
- Listado de acceso a operaciones a katehrine


- incluir vasos en conteo ciclico




Nuevo número para Whatsapp Api: 76453067



Reunion katherine
- mermas
- mantenimiento
- modifcacion de estrcutura de tabla para registro de productos joshua



batidospitaya.com: ##### Ya somos mas de 5mil miembros!! por contador dinamico real
- desde panel de edicion pitaya.com


Claude
procedimiento de aprtura y cirerre de turno
instalar servicio propio de convertir voz a texto 


Edvi epndientes
- Lista de archivos que aun usan Operaioes.operativo
- Caso membresias cambiar ventas cruzadas a membresia nueva 
- Completar menu productos
- SUbir actualizacion de access 
- Busqueda de colaborador asignado a lider de respaldo en el formulario de audotiria para deduccion



- Revisar Regresa archivos de ver marcaciones nuevo 




$apiKey = Read-Host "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"


$secure = Read-Host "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" -AsSecureString
$apiKey = [Runtime.InteropServices.Marshal]::PtrToStringAuto(
    [Runtime.InteropServices.Marshal]::SecureStringToBSTR($secure))

$headers = @{
    "Authorization" = "Bearer $apiKey"
    "Content-Type"  = "application/json"
}

$models = (Invoke-RestMethod -Uri "https://api.groq.com/openai/v1/models" -Headers $headers).data |
    Where-Object { $_.id -notmatch "whisper|tts|guard|orpheus|embed" } |
    Select-Object -ExpandProperty id

Write-Host "Modelos de chat disponibles:" -ForegroundColor Cyan
$models | ForEach-Object { "  - $_" }

foreach ($m in $models) {
    $body = @{
        model      = $m
        messages   = @(@{ role = "user"; content = "Hola" })
        max_tokens = 5
    } | ConvertTo-Json -Depth 5

    try {
        $r = Invoke-WebRequest -Uri "https://api.groq.com/openai/v1/chat/completions" -Method Post -Headers $headers -Body $body -UseBasicParsing

        Write-Host ""
        Write-Host "Funciona con el modelo: $m (HTTP $($r.StatusCode))" -ForegroundColor Green
        Write-Host "--- Limites de uso ---"
        $r.Headers.GetEnumerator() |
            Where-Object { $_.Key -like "x-ratelimit*" -or $_.Key -eq "retry-after" } |
            Sort-Object Key |
            ForEach-Object { "{0,-35} {1}" -f $_.Key, ($_.Value -join "") }
        break
    }
    catch {
        $code = $_.Exception.Response.StatusCode.value__
        Write-Host "X $m -> HTTP $code : $($_.ErrorDetails.Message)" -ForegroundColor Yellow
        if ($code -eq 429) {
            Write-Host "Limite alcanzado. Espera: $($_.Exception.Response.Headers['retry-after']) s" -ForegroundColor Red
            break
        }
    }
}











$secure = Read-Host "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" -AsSecureString
$apiKey = [Runtime.InteropServices.Marshal]::PtrToStringAuto(
    [Runtime.InteropServices.Marshal]::SecureStringToBSTR($secure))

# Verificación rápida sin mostrar la key
"Longitud: $($apiKey.Length)  |  Empieza con: $($apiKey.Substring(0,4))"