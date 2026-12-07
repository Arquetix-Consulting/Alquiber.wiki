# RPA Actualizar ITV Informe

## Dónde ver el resultado

Una vez terminado el proceso de carga de documentos, las ITV actualizadas se pueden consultar en la aplicación **Automatizacion Alquiber Facturas ITV** (Power Apps), en el menú **ITV → ITV-Albaranes**, vista **ITV- Albaranes**.

En las columnas marcadas en la imagen se ve:
- **Estación**: el texto original de la estación, tal como llegó en el documento.
- **Estacion Definitiva**: la estación del maestro que ha asignado el RPA (o `SIN_COINCIDENCIA` si no encontró una con seguridad).

<img width="800" alt="Vista ITV Albaranes" src="https://github.com/user-attachments/assets/84714abe-f71e-46a9-80f1-0b6fa066916d" />

---

## Qué hace

Este RPA (flujo de Power Automate Desktop) rellena automáticamente el campo **Estación definitiva** de los documentos de tipo **Informe ITV** en Dataverse (Alquiber).

En esos documentos, la estación ITV llega escrita a mano o copiada de un justificante, con abreviaturas, direcciones y erratas. El RPA lee ese texto, lo compara con el maestro de **Estaciones ITV** y guarda el nombre exacto de la estación correcta. Si no encuentra una estación con seguridad, escribe `SIN_COINCIDENCIA`.

Al terminar, envía un correo avisando de que el proceso ha finalizado.

## Maestro de estaciones ITV

La **Estación definitiva** sale del cruce entre dos datos:

| Origen | Dónde está | Qué aporta |
|---|---|---|
| Campo **Estación** del documento | **ITV → ITV-Albaranes** | El texto libre de la estación, tal como llegó |
| **Maestro de estaciones ITV** | **Configuración → Estaciones ITVS**, vista **Active Estaciones ITVS** | La lista oficial de estaciones: Referencia, Nombre, Ciudad, Provincia y Grupo al que pertenece |

El RPA compara el texto del campo **Estación** con todas las estaciones del maestro y escribe en **Estacion Definitiva** el **Nombre** exacto de la que mejor coincide.

<img width="800" alt="Maestro Estaciones ITVS" src="https://github.com/user-attachments/assets/d23b9fc2-1c9b-4e91-a74b-0b81cf993381" />

> 💡 Cuanto más completo esté el maestro, mejor funciona la búsqueda. Rellenar la **Ciudad** en las estaciones donde está vacía mejora el acierto.

## Diagrama del flujo

<img width="400" alt="Flujo RPA ITV" src="https://github.com/user-attachments/assets/78f7293b-b204-42e8-ae47-fa912cb6ddc7" />

> ⚠️ **Importante:** el único paso que se puede modificar es el **Script PowerShell** (búsqueda de la estación), marcado en verde en el diagrama. El resto del flujo (lectura de documentos, carga del maestro, guardado y correo) **no se debe alterar**.

## Cómo decide la estación

1. **Limpia el texto**: quita acentos, símbolos y direcciones, y amplía abreviaturas (por ejemplo, `TPTE` → `TRANSPORTE`).
2. **Reglas fijas**: si el texto contiene ciertas palabras clave (por ejemplo, `ventorro`, `olabide`, `mijas`), asigna directamente la estación asociada.
3. **Puntuación**: si no hay regla fija, puntúa todas las estaciones del maestro según las palabras que coinciden. Las palabras poco habituales pesan más y se toleran erratas de una letra.
4. **Validación**: la estación ganadora solo se acepta si el texto identifica claramente la ITV (ciudad o nombre) y el grupo (Applus, TÜV, Itevelesa…), o si ese nombre es único. Si hay dudas o empate, el resultado es `SIN_COINCIDENCIA`.

## Si una estación sale mal o sale SIN_COINCIDENCIA

- Revisar que la estación exista en el maestro (**Configuración → Estaciones ITVS**) con nombre, ciudad, provincia y grupo correctos (es la causa más común).
- Si hay una palabra que identifica siempre a esa estación, añadirla como regla fija en el script (`$reglasExcepcion`). Los cambios se hacen **solo dentro del script PowerShell**, añadiendo líneas sin modificar ni borrar las reglas que ya existen.
- Para volver a procesar un documento, vaciar su campo **Estación definitiva**: el RPA solo procesa los que están vacíos.


