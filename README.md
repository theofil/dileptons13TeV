# Dileptons 13 TeV

## 1. Get the code
Either
- fork this repository on GitHub (needs a GitHub account) and clone your fork:
  ```
  git clone https://github.com/<your-account>/dileptons13TeV.git
  ```
- or download it as a zip file, https://github.com/theofil/dileptons13TeV/archive/refs/heads/main.zip, and unpack
  it (this gives the folder `dileptons13TeV-main/`).

The repository folder holds:
```
README.md
example/makePlot.C   the example analysis
skim/                the ROOT files go here (step 2); they are not tracked by git
```

## 2. Download the data
ATLAS Open Data, 2015 + 2016, √s = 13 TeV, 36.65 fb⁻¹: data and MC events with at least two leptons, in a flat ROOT
tree `events`. Run in the repository folder (public, no login needed):
```
curl -O https://theofil.web.cern.ch/files/dileptons/skim.tar.gz     # 435 MB; or: wget <same URL>
tar xzf skim.tar.gz
```
This fills the folder `skim/`, one file per sample (it also holds `index.php`, the web listing, which is not needed):

| file | sample |
|---|---|
| `data.root` | 2015 + 2016 data |
| `dy.root` | Drell–Yan Z/γ* → ee, μμ, ττ (m_ℓℓ > 10 GeV) |
| `ttbar.root` | tt̄ (at least one leptonic W) |
| `single_top.root` | single top (s-channel, t-channel, tW) |
| `vv.root` | dibosons (WW, WZ, ZZ) |
| `wjets.root` | W + jets |

The files hold every 128th event of the full sample (2,418,501 events in all). Data and MC are thinned alike, so
the MC weights are unchanged:
- data and MC are directly comparable;
- the files correspond to 36.65 / 128 = 0.286 fb⁻¹;
- full-luminosity yields are 128 × the yields of these files.

Each MC event carries its weight in the branch `kWeight` (= 1 for data). The header of `example/makePlot.C`
describes the content of the files.

## 3. Run the example
`example/makePlot.C` plots the leading-lepton pT in μμ events, data vs the stacked MC. It needs ROOT 6 (tested with
6.34; on lxplus: `source /cvmfs/sft.cern.ch/lcg/views/LCG_107/x86_64-el9-gcc13-opt/setup.sh`).

1. Set the environment variable `DILEPTONS_DATA` to the location of the ROOT files on your local disk, i.e. the
   folder `skim/` filled in step 2. Run this in the repository folder:
   ```
   export DILEPTONS_DATA=$PWD/skim     # the absolute path of skim/, e.g. /home/<user>/dileptons13TeV/skim
   ```
   It holds only in the current shell: to set it in every new shell, add this line, with the absolute path written
   out, to your shell startup file (e.g. `~/.bashrc`). `makePlot.C` reads its input from this folder, so it runs
   unchanged from `example/` or any other folder you create. If `DILEPTONS_DATA` is not set, the script looks for
   `skim/` in the folder it runs from and up to 4 folders above.
2. Run it:
   ```
   cd example
   root makePlot.C
   ```
   It takes about 15 s and writes `LeadLepPt.png` and `LeadLepPt.pdf`. The yields it prints should be
   Data 177550, MC 191621, Data/MC = 0.927. The warning "Histograms with a negative minimum" comes from negative MC
   weights in W + jets and is harmless.

The header of `makePlot.C` also shows how to compile it (`root makePlot.C++`, or g++).
