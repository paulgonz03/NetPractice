*This project has been created as part of the 42 curriculum by paulgonz*

# NetPractice

## 📖 Description

NetPractice is a project focused on understanding small-scale networks by solving practical exercises.

The main goal is to learn how network addressing works using the TCP/IP model, including concepts such as IP addresses, subnet masks, and default gateways.

Throughout the project, you must complete 10 levels, each representing a misconfigured network that needs to be fixed in order to function properly.

This project provides a hands-on approach to learning fundamental networking concepts through interactive simulations.

## ⚙️ Instructions

### Run the interface
1. Download the project file from the intranet.
2. Extract it into a folder of your choice.
3. Run:

```bash
./run.sh
```

This will start a local web server and automatically open the interface in your browser.

### Manual alternative

If the script does not work:

```bash
python3 -m http.server 49242
```

Then open in your browser:

```bash
http://localhost:49242
```

## How to use the platform

Enter your login to use your personal configuration or use the evaluation tab to generate random configurations

For each level:

Modify the required fields to fix the network
Use:

Check again → to validate your configuration
Get my config → to download your configuration

⚠️ Important:

Before moving to the next level, you must export your configuration.

## 📤 Submission

- Complete all 10 levels
- Export 10 configuration files
- Place them in the root of your repository

Example:

- level1.json
- level2.json
- ...
- level10.json

## 📂 Repository Structure
.
- level1.json
- level2.json
- level3.json
- level4.json
- level5.json
- level6.json
- level7.json
- level8.json
- level9.json
- level10.json
- README.md

## 📚 Resources

📖 Documentation and learning materials

### Networking concepts studied

During this project, the following concepts are studied:

- TCP/IP addressing
- Subnet masks
- Default gateway
- Routing
- Switches and routers
- OSI model (network layers)
- Host communication
- Network troubleshooting

### Documentation topics

The following topics were used to choose supporting documentation and tutorials:

- TCP/IP basics
- Subnetting tutorials
- OSI model explanation
- Networking fundamentals

Recommended resources:
- https://42-fran-byte-f94097.gitlab.io/docs/netpractice/netpractice/#/
- https://learningnetwork.cisco.com/s/article/el-software-de-simulacion-de-cisco-packet-tracer
- https://www.gns3.com/

### AI usage

Artificial intelligence was used for:

- Understanding networking concepts
- Clarifying doubts about subnetting and routing
- Assisting with README writing
- Verifying some configurations

AI was not used to generate full solutions for the exercises.

## ✅ Notes

- All levels have been successfully completed
- Each configuration was exported before proceeding
- The project focuses on practical understanding of networking