## Script PowerShell

~~~powershell
$respuesta = @'
%estaciones%
'@
$estacion = @'
%Estacion%
'@

# --- 0. Expandir abreviaturas habituales del texto de entrada ---
$abreviaturas = [ordered]@{
    '(?i)\btpte\b\.?' = 'TRANSPORTE'
    '(?i)\bponte\s*bora' = 'BORA'
    '(?i)(?<!santiago\W*)\btambre\b' = 'SANTIAGO TAMBRE'
}
foreach ($k in $abreviaturas.Keys) { $estacion = [regex]::Replace($estacion, $k, $abreviaturas[$k]) }

$datos = $respuesta | ConvertFrom-Json
$filas = if ($datos.PSObject.Properties.Name -contains 'value') { @($datos.value) } else { @($datos) }

$stop = @('itv','estacion','estaciones','de','del','la','las','el','los','y','sa','sau','sl','slu','cl','calle','crt','ctra','carretera','km','tlf','tif','tel','avda','poligono','pol','parcela','n')

$alias = @{ 
    baleares='mallorca'; balears='mallorca'; girona='gerona'; lleida='lerida'; ourense='orense';
    bizkaia='vizcaya'; gipuzkoa='guipuzcoa'; araba='alava'; castello='castellon'; alacant='alicante'; corunya='coruna' 
}

$patCalle = '(?i)(?<![a-z\u00e1\u00e9\u00ed\u00f3\u00fa\u00f1])(c/|calle|cl\.|avda\.?|avenida|av\.|ctra\.?|crta\.?|carretera|cha\.|camino|r[u\u00fa]a|vereda|paseo|pso\.|plaza|pza\.|ronda|traves[i\u00ed]a|pol\.?\s*ind\.?|pol\.|pol[i\u00ed]gono|urb\.|urbanizaci[o\u00f3]n|enderezo:?|azagador|carrer|cam[i\u00ed]|partida|paraje|direcci[o\u00f3]n:?)\s*[^,\d\n(;]*'

function Normalizar([string]$t) {
    if ([string]::IsNullOrWhiteSpace($t)) { return '' }
    $t = [regex]::Replace($t, '(?<=\p{Lu})(?=\p{Lu}\p{Ll})', ' ')
    $t = [regex]::Replace($t, '(?<=\p{Ll})(?=\p{Lu})', ' ')
    $t = [regex]::Replace($t, '(?<=\d)(?=\p{L})', ' ')
    $t = $t.ToLowerInvariant().Normalize([Text.NormalizationForm]::FormD)
    $t = [regex]::Replace($t, '\p{Mn}', '')
    $t = [regex]::Replace($t, '[^a-z0-9 ]', ' ')
    return ([regex]::Replace($t, '\s+', ' ')).Trim()
}

function Tokens([string]$t) {
    return @((Normalizar $t).Split(' ') | Where-Object { $_.Length -ge 3 -and $stop -notcontains $_ -and $_ -notmatch '^\d+$' } | Select-Object -Unique)
}

function TokensA([string]$t) {
    $o = New-Object System.Collections.Generic.List[string]
    foreach ($w in (Tokens $t)) {
        if ($alias.ContainsKey($w)) { $w = $alias[$w] }
        if (-not $o.Contains($w)) { $o.Add($w) }
    }
    return $o.ToArray()
}

function Colapsa([string]$w) { return [regex]::Replace($w, '(.)\1+', '$1') }

function Parecida([string]$a, [string]$b) {
    if ((Colapsa $a) -eq (Colapsa $b)) { return $true }
    if ([Math]::Abs($a.Length - $b.Length) -gt 1) { return $false }
    if ($a.Length -gt $b.Length) { $x = $a; $a = $b; $b = $x }
    $i = 0; $j = 0; $d = 0
    while ($i -lt $a.Length -and $j -lt $b.Length) {
        if ($a[$i] -eq $b[$j]) { $i++; $j++; continue }
        if (++$d -gt 1) { return $false }
        if ($a.Length -eq $b.Length) { $i++; $j++ } else { $j++ }
    }
    return (($d + ($b.Length - $j) + ($a.Length - $i)) -le 1)
}

