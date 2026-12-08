# Multirate Signal Processing- Decimation and Interpolation
# AIM: 
          
  To perform decimation and interpolation operations on a disctrete time signal and study the spectrum using SCILAB 

# APPARATUS REQUIRED: 

  PC Installed with SCILAB 

# PROGRAM for Decimation and interpolation
~~~
clc;
clear;
close;

// MULTIRATE SIGNAL PROCESSING - DECIMATION

// Input signal
n = 0:49;
x = sin(0.2*%pi*n) + 0.5*sin(0.6*%pi*n);

// Decimation factor
M = 2;

// Original signal
disp("Original Signal:");
disp(x);

// Decimation
y = x(1:M:$);
n1 = 0:M:49;

// Display decimated signal
disp("Decimated Signal:");
disp(y);

// Plot original signal
scf(1);
clf();

subplot(2,1,1);
plot2d3(n,x);
xtitle("Original Signal","n","Amplitude");
xgrid();

// Plot decimated signal
subplot(2,1,2);
plot2d3(n1,y);
xtitle("Decimated Signal (M=2)","n","Amplitude");
xgrid();

disp("Decimation completed successfully.");


clc;
clear;
close;

// MULTIRATE SIGNAL PROCESSING - INTERPOLATION

// Input signal
n = 0:19;
x = sin(0.2*%pi*n);

// Interpolation factor
L = 2;

// Original signal
disp("Original Signal:");
disp(x);

// Interpolation by zero insertion
y = zeros(1,L*length(x));

for k = 1:length(x)
    y((k-1)*L+1) = x(k);
end

// New sample index
n1 = 0:length(y)-1;

// Display interpolated signal
disp("Interpolated Signal:");
disp(y);

// Plot original signal
scf(1);
clf();

subplot(2,1,1);
plot2d3(n,x);
xtitle("Original Signal","n","Amplitude");
xgrid();

// Plot interpolated signal
subplot(2,1,2);
plot2d3(n1,y);
xtitle("Interpolated Signal (L=2)","n","Amplitude");
xgrid();

disp("Interpolation completed successfully.");



~~~
# OUTPUT and spectrum for Decimation and interpolation
<img width="1631" height="842" alt="Screenshot 2026-12-08 202827" src="https://github.com/user-attachments/assets/93387117-2233-4029-b75b-acfaba4d9118" />

<img width="742" height="552" alt="image" src="https://github.com/user-attachments/assets/204a23de-0bd2-48c2-8a45-ddf1074b5880" />

# RESULT
