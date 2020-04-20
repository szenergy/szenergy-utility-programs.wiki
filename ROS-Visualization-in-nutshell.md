# RQT-plot
First of all, we recommend to use it with PyQtGraph. MatPlotlib is known to be very slow when producing interactive plots. Also, on some systems (like Kubuntu) Matplotlib produces some strange errors, because of the general absence of GTK-based packages.

Install PyQtGraph, with the following command:
```bash
sudo -H pip install pyqtgraph
```
RQT-plot shall automatically detect PyQtGraph as the default visualization library.