function Valor($fila, [string]$col) {
    foreach ($n in @("$col@OData.Community.Display.V1.FormattedValue", "_$($col)_value@OData.Community.Display.V1.FormattedValue", $col)) {
        $p = $fila.PSObject.Properties[$n]
        if ($p -and $p.Value) { return [string]$p.Value }
    }
    return ''
}

function Puntos([string]$campo, [int]$peso) {
    $v = Normalizar $campo
    if ($v.Length -lt 3) { return 0 }
    $p = 0
    if ($script:textoEst.Contains(" $v ")) { $p += $peso * 2 }
    elseif ($v.Length -ge 5 -and $script:textoJunto.Contains($v.Replace(' ', ''))) { $p += $peso * 2 }
    foreach ($tok in (Tokens $v)) {
        if ($script:tokensEst -contains $tok) { $p += $peso }
    }
    return $p
}

$script:textoEst   = ' ' + (Normalizar $estacion) + ' '
$script:textoJunto = $script:textoEst.Replace(' ', '')
$script:tokensEst  = Tokens $estacion

# --- 1. EXCEPCIONES SEGURAS (Palabra clave única que resuelve ambigüedades) ---
$reglasExcepcion = @{
    'ventorro'   = 'DEKRA ITV ESPAÑA, SLU (BOADILLA DEL MONTE)' # <-- NUEVA REGLA PARA VENTORRO DEL CANO / BOADILLA
    'acero'      = 'GRUPO ITEVELESA, S.L.U. (VALLADOLID-SAN CRISTOBAL)'
    'olabide'    = 'APPLUS ITEUVE EUSKADI, S.A. (SOPELA)'
    'viladeca'   = 'TÜV Rheinland Certio, S.L.VILADECAVALLS (B03)'
    'tapiceros'  = 'ITV JARAMA S.L.'
    'cementerio' = 'TUV RHEINLAND IBERICA, S.A. (NUEVA CARTAGENA)'
    'salzillo'   = 'INSPECCIONES LA HITA, SLU (POLIGONO OESTE)'
    'oms'        = 'SGS CONSELL (PALMA - CAN CASTILLO)'
    'arasur'     = 'ATISAECAL (MIRANDA DEL EBRO)'   
    'montehermoso' = 'ITEVEBASA (MONTEHERMOSO vehículos ligeros)'  
    'eivissa'    = 'ITV CONSELL D`EIVISSA ESTACION 0703'  
    'mijas'      = 'VERIFICACIONES INDUSTRIALES DE ANDALUCIA, S.A. (LAS LAGUNAS - MIJAS)' 
    'buelna'     = 'GRUPO ITEVELESA, S.L.U. (LOS CORRALES DEL BUELNA)'
    'montenegro' = 'VERIFICACIONES INDUSTRIALES DE ANDALUCIA, S.A. (HUELVA)'
     'ceao'       = 'SUPERVISION Y CONTROL S,.A. (LUGO)'
     'alguazas'   = 'ITV LA HITA, SL (MOLINA DEL SEGURA)'
     'cugat certio' = 'TUV RHEINLAND CERTIO S.L. SANT CUGAT (B22)'  
     'sionlla'    = 'SUPERVISION Y CONTROL S,.A. (SANTIAGO/A SIONLLA)'  
     'quevedo cordoba' = 'VERIFICACIONES INDUSTRIALES DE ANDALUCIA S.A. (CORDOBA-ING. TORRES QUEVEDO)'  
}

$resultado = $null
$tokensEntrada = @(TokensA $estacion)

# Comprobamos si el texto de entrada contiene alguna de las palabras clave protegidas
foreach ($claveExcepcion in $reglasExcepcion.Keys) {
  #  if ($tokensEntrada -contains $claveExcepcion) {
  if (@($claveExcepcion.Split(' ') | Where-Object { $tokensEntrada -notcontains $_ }).Count -eq 0) {
        $resultado = $reglasExcepcion[$claveExcepcion]
        break
    }
}

