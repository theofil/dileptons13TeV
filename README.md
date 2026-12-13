# Dileptons 13 TeV

## 1. Get the code
Either
- fork this repository on GitHub (needs a GitHub account) and clone your fork:
  ```
  git clone https://github.com/<your-account>/dileptons13TeV.git
  ```
- or download it as a zip file, https://github.com/theofil/dileptons13TeV/archive/refs/heads/main.zip, and unpack
  it (this gives the folder `dileptons13TeV-main/`). On Linux this can be done with `unzip`:
  ```
  unzip dileptons13TeV-main.zip
  ```

The repository folder holds:
```
README.md
init.source               sets DILEPTONS_DATA to skim/ (step 3)
example/muPt/makePlot.C   the example analysis
skim/                     the ROOT files go here (step 2); they are not tracked by git
```

## 2. Download the data
ATLAS Open Data, 2015 + 2016, √s = 13 TeV, 36.65 fb⁻¹: data and MC events with at least two leptons, in a flat ROOT
tree `events`. The files are public (no login needed). To download and unpack them, run these two commands
```
curl -O https://theofil.web.cern.ch/files/dileptons/skim.tar.gz
tar xzf skim.tar.gz
```
in the main repository folder, i.e. the folder you got in step 1, which holds these files and subfolders:
```
dileptons13TeV/        (dileptons13TeV-main/ if you downloaded the zip file)
├── README.md
├── init.source
├── example/
│   └── muPt/
│       ├── makePlot.C
│       ├── muPt.pdf
│       └── muPt.png
└── skim/
    └── README.md
```
`tar xzf skim.tar.gz` unpacks the folder `skim/` of the archive onto the folder `skim/` above, so the ROOT files
should end up inside `skim/`. Check this after unpacking:
```
ls skim/*
```
This should list the six ROOT files of the table below, one file per sample, together with `skim/README.md` (from
the repository) and `skim/index.php` (the web listing, from the archive, not needed). Once this is verified, the
archive is no longer needed and should be deleted to save space (435 MB):
```
rm skim.tar.gz
```
The six samples:

| file | sample |
|---|---|
| `data.root` | 2015 + 2016 data |
| `dy.root` | Drell–Yan Z/γ* → ee, μμ, ττ (m_ℓℓ > 10 GeV) |
| `ttbar.root` | tt̄ (at least one leptonic W) |
| `single_top.root` | single top (s-channel, t-channel, tW) |
| `vv.root` | dibosons (WW, WZ, ZZ) |
| `wjets.root` | W + jets |

The files hold every 128th event of the full sample: 2,418,501 events in the six files together (1,322,213 data and
1,096,288 MC events), out of 309,567,826 (309.6 million) in the full sample, also data and MC together
(169,243,249 data and 140,324,577 MC events). The full sample (57 GB) is not publicly available; it could be
considered at a second stage, once experience has been gained with these files. Data and MC are thinned alike, so
the MC weights are unchanged:
- data and MC are directly comparable;
- the files correspond to 36.65 / 128 = 0.286 fb⁻¹;
- full-luminosity yields are 128 × the yields of these files.

Each MC event carries its weight in the branch `kWeight` (= 1 for data). The header of `example/muPt/makePlot.C`
describes the content of the files.

## 3. Run the example
`example/muPt/makePlot.C` plots the leading-lepton pT in μμ events, data vs the stacked MC. It needs ROOT 6
(tested with 6.34; on lxplus: `source /cvmfs/sft.cern.ch/lcg/views/LCG_107/x86_64-el9-gcc13-opt/setup.sh`).

1. Set the environment variable `DILEPTONS_DATA` to the location of the ROOT files on your local disk, i.e. the
   folder `skim/` filled in step 2. The file `init.source` does this; in the repository folder, with the bash shell,
   run
   ```
   source init.source
   ```
   It contains
   ```
   export DILEPTONS_DATA=$PWD/skim     # the absolute path of skim/, e.g. /home/<user>/dileptons13TeV/skim
   ```
   With the csh shell, the command is instead
   ```
   setenv DILEPTONS_DATA $PWD/skim
   ```
   In that case replace the contents of `init.source` with this csh command (it is in the file, as a comment).
2. Run it:
   ```
   cd example/muPt
   root makePlot.C
   ```
   It takes about 15 s and writes `muPt.png` and `muPt.pdf`. The yields it prints should be
   Data 177550, MC 191621, Data/MC = 0.927. The warning "Histograms with a negative minimum" comes from negative MC
   weights in W + jets and is harmless.

   If all is successful, a window with this plot pops up (the same as
   [example/muPt/muPt.png](https://github.com/theofil/dileptons13TeV/blob/main/example/muPt/muPt.png)):

   ![leading muon pT in μμ events, data vs MC](example/muPt/muPt.png)
3. Verify that the compiled versions also work, still in `example/muPt`:
   - compiled by ROOT (ACLiC): ROOT compiles `makePlot.C` with the C++ compiler, then runs it:
     ```
     root makePlot.C++
     ```
   - compiled as a standalone program with the C++ compiler ROOT was built with (`root-config --cxx`; `g++` on
     Linux), then run:
     ```
     `root-config --cxx` makePlot.C -o makePlot.exe `root-config --glibs --cflags`
     ./makePlot.exe
     ```
   Check that both compilations succeed without errors, and that both runs print the same yields as in step 2 and
   write the same plot. On macOS, if standard headers such as `algorithm` are still not found, install or update
   the Xcode Command Line Tools: `xcode-select --install`.
