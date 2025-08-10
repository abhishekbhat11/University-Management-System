# University Management System

This is a microservices-based application designed to assist students and administrators with various academic tasks. This project leverages **Docker Compose** to orchestrate its different services, ensuring a streamlined development and deployment process.

---

## Services

The project is composed of the following microservices:

| Service | Description | Port | Dependency |
| :--- | :--- | :--- | :--- |
| `intelligent_scheduler` | Provides tools for intelligent class and study schedule management. | `5002:5002` | None |
| `smart_content_recommendation` | Recommends relevant learning materials and content to students. | `5004:5004` | None |
| `automated_quiz_generation` | Automatically generates quizzes and assessments from provided content. | `5005:5005` | None |
| `student_performance_analysis` | Analyzes student data to provide performance insights and analytics. | `5003:5003` | `mysql` |
| `mysql` | The database service used to store all application data. Runs MySQL 5.7. | `3307:3306` | None |

**Note**: The `student_performance_analysis` service depends on the `mysql` service, meaning it will not start until the database is up and running.

---

## Getting Started

Follow these steps to get the project up and running on your local machine.

### Prerequisites

* **Docker**: Ensure you have Docker and Docker Compose installed.
* **Git**: You'll need Git to clone the repository.

### Installation

1.  **Clone the repository**:
   
    git clone [https://github.com/vvidha3/University-Management-System](https://github.com/vvidha3/University-Management-System.git)

    cd University_Management_System
    
2.  **Set up environment variables**:
    Create `.env` files in the specified locations:

    * In the root directory, create a **.env** file for the MySQL password:
       
        MYSQL_ROOT_PASSWORD=your_secure_password
        
    * Inside **./Services/Student_Performance_Analysis/**, create a **.env** file with the following:
        
        DB_NAME=student_analytics

        GEMINI_API_KEY=your_gemini_api_key
    
    * Inside **./Services/Automated_Quiz_generation/**, create a **.env** file with the following:
        
        MONGO_URI=your_mongo_db_connection_string
        
        HF_API_KEY=your_huggingface_api_key
        
    * Inside **./Services/Intelligent_Scheduler/**, create a **.env** file with the following:
        
        MONGO_URI=your_mongo_db_connection_string
        
3.  **Build and run the services**:
    Use the following commands to build the Docker images and start all the services:
    
    docker-compose --verbose build
    docker-compose up
    

### Accessing Services

Once the services are running, you can access them via their exposed ports on your local machine:

* **Intelligent Scheduler**: `http://localhost:5002`
* **Smart Content Recommendation**: `http://localhost:5004`
* **Automated Quiz Generation**: `http://localhost:5005`
* **Student Performance Analysis**: `http://localhost:5003`
* **MySQL Database**: Connect to `localhost:3307` with the username `root` and the password you set.

---


