# Design-of-FIR-Filters-using-rectangular-window
#          DESIGN OF FIR DIGITAL FILTERS USING RECTANGULAR WINDOW
# AIM: 
          
  To generate design of low pass FIR digital filter using SCILAB 

# APPARATUS REQUIRED: 

  PC Installed with SCILAB 

# PROGRAM for LPF,HPF,BPF, BSF

#LPF:
~~~

clc;
clear;
close;

// FIR LOW PASS FILTER USING RECTANGULAR WINDOW

// INPUT
N = input("Enter number of samples: ");
wc_value = input("Enter cutoff frequency in pi: ");

// CUTOFF FREQUENCY
Wc = wc_value * %pi;

// SAMPLE INDEX
n = 0:N-1;

// ALPHA
alpha = (N-1)/2;

// INITIALIZE
hd = zeros(1,N);

// IDEAL LOW PASS FILTER
for k = 1:N
    x = n(k) - alpha;

    if x == 0 then
        hd(k) = Wc/%pi;
    else
        hd(k) = sin(Wc*x)/(%pi*x);
    end
end

// RECTANGULAR WINDOW
w = ones(1,N);

// FIR COEFFICIENTS
h = hd .* w;

// DISPLAY
disp("FIR LOW PASS FILTER COEFFICIENTS:");
disp(h);

// IMPULSE RESPONSE
scf(1);
subplot(2,1,1);
plot2d3(n,h);
xlabel("n");
ylabel("h(n)");
title("FIR Low Pass Filter - Impulse Response");
xgrid();

// FREQUENCY RESPONSE
M = 500;
omega = linspace(0,%pi,M);
H = zeros(1,M);

for k = 1:M
    for m = 1:N
        H(k) = H(k) + h(m)*exp(-%i*omega(k)*n(m));
    end
end

// MAGNITUDE
Hmag = abs(H);

// FREQUENCY RESPONSE PLOT
subplot(2,1,2);
plot(omega,Hmag);
xlabel("Frequency (rad/sample)");
ylabel("Magnitude");
title("FIR Low Pass Filter - Frequency Response");
xgrid();
~~~
#HPF:
~~~

clc;
clear;
close;

// FIR HIGH PASS FILTER USING RECTANGULAR WINDOW

// INPUT
N = input("Enter number of samples N: ");
wc_pi = input("Enter cutoff frequency (Wc/pi): ");

// CUTOFF FREQUENCY
Wc = wc_pi * %pi;

// SAMPLE INDEX
n = 0:N-1;

// ALPHA
alpha = (N-1)/2;

// INITIALIZE
h = zeros(1,N);

// IDEAL HIGH PASS FILTER
for k = 1:N

    x = n(k) - alpha;

    if x == 0 then
        h(k) = 1 - Wc/%pi;
    else
        h(k) = (sin(%pi*x)-sin(Wc*x))/(%pi*x);
    end

end

// RECTANGULAR WINDOW
w = ones(1,N);

// FIR COEFFICIENTS
h = h .* w;

// DISPLAY
disp("FIR HIGH PASS FILTER COEFFICIENTS:");
disp(h);

// IMPULSE RESPONSE
scf(1);
subplot(2,1,1);
plot2d3(n,h);
xlabel("n");
ylabel("h(n)");
title("FIR High Pass Filter - Rectangular Window");
xgrid();

// FREQUENCY RESPONSE
M = 500;
omega = linspace(0,%pi,M);
H = zeros(1,M);

for k = 1:M
    for m = 1:N
        H(k) = H(k) + h(m)*exp(-%i*omega(k)*n(m));
    end
end

// MAGNITUDE RESPONSE
subplot(2,1,2);
plot(omega,abs(H));
xlabel("Frequency (rad/sample)");
ylabel("Magnitude");
title("FIR High Pass Filter - Frequency Response");
xgrid();
~~~
#BPF:
~~~

clc;
clear;
close;

// FIR BAND PASS FILTER USING RECTANGULAR WINDOW

// INPUT
N = input("Enter number of samples N: ");
wc1_pi = input("Enter lower cutoff frequency (Wc1/pi): ");
wc2_pi = input("Enter upper cutoff frequency (Wc2/pi): ");

