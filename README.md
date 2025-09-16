# Solar Wind Insurance System

A parametric insurance platform for renewable energy producers covering weather-related output shortfalls with automated compensation powered by blockchain technology.

## Overview

The Solar Wind Insurance System provides automated insurance coverage for renewable energy producers (solar and wind farms) against weather-related production shortfalls. Using real-time weather data and energy production monitoring, the system automatically calculates and disburses compensation when energy output falls below predefined thresholds due to adverse weather conditions.

## Key Features

### 🌤️ Weather Data Integration
- Real-time solar irradiance monitoring
- Wind speed and direction tracking  
- Automated weather data validation
- Historical weather pattern analysis

### ⚡ Production Monitoring
- Smart meter integration for real-time energy tracking
- Production baseline establishment
- Automated shortfall detection
- Performance analytics and reporting

### 💰 Automated Compensation
- Instant payout calculations based on shortfall severity
- Smart contract-powered automatic disbursements  
- Transparent claim processing
- No manual intervention required

## System Architecture

The system consists of three core smart contracts:

### 1. Weather Energy Oracle (`weather-energy-oracle`)
Handles the integration and validation of weather data:
- Solar irradiance data collection and storage
- Wind speed measurements and validation
- Weather prediction models for energy output estimation
- Oracle data feeds integration

### 2. Production Monitor (`production-monitor`) 
Manages energy production tracking and analysis:
- Real-time smart meter data integration
- Production baseline calculations
- Shortfall detection algorithms
- Performance metrics tracking

### 3. Shortfall Compensation (`shortfall-compensation`)
Automates the insurance payout process:
- Automatic claim processing based on production shortfalls
- Payout calculation using predefined formulas
- Instant compensation disbursement
- Claim history and audit trails

## How It Works

1. **Registration**: Energy producers register their facilities and establish production baselines
2. **Monitoring**: The system continuously monitors weather conditions and energy production
3. **Detection**: When production falls below thresholds due to weather events, shortfalls are automatically detected
4. **Compensation**: Smart contracts calculate appropriate compensation and disburse payments instantly
5. **Reporting**: All transactions and claims are recorded on the blockchain for transparency

## Technical Specifications

- **Blockchain**: Stacks blockchain using Clarity smart contracts
- **Data Sources**: Weather APIs, Smart meter integrations
- **Payment Method**: Automated STX token transfers
- **Settlement Time**: Real-time upon shortfall detection

## Benefits

### For Energy Producers
- **Risk Mitigation**: Protection against weather-related revenue losses
- **Cash Flow Stability**: Predictable income despite weather variability
- **No Manual Claims**: Fully automated claim processing
- **Transparent Process**: All operations visible on blockchain

### For Insurers
- **Reduced Costs**: Automated processing eliminates manual overhead
- **Accurate Risk Assessment**: Real-time data enables precise pricing
- **Fraud Prevention**: Immutable blockchain records prevent false claims
- **Scalable Operations**: Smart contracts handle unlimited policies

## Getting Started

### Prerequisites
- Clarinet development environment
- Stacks wallet for testing
- Weather data API access
- Smart meter integration capabilities

### Installation
1. Clone this repository
2. Install dependencies: `npm install`
3. Start local development: `clarinet console`
4. Run tests: `clarinet test`

### Configuration
Update the configuration files in `/settings` to match your deployment environment:
- Mainnet.toml - Production settings
- Testnet.toml - Testing environment  
- Devnet.toml - Local development

## Smart Contract Details

Each contract is designed to be autonomous and secure:
- **No Cross-Contract Dependencies**: Each contract operates independently
- **Gas Optimized**: Efficient code to minimize transaction costs
- **Security First**: Comprehensive input validation and error handling
- **Upgrade Safe**: Versioned contracts for future improvements

## Testing

Comprehensive test suite covering:
- Weather data integration scenarios
- Production monitoring edge cases
- Compensation calculation accuracy  
- Error handling and recovery

Run tests with: `clarinet test`

## Deployment

Deploy to Stacks blockchain:
1. Configure network settings
2. Deploy contracts in order: oracle → monitor → compensation
3. Initialize contract parameters
4. Set up data feeds and integrations

## Contributing

We welcome contributions! Please read our contributing guidelines and submit pull requests for improvements.

## License

MIT License - see LICENSE file for details

## Support

For technical support or questions:
- Create an issue in this repository
- Contact the development team
- Check the documentation wiki

---

*Empowering renewable energy with blockchain-powered insurance solutions.*