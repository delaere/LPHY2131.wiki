# Goals

In this lab, we want to
- see the W boson
- estimate the background from data using a control region
- determine the W boson cross-section from the event yield and the luminosity determined previously

Half of the class will work with electrons, the other half with muons. We will then compare.

# Preparation for the lab

We have to set up the environment.

    cd CMSSW_7_1_1/src/
    cmsenv
    cd
    cd LPHY2131/analysis/labo3
    ls
    root -l

The content of the directory was already prepared by running the prepare.sh script on day 2.

# Selection strategy

We have ntuples for data and Monte Carlo events (W+ and W- events produced with MadGraph). Using these files, one can determine the selection criterias needed to get a pure sample, keeping the efficiency high.

In ROOT, start a TBRowser and open the ROOT file for data (electron or muon sample) and simulations (the delphesAnalysisW.root that you created on day 1).

    root [0] new TBrowser

While we were looking at the invariant mass for the Z, this is not possible here, as the neutrino escapes undetected. Still, by momentum conservation we can estimate the transverse component of its momentum. Using the lepton 4-vector and the missing transverse momentum, one defines the transverse mass. This variable will be used here.

    root [1] WeakBosonsAnalysis->Draw("transvMass", "nElectrons>=1")

You will notice that it is much more difficult to get a pure sample. It is also more difficult to simulate that background, mostly driven by QCD events with leptons.
We will therefore measure the background shape in a control region (to be defined) and then do a template fit using the background shape from data on one side and the signal shape from MC on the other side.

## Selection of the W events

We are looking for W bosons decaying into either one electron or one muon, plus one neutrino. How would you select such events based on the content on the ntuples produced on day1?

A natural selection will consist in asking one lepton and some missing transverse momentum. A cut on the isolation and on the Pt of the lepton might again be a good idea. Where should we cut? You can make up your mind by comparing data to Monte Carlo, interactively. Would you suggest additional cuts? What are the expected specificities of the kinematic of a W event? 

## Choice of the control region where to measure the background

As already discussed, there is an irreducible background that comes from QCD events, with leptons produced in jets or wrongly identified (fakes).

Since the background cannot easily be estimated from simulations, we propose to define a control region where it can be measured.
That control region should be 
- as similar as possible to the signal region
- as much as possible free of any signal event
Especially, as we will use the control region to derive the shape of the background for the transverse mass, the kinematics should be the same in both regions.

Given all of the above, how would you define the control region?

The fit is easily done with ROOT, but requires some familiarity with the tool. A script is provided to do the fit. It returns the main results in the console. After editing the script, simply run it by executing:

    root -l Wyield.C

Things that should be adapted in the script are:
* the binning (min/max/number of bins)
* the cuts for the signal and control regions (that you just decided)

## Determination of the cross-section

Knowing the number of selected events, after background substraction, the luminosity measured in lab2, and the selection efficiency (from MC), it is easy to get the cross-section:

    N_W = sigma * L * efficiency = N_data * Purity

    sigma = N_data * Purity / (L * efficiency)

For this, we have of course to assume that the efficiency in data and simulations are the same.
* N_data, Purity, and efficiency are given by the`Wyield.C` script.
* the luminosity is the one obtained on day 2.

* the cross-section is given by MadGraph and can be found on that local link: file:///home/cms-opendata/MG5_aMC_v2_3_3/ppNeutralCurrents/crossx.html

How does the cross-section obtained that way compare to the value obtained from MadGraph?
That one can be found on that local link: file:///home/cms-opendata/MG5_aMC_v2_3_3/ppChargedCurrents/crossx.html

## Other studies

1. What is the charge ratio between W+ and W-? Do the results depend on the charge?
2. How could we determine the W boson mass?
3. Does the jet multiplicity behave as for the Z boson studied last time? Do the results depend on the jet multiplicity?

# ROOT tricks and scripts

ROOT is a powerful but complex tool to do data analysis. Basics operations are simple and will be exemplified below, but much more advanced things can be done.
As for the previous lab, sample scripts are also provided for some of the more advanced actions, but will have to be sometimes adapted to the precise use in this lab. 
Complementary documentation can be found in a dedicated page and on the ROOT webpage.

## Plotting and filtering

Simple plotting can be performed by using the Draw method of the ROOT TTree object. It takes three arguments:
- the variable (or combination of) to draw
- the cuts used to filter the events
- the drawing options (graphical)

In the expression for the variable, one can also redirect the result in an existing histogram by using the `variable>>histoName` synthax. This is an easy way to (1) define the binning (range + number of bins) (2) have access to the resulting histogram later on in the console or in a script.

We propose that you run root in the analysis directory. Sample scripts are located in the examples directory.

Typical session:

    gROOT->LoadMacro("functions.C");
    gStyle->SetOptFit(111111);
    TFile* data_file = TFile::Open("LPHY2131tree.root");
    data_file->cd("LPHY2131analysis");
    WeakBosonsAnalysis->Draw("nJets","nElectrons==2 && ElectronsPt[0]>20")

## Fitting

We are also interested to do a fit of the Z peak with the proper analytical function. This can be done interactively using the fit tool (right click on the histogram you want to fit) but is limited to basic functions. 

Some more functions are defined in `function.C`, like the Voigt function, well suited in our case. To use it:

    TF1 *func = new TF1("myVoigt", myVoigt ,low, high,4);
    func->SetParameter(0,10.0);   func->SetParName(0,"const");
    func->SetParameter(1,90.0);   func->SetParName(1,"mean");
    func->SetParameter(2,3.0);    func->SetParName(2,"sigma");
    func->SetParameter(3,3.0);    func->SetParName(3,"gamma");
    htemp->Fit("myVoigt","LLR","SAME");

## Provided scripts

Two scripts are provided to automatize some of the analysis steps. They can be used both as tools and as examples for writing your own scripts or for interactive analysis.

###Extracting the MC scale factor from a fit to data: `Wyield.C`

That script performs the following actions:
- Fills histogram for MC and data for the chosen variable with chosen cuts.
- Fills an histogram with an estimate of the background, obtained from data in a control region.
- Fits MC to data.
- Returns the fraction of signal in data (from the fit) and the scale factor to apply to MC to get the proper normalization.

It is configured by editing the constants at the beginning of the script. You should already know about the selection cuts before using that script.

### Combined display: `makePlot.C`

That script performs the following actions:
- Fills histogram for MC and data for the chosen variable with chosen cuts.
- Does a fit of the data with a Voigt function
- Displays Data, MC and the fit in a relatively nice way.

Note that the script does not display the background contribution (if any).