// CONVERT TO RADIANS
Wc1 = wc1_pi * %pi;
Wc2 = wc2_pi * %pi;

// SAMPLE INDEX
n = 0:N-1;

// ALPHA
alpha = (N-1)/2;

// INITIALIZE
h = zeros(1,N);

// IDEAL BAND PASS FILTER
for k = 1:N

    x = n(k) - alpha;

    if x == 0 then
        h(k) = (Wc2-Wc1)/%pi;
    else
        h(k) = (sin(Wc2*x)-sin(Wc1*x))/(%pi*x);
    end

end

// RECTANGULAR WINDOW
w = ones(1,N);

// FIR COEFFICIENTS
h = h .* w;

// DISPLAY COEFFICIENTS
disp("FIR BAND PASS FILTER COEFFICIENTS:");
disp(h);

// IMPULSE RESPONSE
scf(1);
subplot(2,1,1);
plot2d3(n,h);
xlabel("n");
ylabel("h(n)");
title("FIR Band Pass Filter - Rectangular Window");
xgrid();

// FREQUENCY RESPONSE
M = 500;
omega = linspace(0,%pi,M);
H = zeros(1,M);

for k = 1:M
    for m = 1:N
        H(k) = H(k) + h(m)*exp(-%i*omega(k)*n(m));
    end
end

// MAGNITUDE RESPONSE
subplot(2,1,2);
plot(omega,abs(H));
xlabel("Frequency (rad/sample)");
ylabel("Magnitude");
title("FIR Band Pass Filter - Frequency Response");
xgrid();
~~~
#BSF:
~~~

clc;
clear;
close;

// FIR BAND STOP FILTER USING RECTANGULAR WINDOW

// INPUT
N = input("Enter number of samples N: ");
wc1_pi = input("Enter lower cutoff frequency (Wc1/pi): ");
wc2_pi = input("Enter upper cutoff frequency (Wc2/pi): ");

// CONVERT TO RADIANS
Wc1 = wc1_pi * %pi;
Wc2 = wc2_pi * %pi;

// SAMPLE INDEX
n = 0:N-1;

// ALPHA
alpha = (N-1)/2;

// INITIALIZE
h = zeros(1,N);

// IDEAL BAND STOP FILTER
for k = 1:N

    x = n(k) - alpha;

    if x == 0 then
        h(k) = 1 - (Wc2-Wc1)/%pi;
    else
        h(k) = (sin(Wc1*x)-sin(Wc2*x))/(%pi*x);
    end

end

// RECTANGULAR WINDOW
w = ones(1,N);

// FINAL FIR COEFFICIENTS
h = h .* w;

// DISPLAY
disp("FIR BAND STOP FILTER COEFFICIENTS:");
disp(h);

// IMPULSE RESPONSE
scf(1);
subplot(2,1,1);
plot2d3(n,h);
xlabel("n");
ylabel("h(n)");
title("FIR Band Stop Filter - Rectangular Window");
xgrid();

// FREQUENCY RESPONSE
M = 500;
omega = linspace(0,%pi,M);
H = zeros(1,M);

for k = 1:M
    for m = 1:N
        H(k) = H(k) + h(m)*exp(-%i*omega(k)*n(m));
    end
end

// MAGNITUDE RESPONSE
subplot(2,1,2);
plot(omega,abs(H));
xlabel("Frequency (rad/sample)");
ylabel("Magnitude");
title("FIR Band Stop Filter - Frequency Response");
xgrid();
~~~
# OUTPUT for LPF,HPF,BPF, BSF
#LPF:
<img width="1917" height="1007" alt="image" src="https://github.com/user-attachments/assets/01a43156-6ab4-4ad7-ad95-19bd9b64e687" />
#HPF:
<img width="1917" height="1017" alt="image" src="https://github.com/user-attachments/assets/a89a1619-75f9-4d81-9e8d-e83a286dd82f" />
#BPF:
<img width="1915" height="1006" alt="image" src="https://github.com/user-attachments/assets/a2ad5ef9-8414-413b-975a-6662b061c858" />
#BSF:
<img width="1917" height="1010" alt="image" src="https://github.com/user-attachments/assets/f32291e0-396c-4b75-afeb-2f92b7c76ee4" />

# RESULT
Thus , The rectangular window was run successfully for the FIR filter