# --- 2. ALGORITMO ORIGINAL DE PUNTUACIÓN (Para el resto de estaciones del catálogo) ---
if (-not $resultado) {
    $info = [System.Collections.Generic.List[PSCustomObject]]::new()
    $df = @{}
    foreach ($fila in $filas) {
        $set = [System.Collections.Generic.HashSet[string]]::new()
        foreach ($c in 'arqt_nombre','arqt_ciudad','arqt_grupoalquepertenece','arqt_provincia') {
            foreach ($w in (TokensA (Valor $fila $c))) { [void]$set.Add($w) }
        }
        foreach ($w in $set) { 
            $df[$w] = if ($df.ContainsKey($w)) { $df[$w] + 1 } else { 1 } 
        }
        $info.Add([pscustomobject]@{ Fila = $fila; Set = $set })
    }
    $totalEst = [double]$info.Count

    $principal = @(TokensA ([regex]::Replace($estacion, $patCalle, ' | ')))
    $nTok      = [Math]::Max($tokensEntrada.Count, 1)
    $pesos     = @{}

    for ($i = 0; $i -lt $tokensEntrada.Count; $i++) {
        $t = $tokensEntrada[$i]
        $f = (2 - $i / $nTok)
        if ($principal -notcontains $t) { $f *= 0.25 }
        if (-not $pesos.ContainsKey($t) -or $f -gt $pesos[$t]) { $pesos[$t] = $f }
    }

    foreach ($t in @($pesos.Keys)) {
        if ($df.ContainsKey($t) -or $t.Length -lt 6) { continue }
        foreach ($v in @($df.Keys)) {
            if ($v.Length -ge 6 -and (Parecida $t $v)) {
                $f = $pesos[$t] * 0.8
                if (-not $pesos.ContainsKey($v) -or $pesos[$v] -lt $f) { $pesos[$v] = $f }
            }
        }
    }

    $mejor = $null
    $mejorClave = $null
    $todos = [System.Collections.Generic.List[PSCustomObject]]::new()

    foreach ($e in $info) {
        $sc = 0.0
        foreach ($w in $e.Set) {
            if ($pesos.ContainsKey($w)) { $sc += [Math]::Log($totalEst / $df[$w]) * $pesos[$w] }
        }
        if ($sc -le 0) { continue }
        $fila = $e.Fila

        $frases = @(Normalizar (Valor $fila 'arqt_ciudad'))
        $par = [regex]::Matches((Valor $fila 'arqt_nombre'), '\(([^)]*)\)')
        if ($par.Count -gt 0) { $frases += (Normalizar $par[$par.Count - 1].Groups[1].Value) }
        
        foreach ($fr in $frases) {
            $ft = @(TokensA $fr)
            if ($fr.Length -lt 4 -or $ft.Count -eq 0 -or -not $script:textoEst.Contains(" $fr ")) { continue }
            $rara = $true
            foreach ($x in $ft) { if (-not $df.ContainsKey($x) -or $df[$x] -gt 3) { $rara = $false } }
            if ($rara) { $sc += 3; break }
        }
        
        # --- PRIORIDADES: 1) ITV entre parentesis  2) grupo = parte antes del parentesis ---
        $nomF = Valor $fila 'arqt_nombre'
        $iPar = $nomF.LastIndexOf('(')
        if ($iPar -gt 0) {
            $estN  = Normalizar ($nomF.Substring($iPar + 1).Split(')')[0])
            $provN = Normalizar (Valor $fila 'arqt_provincia')
            # 1) el nombre de la ITV (parentesis) aparece en el texto y no es solo la provincia
            #    (tambien escrito junto o con letras dobles: RIBARROJA = RIBA-ROJA)
            $dos = ((@(TokensA $estN) | Select-Object -First 2) -join '')
            # nombre con varias partes: "HUERCAL DE ALMERIA-LA CEPA" vale si aparecen todas las partes
            $partes = @(($nomF.Substring($iPar + 1).Split(')')[0] -split '[-/]') | ForEach-Object { Normalizar $_ } | Where-Object { $_ })
            $todas = ($partes.Count -gt 1 -and @($partes | Where-Object { -not $script:textoEst.Contains(" $_ ") }).Count -eq 0)
            if ($estN.Length -ge 3 -and $estN -ne $provN -and
                ($script:textoEst.Contains(" $estN ") -or $todas -or
                 ($estN.Length -ge 6 -and $script:textoJunto.Contains($estN.Replace(' ', ''))) -or
                 ($dos.Length -ge 6 -and (Colapsa $script:textoJunto).Contains((Colapsa $dos))))) {
                $sc += 10
                # 2) y ademas coincide el grupo (parte antes del parentesis)
                $tg = @(TokensA $nomF.Substring(0, $iPar))
                if ($tg.Count -gt 0 -and @($tg | Where-Object { $tokensEntrada -notcontains $_ }).Count -eq 0) { $sc += 2 }
            }
        }

        $sc = [Math]::Round($sc, 3)
        $pGrupo  = Puntos (Valor $fila 'arqt_grupoalquepertenece') 4
        $pNombre = Puntos (Valor $fila 'arqt_nombre') 4
        $viejo   = $pGrupo + $pNombre + (Puntos (Valor $fila 'arqt_ciudad') 2) + (Puntos (Valor $fila 'arqt_provincia') 1)
        if ($pGrupo -gt 0 -and $pNombre -gt 0) { $viejo += 10 }

        $clave = @($sc, (-$e.Set.Count), $viejo)
        $gana = $false
        if ($null -eq $mejorClave) { 
            $gana = $true 
        } else {
            for ($k = 0; $k -lt 3; $k++) {
                if ($clave[$k] -gt $mejorClave[$k]) { $gana = $true; break }
                if ($clave[$k] -lt $mejorClave[$k]) { break }
            }
        }
        if ($gana) { $mejorClave = $clave; $mejor = $fila }
        $todos.Add([pscustomobject]@{ Fila = $fila; K0 = $clave[0]; K1 = $clave[1]; K2 = $clave[2] })
    }

    # --- 3. VALIDACIÓN FINAL (AÑADIDO): la estación elegida debe coincidir en ITV y en GRUPO ---
    #     Si no coinciden, se prueba la siguiente mejor puntuada que sí cumpla; si ninguna: SIN_COINCIDENCIA
    $genericos = @('tuv','grupo','iberica','espana','inspeccion','inspecciones','tecnica','tecnicas','vehiculos','servicios','centro','centros','sociedad','estaciones')
    
    $gruposTexto = @()
    foreach ($g in @($filas | ForEach-Object { Valor $_ 'arqt_grupoalquepertenece' } | Select-Object -Unique)) {
        $tg = @(TokensA $g | Where-Object { $genericos -notcontains $_ })
        if ($tg.Count -gt 0 -and @($tg | Where-Object { $tokensEntrada -notcontains $_ }).Count -eq 0) { $gruposTexto += (Normalizar $g) }
    }
    
    function Validar($f) {
        $nomV  = Valor $f 'arqt_nombre'
        $provV = @(TokensA (Valor $f 'arqt_provincia'))
        $iP    = $nomV.LastIndexOf('(')

        # a) ITV: nombre entre paréntesis, ciudad, o (si no hay paréntesis) el propio nombre de la estación
        $itvOk = $false
        $nUsado = ''
        $nombresITV = @(Valor $f 'arqt_ciudad')
        if ($iP -gt 0) { $nombresITV += $nomV.Substring($iP + 1).Split(')')[0] }
        else { $nombresITV += ((@(TokensA $nomV) | Where-Object { $genericos -notcontains $_ -and $provV -notcontains $_ }) -join ' ') }
        # Si el paréntesis empieza por la provincia ("ZARAGOZA CIUDAD DEL TRANSPORTE"),
        # probar también sin ella ("CIUDAD DEL TRANSPORTE")
        if ($iP -gt 0) {
            $parN  = Normalizar ($nomV.Substring($iP + 1).Split(')')[0])
            $provT = Normalizar (Valor $f 'arqt_provincia')
            if ($provT -and $parN.StartsWith("$provT ")) {
                $resto = $parN.Substring($provT.Length + 1)
                if ($resto.Length -ge 6) { $nombresITV += $resto }
            }
        }
        foreach ($nI in $nombresITV) {
            $n = Normalizar $nI
            if ($n.Length -lt 3) { continue }
            $dosV = ((@(TokensA $n) | Select-Object -First 2) -join '')
            $partesV = @(($nI -split '[-/]') | ForEach-Object { Normalizar $_ } | Where-Object { $_ })
            if ($script:textoEst.Contains(" $n ") -or
                ($n.Length -ge 6 -and $script:textoJunto.Contains($n.Replace(' ', ''))) -or
                ($dosV.Length -ge 6 -and (Colapsa $script:textoJunto).Contains((Colapsa $dosV))) -or
                ($partesV.Count -gt 1 -and @($partesV | Where-Object { -not $script:textoEst.Contains(" $_ ") }).Count -eq 0)) {
                $itvOk = $true; $nUsado = $n; break
            }
        }
        if (-not $itvOk) { return $false }

        # b) GRUPO: alguna palabra propia del grupo (o de la razón social antes del paréntesis) aparece en el texto
        $antesV = if ($iP -gt 0) { $nomV.Substring(0, $iP) } else { $nomV }
        $toksG = @(@(TokensA (Valor $f 'arqt_grupoalquepertenece')) + @(TokensA $antesV) |
                   Where-Object { $genericos -notcontains $_ -and $provV -notcontains $_ } | Select-Object -Unique)
        foreach ($t in $toksG) {
            if ($tokensEntrada -contains $t -or ($t.Length -ge 5 -and $script:textoJunto.Contains($t))) { return $true }
            if ($t.Length -ge 6) { foreach ($x in $tokensEntrada) { if ($x.Length -ge 6 -and (Parecida $t $x)) { return $true } } }
        }

        # c) Sin grupo en el texto: vale si el nombre de la ITV es propio (no la provincia) y es único en el maestro
        $provNV = Normalizar (Valor $f 'arqt_provincia')
        if ($gruposTexto.Count -gt 0 -and $gruposTexto -notcontains (Normalizar (Valor $f 'arqt_grupoalquepertenece'))) { return $false }
        if ($nUsado -ne $provNV) {
            $mismos = @($filas | Where-Object {
                $nm = Valor $_ 'arqt_nombre'
                $k  = $nm.LastIndexOf('(')
                (($k -gt 0) -and ((Normalizar ($nm.Substring($k + 1).Split(')')[0])) -eq $nUsado)) -or
                ((Normalizar (Valor $_ 'arqt_ciudad')) -eq $nUsado)
            })
            if ($mismos.Count -eq 1) { return $true }
        }
        return $false
    }

    if ($mejor -and -not (Validar $mejor)) {
        # La ganadora no cumple: buscar la siguiente mejor (mismo orden del algoritmo original) que sí cumpla
        $mejor = $null
        $orden = @($todos | Sort-Object -Property @{ Expression = 'K0'; Descending = $true },
                                                  @{ Expression = 'K1'; Descending = $true },
                                                  @{ Expression = 'K2'; Descending = $true })
        $validas = @($orden | Where-Object { Validar $_.Fila })
        if ($validas.Count -gt 0) {
            $v0 = $validas[0]
            $empate = @($validas | Where-Object { $_.K0 -eq $v0.K0 -and $_.K1 -eq $v0.K1 -and $_.K2 -eq $v0.K2 } |
                        ForEach-Object { Normalizar (Valor $_.Fila 'arqt_nombre') } | Select-Object -Unique)
            if ($empate.Count -eq 1) { $mejor = $v0.Fila }
        }
    }

    $resultado = if ($mejor) { (Valor $mejor 'arqt_nombre').Trim() } else { 'SIN_COINCIDENCIA' }
}

# --- Asegurar formato final exacto del catálogo (con sus tildes y mayúsculas originales) ---
$claveFinal = Normalizar $resultado
$filaRes = $null
foreach ($fila in $filas) {
    $nom = (Valor $fila 'arqt_nombre').Trim()
    if ((Normalizar $nom) -eq $claveFinal) { $resultado = $nom; $filaRes = $fila; break }
}
$idRes = if ($filaRes) { [string]$filaRes.arqt_estacionesitvid } else { '' }

# --- Salida en JSON solo con caracteres ASCII (los acentos van como Í) para que PAD no los pierda ---
function Json([string]$s) {
    $s = $s.Replace('\', '\\').Replace('"', '\"')
    return [regex]::Replace($s, '[^\x20-\x7E]', { param($m) '\u{0:x4}' -f [int][char]$m.Value })
}
[Console]::Out.Write('{"estacion":"' + (Json $resultado) + '","id":"' + (Json $idRes) + '"}')
~~~