# Minimum window on Windows

All nine main-window destinations in navigation order. Each original is a native window capture using the repository's desktop fixture.

| Interface zoom | Client size | Display DPI | Language | Theme | Navigation |
| --- | --- | --- | --- | --- | --- |
| 100% | 309 × 312 logical pixels | 192 | en-US | Dark | Top |
| 150% | 309 × 312 logical pixels | 192 | en-US | Dark | Top |

## 100% interface zoom

![All nine pages at 100% zoom](pages-100.png)

## 150% interface zoom

![All nine pages at 150% zoom](pages-150.png)

## Original captures

| Page | 100% | 150% |
| --- | --- | --- |
| Processes | [processes · 100%](100/processes.png) | [processes · 150%](150/processes.png) |
| Performance | [performance · 100%](100/performance.png) | [performance · 150%](150/performance.png) |
| Services | [services · 100%](100/services.png) | [services · 150%](150/services.png) |
| Startup | [startup · 100%](100/startup.png) | [startup · 150%](150/startup.png) |
| Network | [network · 100%](100/network.png) | [network · 150%](150/network.png) |
| History | [history · 100%](100/history.png) | [history · 150%](150/history.png) |
| Components | [components · 100%](100/components.png) | [components · 150%](150/components.png) |
| Settings | [settings · 100%](100/settings.png) | [settings · 150%](150/settings.png) |
| About | [about · 100%](100/about.png) | [about · 150%](150/about.png) |

Windows reported a client area of 618 × 624 device pixels at 192 DPI. Each original PNG measures 622 × 626 device pixels with its window frame.
Both scales passed the native page, viewport and selected-tab inspections.

## Reproduce

Build the development executable and the capture-enabled window probe, then run the following PowerShell in the repository root.

```powershell
$pages = 'processes','performance','services','startup','network','history','components','settings','about'
foreach ($zoom in 100,150) {
    $steps = @(@{control=@{language='en-US'; theme='dark'; uiScale=$zoom; uiMotion='off'; windowMotion='off'; navPosition='top'; nativeResize=@(309,312); details='closed'}})
    foreach ($page in $pages) {
        $steps += @{control=@{page=$page}; inspect='layout'; label=$page; expect=@{page=$page; 'nativeWindow.visible'=$true; 'nativeWindow.viewportMatchesClient'=$true}; capture=$page}
    }
    $plan = @{window=@(309,312); run=@{settings=@{language='en-US'; theme='dark'; whatsNew=$false; updateCheck=$false}}; steps=$steps}
    $planPath = Join-Path $PWD "target/minimum-$zoom.json"
    [IO.File]::WriteAllText($planPath, ($plan | ConvertTo-Json -Depth 9), [Text.UTF8Encoding]::new($false))
    node scripts/ui-shots.mjs "pr225-minimum-$zoom" $planPath --language en-US --theme dark
    if ($LASTEXITCODE) { throw 'Capture failed' }
}
```

Tested executable SHA-256 `4f671c90b729e6e6783590ae416799b1b9c7d6cb73670426952af32977de6568`.
