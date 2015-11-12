# Goals

In this lab, we want to 
- see the Z boson
- measure the mass and width; understand the limitations of the approach
- determine the purity (estimate the background)
- determine the luminosity, from the number of Z events observed
- study the jet multiplicity if these events, and compare to MC predictions

Half of the class will work with electrons, the other half with muons. We will then compare.

# Selection strategy

## Selection of the Z events

(2 isolated leptons of same flavor; Pt cut. Sth else? MET veto? #jets? )

## Determination of the purity

(template fit with some background model)

# ROOT tricks and scripts

ROOT is a powerful but complex tool to do data analysis. Basics operations are simple and will be exemplified below, but much more advanced things can be done.
Sample scripts are also provided for some of the more advanced actions, but will have to be sometimes adapted to the precise use in this lab. 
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

###Extracting the MC scale factor from a fit to data

### Combined display