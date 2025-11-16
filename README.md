# 🥚 Egg Analyzer X-Ray Device

<div align="center">
  
![Egg Analyzer](https://img.shields.io/badge/Version-1.0.0-blue)
![C++](https://img.shields.io/badge/C++-17-00599C?logo=cplusplus)
![License](https://img.shields.io/badge/License-MIT-green)
![Platform](https://img.shields.io/badge/Platform-Cross--Platform-lightgrey)

**A sophisticated C++ simulation of an X-ray based egg analysis device for protein, yolk, and quality assessment**

[Features](#features) • [Installation](#installation) • [Usage](#usage) • [Demo](#demo) • [Contributing](#contributing)

</div>

---

## 📋 Overview

The **Egg Analyzer X-Ray Device** is a command-line application that simulates advanced egg scanning technology used in commercial poultry operations. Using X-ray densitometry principles, this system analyzes hen eggs to provide comprehensive information about protein content, yolk composition, freshness, and quality grading.

## ✨ Features

### 🔬 Advanced Analysis Capabilities
- **Protein Content Measurement** - Calculates total protein in grams and percentage
- **Yolk Size Analysis** - Measures yolk weight and proportion
- **Freshness Detection** - Determines egg freshness based on air cell size
- **Quality Grading** - Assigns USDA-style grades (AA, A, B, C)
- **Fertility Detection** - Identifies whether eggs are fertile or infertile
- **Nutritional Breakdown** - Estimates calories, fats, and carbohydrates

### 🎨 Visual Features
- **ASCII X-Ray Visualization** - Displays internal egg structure
- **Real-time Scanning Animation** - Simulates scanning process
- **Scan History Tracking** - Maintains records of all analyzed eggs
- **Clean CLI Interface** - User-friendly menu system

### 🔧 Technical Features
- Object-oriented design with `EggAnalyzerDevice` class
- Realistic simulation using statistical models
- Cross-platform compatibility (Windows, Linux, macOS)
- No external dependencies required

## 🚀 Installation

### Prerequisites
- C++ compiler with C++11 support or higher (GCC, Clang, MSVC)
- Standard C++ library

### Build Instructions

```bash
# Clone the repository
git clone https://github.com/yourusername/egg-analyzer-xray.git
cd egg-analyzer-xray

# Compile the program
g++ -std=c++11 -o egg_analyzer egg_analyzer.cpp

# Run the application
./egg_analyzer
```

**Windows Users:**
```cmd
g++ -std=c++11 -o egg_analyzer.exe egg_analyzer.cpp
egg_analyzer.exe
```

## 💻 Usage

<img width="1371" height="494" alt="image" src="https://github.com/user-attachments/assets/53db2e82-29a3-472a-b7e5-0782d34a1667" />


### Main Menu Options

1. **Scan New Egg** - Perform a complete X-ray analysis on an egg
2. **View Scan History** - Display all previously scanned eggs
3. **Device Information** - View technical specifications
4. **Exit** - Close the application

### Sample Output

```
╔════════════════════════════════════════╗
║         ANALYSIS COMPLETE              ║
╚════════════════════════════════════════╝

Egg ID: EGG-1001
----------------------------------------
Weight:              56.00 g
Protein Content:     6.72 g (12.00%)
Yolk Size:           17.36 g
Albumen Thickness:   7.20 mm
Freshness:           Very Fresh
Quality Grade:       Grade AA
Fertility Status:    Infertile

--- NUTRITIONAL BREAKDOWN ---
Estimated Calories:  80 kcal
Fat Content:         5.32 g
Carbohydrates:       0.39 g

--- X-RAY IMAGE VISUALIZATION ---
        ░░░░░░░░░░░░░░░
      ░░░░░░░░░░░░░░░░░░░
    ░░░░░▒▒▒▒▒▒▒▒▒▒▒░░░░░░
   ░░░░▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒░░░░
  ░░░░▒▒▒▒▓▓▓▓▓▓▓▒▒▒▒▒░░░░
  ░░░▒▒▒▒▓▓▓▓▓▓▓▓▓▒▒▒▒░░░  ← Yolk (31.00%)
  ░░░▒▒▒▒▓▓▓▓▓▓▓▓▓▒▒▒▒░░░
  ░░░░▒▒▒▒▓▓▓▓▓▓▓▒▒▒▒░░░░
   ░░░░▒▒▒▒▒▒▒▒▒▒▒▒▒░░░░   ← Albumen (Protein)
    ░░░░░▒▒▒▒▒▒▒▒▒░░░░░░
```

## 🎯 Use Cases

- **Educational Tool** - Learn about egg composition and grading
- **Poultry Science** - Simulate commercial egg analysis systems
- **Food Quality Research** - Study egg quality parameters
- **C++ Learning** - Example of OOP and simulation programming

## 🏗️ Technical Architecture

### Class Structure
```cpp
class EggAnalyzerDevice {
private:
    int scanCount;
    vector<EggData> scannedEggs;
    // Analysis methods
    
public:
    void scanEgg();
    void displayResults(const EggData& egg);
    void viewHistory();
};
```

### Data Structure
```cpp
struct EggData {
    string eggId;
    double weight;
    double proteinContent;
    double yolkSize;
    double albuminThickness;
    string freshness;
    string quality;
    bool fertile;
};
```

## 📊 Simulation Accuracy

The analyzer uses realistic statistical models based on actual egg characteristics:
- **Weight Range:** 50-70 grams (typical for large eggs)
- **Protein Content:** 12-13% of total weight
- **Yolk Proportion:** 30-33% of total weight
- **Grading Standards:** Based on USDA egg grading criteria

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Ideas for Contributions
- Add GUI interface using Qt or wxWidgets
- Implement data export to CSV/JSON
- Add batch scanning mode
- Integrate real sensor data simulation
- Create unit tests
- Add multi-language support

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Your Name**
- GitHub: [@yourusername](https://github.com/yourusername)
- Email: your.email@example.com

## 🙏 Acknowledgments

- Inspired by commercial egg grading systems
- Based on poultry science research
- USDA egg grading standards

## 📸 Screenshots

### Main Menu
```
╔════════════════════════════════════════╗
║  EGG PROTEIN & YOLK ANALYZER DEVICE    ║
║       X-Ray Technology System          ║
╚════════════════════════════════════════╝

=== MAIN MENU ===
1. Scan New Egg
2. View Scan History
3. Device Information
4. Exit
```

### Scanning Process
```
► Positioning egg in chamber...
► Activating X-ray emitter...
► Capturing density map...
► Analyzing protein distribution...
► Measuring yolk composition...
► Processing data...
```

## 🔮 Future Enhancements

- [ ] Real-time data visualization with graphs
- [ ] Database integration for long-term storage
- [ ] Machine learning for defect detection
- [ ] Network capability for multi-device setups
- [ ] Mobile app companion
- [ ] REST API for integration with other systems

## 📞 Support


- GitHub: [@itsomg134](https://github.com/itsomg134)
- Twitter: [@omgedam](https://x.com/its_om_g_143?t=8I7F1GBJO6jLU1AaoQLgYQ&s=09)
- Email: omgedam123098@gmail.com
- Portfolio: [ogworks.lovable.app](https://ogworks.lovable.app)  
- LinkedIn: [Om Gedam](https://www.linkedin.com/in/om-gedam-39686432a)


Made with ❤️ and C++

</div>
