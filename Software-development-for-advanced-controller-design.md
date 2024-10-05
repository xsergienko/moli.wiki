# Moli toolbox
A team from the Slovak University of Technology, consisting of [Bc. Sofiia Serhiienko](https://www.linkedin.com/in/sofiia-serhiienko-02983230b/?trk=opento_sprofile_details), [Ing. Juraj Holaza, PhD.](https://www.uiam.sk/~holaza/), and [doc. Ing. Juraj Oravec, PhD.](https://www.uiam.sk/~oravec/), is currently developing a compact software package that will provide users with a selection of mathematical models for advanced process control applications. 
![](https://github.com/xsergienko/moli/blob/main/wiki_images/Screenshot%202024-05-23%20010120.png)

Are you interested in exploring the capabilities of Moli, our innovative modeling toolbox? We invite you to review our [presentation](https://github.com/xsergienko/moli/blob/main/wiki_images/Moli_presentation.pdf), which showcases how this innovative tool can optimize your workflow and enhance your efficiency. 
![](https://github.com/xsergienko/moli/blob/main/wiki_images/Screenshot%202024-05-23%20100659.png)

***
## Unlocking the Power of Moli: A Comprehensive List of Methods
![](https://github.com/xsergienko/moli/blob/main/wiki_images/Screenshot%202024-05-23%20193728.png)

***
## Install Moli Toolbox
1.Download the entire [repository](https://docs.google.com/forms/d/e/1FAIpQLSfgFAwhs9C6gmldgc0PuHzwi-GYx7CW0klLNG-ke1J9o5JUNQ/viewform?vc=0&c=0&w=1&flr=0) and save it to your PC.

2.Launch MATLAB and navigate to the folder containing Moli.

3.Install the toolbox by running the 'Moli_install()' function, which allows you to access and utilize the various mathematical models and functions provided by the Moli Toolbox for your modeling needs. 
     
    Moli_install()

4.Note that 'Moli_install()' must be run each time MATLAB is started, or you can configure it to run in 'startup.m'. Here is the code to include in 'startup.m':

    tbxmanager restorepath
    addpath(genpath('C:\Users\User\Documents\MATLAB\Toolbox\Moli'))  % Replace with your folder path

## Initialization

### Clearing the MATLAB Environment

    clear all, close all, clc
Firstly, let's clear the MATLAB workspace, close all figures, and clear the command window.

### Creating a Moli Object 

    M = Moli()
The provided code instantiates an object 'M' of the class 'Moli'. 

## Moli's Methods
### Moli Models List
 
    M.getListOfModels();
Implement the getListOfModels method to scan the ModelLibrary directory and list the available models.
![](https://github.com/xsergienko/moli/blob/main/wiki_images/Screenshot%202024-10-05%20130448.png)

    M.barListOfModels;
Implement the barListOfModels method to create a bar chart showing the numbers of states, inputs, outputs with the corresponding number of models.  
![](https://github.com/xsergienko/moli/blob/main/wiki_images/Screenshot%202024-10-05%20131146.png)
### Getting the Model Name 
    modelName = M.getName
The getName method returns the string 'Moli model' as the name of the model.

### Filtering Models
#### Step-by-Step Guide to Filtering States, Inputs and Outputs 
    M.getListOfModels(1)
This method enables filtering based on states, inputs, and outputs.

Suppose you want to select a model with 2 outputs and 1 input. For these purposes, you choose outputs, and as you can see, output filtering is started.

![](https://github.com/xsergienko/moli/blob/main/wiki_images/Screenshot%202024-05-23%20110934.png)
Then, there are 5 filtering options. As mentioned, you want a model with 2 outputs. So the third option is suitable for your needs. You will then enter 2. Thus, you get a table with models that have 2 outputs.
![](https://github.com/xsergienko/moli/blob/main/wiki_images/Screenshot%202024-05-23%20110952.png)

 Now, you have 4 new options.

* If you choose the first option, you will go back a step and be able to choose a different number of outputs.
* If you choose the second option, you will return to the beginning, allowing you to choose what exactly you want to filter (states, inputs, or outputs).
* The third option starts a new round of filtering, which will be your case.
* The fourth option will allow you to complete the filtering process.

This time, you can filter states and inputs. You will select inputs. Then, you will choose the third option again and enter 1.

![](https://github.com/xsergienko/moli/blob/main/wiki_images/Screenshot%202024-05-23%20111305.png)
 Finally, you receive a model that meets your criteria.

![](https://github.com/xsergienko/moli/blob/main/wiki_images/Screenshot%202024-05-23%20111322.png)
#### Quick Selection
    T=M.getListOfModels();
    disp(T(T.Number_of_states_nx <=3, :));
By executing these lines of code, you obtain a table listing models with 3 or fewer states. Similarly, you can quickly filter models based on a different number of states, inputs, or outputs.
 
### Visual Representation of the Model 
    M.getModel('Moli_inverted_pendulum')
    figure, M.ShowPicture()
 
By running this code, a visual representation of the chosen model will be rendered, providing a graphical illustration of the model.
![](https://github.com/xsergienko/moli/blob/main/wiki_images/Screenshot%202024-05-23%20101750.png)
 ### MPC Controller Simulation: Efficient Code for System Control

    M = Moli();
    M.getListOfModels();
    M.getModel('Moli_4_tanks');
    modelLTI = M.getMPTModel();
    ctrl = MPCController(modelLTI,5);
    data = ctrl.simulate([1;1;1;1], 101);

When you have chosen the desired model, you can prepare it using the MPT Toolbox and finally use the MPC controller to regulate the system to a desired state. This requires only 6 lines of code.

    Nsim = 101;t=0:1:Nsim-1;
    figure
    subplot(2,1,1), hold on, grid on, box on
    xx = (data.X + M.dynamics.params.xs)';
 
    plot(t,xx(1:end-1,1), 'LineWidth',2, 'color',"#0072BD");
    plot(t,xx(1:end-1,2), 'LineWidth',2, 'color',"#D95319");
    plot(t,xx(1:end-1,3), 'LineWidth',2, 'color',"#EDB120");
    plot(t,xx(1:end-1,4), 'LineWidth',2, 'color',"#7E2F8E");
    
    for i = 1:4
        stairs(t, M.dynamics.params.xs(i) * ones(size(t)), '--', 'LineWidth',1.5)
    end
    legend('$x_1$', '$x_2$', '$x_3$', '$x_4$', '$x_1^s$', '$x_2^s$', ...
        '$x_3^s$', '$x_4^s$', 'Interpreter', 'latex', 'Location','east')
    title('States')
    xlim([0, Nsim-1]);
    xlabel('$t$ [s]','Interpreter', 'latex')
    ylabel('$x$ [m]','Interpreter', 'latex')
    set(gca, 'fontsize', 14.5, 'ticklabelinterpreter', 'latex')
    
    
    subplot(2,1,2),  hold on, grid on, box on
    uu = (data.U + M.dynamics.params.us)';
    stairs(t,uu(:,1), 'LineWidth',2, 'color',"#0072BD");
    stairs(t,uu(:,2), 'LineWidth',2, 'color',"#80B3FF");
    
    for i = 1:2
        plot(t, M.dynamics.params.us(i) * ones(size(t)), '--', 'LineWidth',1.5)
    end
    legend('$u_1$', '$u_2$', '$u_1^s$', '$u_2^s$', 'Interpreter', 'latex',      'Location','best')
    title('Inputs')
    xlabel('$t$ [s]','Interpreter', 'latex')
    ylabel('$u$ [m$^3$/s]','Interpreter', 'latex')
    ylim([0, 1.2]);
    set(gca, 'fontsize', 14.5, 'ticklabelinterpreter', 'latex')
    
 The code creates a figure that illustrates the outcome achieved through the application of the MPC controller.
    
![](https://github.com/xsergienko/moli/blob/main/wiki_images/Screenshot%202024-05-23%20103404.png)

Our toolbox's code will be available soon. If you can't wait to get your hands on it, scan the QR code to leave your contact information and we'll be in touch as soon as possible.

![](https://github.com/xsergienko/moli/blob/main/wiki_images/Screenshot%202024-05-23%20103712.png)