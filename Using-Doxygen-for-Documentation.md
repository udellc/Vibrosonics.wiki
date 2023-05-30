This page covers the basics of setting up and using Doxygen with the project files.

[Doxygen](https://www.doxygen.nl/) is what is currently used to document the specifics of functions and global variables in the code. Doxygen is a tool that can generate documentation as an HTML webpage from annotated/tagged code.

# Installation

Technically, the most sophisticated and powerful way to use Doxygen is from the command line. However, in-depth Doxygen knowledge is not necessary for the scope of this project, and the learning curve is significantly lower with Doxygen's Doxywizard GUI, so this page will cover the use of Doxygen with Doxywizard.

You can download and install Doxygen under the [downloads](https://www.doxygen.nl/download.html) page on the Doxygen website. Scroll down to "Sources and Binaries" for a simple executable file with its own installer. Run it and you're done!

# Doxywizard Configuration and Use

Doxygen doesn't work with the Arduino .ino files out of the box, so a small amount of configuration is needed.

In the main Vibrosonics repository, there is a file named "Doxyfile." This is a file made by Doxygen containing the Doxygen configuration settings that have been used to generate the current iteration of the documentation webpage.

* To import these settings, simply download the file, and then in Doxywizard, go to *File -> Open* and then select the Doxyfile.
* Make sure you have the desired input, working, and output directory chosen. The input and output directory will default to the working directory displayed at the top if nothing is specified. Under the "Expert" tab, you can find the INPUT path setting under the "Input" topic, and the OUTPUT_DIRECTORY setting under Project.

**Note:** The input directory is where Doxygen will be looking for the program file to document. If your working directory is where the program file is, you can leave the input setting blank.

![image](https://user-images.githubusercontent.com/63334472/236863363-5bb490d1-a2cf-43f6-98df-9a504d3234b8.png)

![image](https://user-images.githubusercontent.com/63334472/236863975-4a7c8392-38b4-437c-8b51-1565c53f55d9.png)

![image](https://user-images.githubusercontent.com/63334472/236864328-bd10c2ad-704c-4c92-82ad-5a765305caa5.png)


### Alternatively...

If, for any reason, Doxygen needs to be configured manually, these are the changes needed for it to process Arduino .ino files:

* Under the "Expert" tab, go to "Input" and find the "FILE_PATTERNS" setting. Add the .ino file extension by entering it into the box and clicking the plus symbol.

![image](https://user-images.githubusercontent.com/63334472/236866333-88384968-2899-48b8-bf39-f11dc6ff09ec.png)

* Navigate back to "Project" and scroll down until the "EXTENSION_MAPPING" setting is reached. Add the `ino=C++` map to the setting.

![image](https://user-images.githubusercontent.com/63334472/236866501-d9ebf503-9c0a-4555-8341-8bc333ab9fc4.png)

* Under "Build," enable EXTRACT_ALL and EXTRACT_STATIC.

![image](https://user-images.githubusercontent.com/63334472/236867259-8d082bd1-e24f-464e-87d4-6f33f41a9a08.png)

* Lastly, as stated before, make sure the input, working, and output directory paths are set as desired.
* At this point, it would be prudent to *File -> Save* these settings in a Doxyfile in case they need to be loaded again.

**Note:** For future reference, if some piece of the program is not being documented even with proper annotation (e.g. private class members), check these extraction settings to make sure they're being included.

Optionally, if it is not desired for Doxygen to generate LaTeX files in addition to the HTML webpage files, that option can be unchecked under *Wizard -> Output*.

Finally, to run Doxygen, go to the "Run" tab and click the "Run Doxygen" button. This will generate a file named `html` within the chosen destination directory. The contents of this folder are all of the components of the documentation webpage. The "Show HTML Output" button will open that webpage in a browser, and it is handy for quickly viewing the resulting documentation.

## Updating the Github Pages Site

The main repository contains a branch named `gh-pages`, which is configured under the repository settings to act as the source of the website files that the github page with all the code documentation is based on. To update the website, simply the push the newly generated contents of the `html` folder onto the branch.

# Basic Doxygen Annotation and Syntax

For Doxygen to parse and document the code, it must first be properly tagged. More detailed descriptions of all Doxygen syntax can be found on their [website](https://www.doxygen.nl/manual/).

## Including the File

Include this comment at the top of the file, with "fileName" swapped to the name of the file, so that Doxygen can recognize that it is to be parsed:
```
/**@file fileName.ino */
```

## Documenting Anything

Documenting any entity in Doxygen is fairly simple. All that needs to be there is a Doxygen-recognized comment syntax placed before (or after, depending on the type of comment) the function/variable/class/etc. that is being documented. The sections below will go into a few of these basic types, but in the case of wanting more options and styling choices, it is strongly recommended to visit the actual Doxygen site documentation.

![image](https://user-images.githubusercontent.com/63334472/236889596-57c36240-3e9b-4cfa-9140-8e3f5a713fac.png)


## Detailed (Block) Descriptions

A detailed description takes the form of a multi-line comment block. There are several different approved syntaxes for this, including the one shown in the code segment below. Note how it starts differently from the standard C multi-line comment through the two asterisks following the first forward slash. 

```
/**
 * Find all the major peaks in the fft spectrogram, based on the threshold and how many peaks to find
 * 
 * 
 * @param float* data
 * @return N/A
 */
```

The Doxygen output will then look like this:

![image](https://user-images.githubusercontent.com/63334472/236890920-72cde8e6-3667-4711-bc6c-b2211010052c.png)

If the same result is desired but the comment needs to go after the entity it is documenting, adding a "less than" bracket (<) after the Doxygen syntax allows for this.

```
/**<
 * Find all the major peaks in the fft spectrogram, based on the threshold and how many peaks to find
 * 
 * 
 * @param float* data
 * @return N/A
 */
```

Note that @param [description] and @return [description] can be used in function documentation to add further details to their parameters and return values. It is recommended to be consistent with how these are included to avoid potential confusion when describing functions.

## Brief (Single Line) Descriptions

Brief descriptions work the same as their longer counterparts, with only slightly different syntax. A triple front slash (///) can be used to denote a single line comment. And much in the same way, following the slashes with a "less than" bracket allows for placing the comment after the code it is documenting.

```
const uint16_t FFT_WIN_SIZE = int(FFT_WINDOW_SIZE);   ///< the windowing function size of FFT
```

![image](https://user-images.githubusercontent.com/63334472/236892376-6947d32a-83b9-4873-b56e-3fc3e0650025.png)


