# Goals

In this lab, we want to
- see the W boson
- estimate the background from data using a control region
- determine the W boson cross-section from the event yield and the luminosity determined previously

Half of the class will work with electrons, the other half with muons. We will then compare.

# Selection strategy

We have ntuples for data and Monte Carlo events (Drell-Yann events produced with MadGraph). Using these files, one can determine the selection criterias needed to get a pure sample, keeping the efficiency high.

You will notice that it is much more difficult to get a pure sample. It is also more difficult to simulate that background, mostly driven by QCD events with leptons.
We will therefore measure the background shape in a control region (to be defined) and then do a template fit using the background shape from data on one side and the signal shape from MC on the other side.

## Selection of the W events

## Choice of the control region where to measure the background

## Determination of the cross-section

## Other studies

1. Charge ratio 
2. W mass
3. Jet multiplicity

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