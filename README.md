import psycopg2
import os
from dotenv import load_dotenv

# Load environment variables from .env file
load_dotenv()

# Database connection details
DB_NAME = os.getenv("HUMAN RESOURCES")
DB_USER = os.getenv("postgres")
DB_PASSWORD = os.getenv("Asdfghjkl@2107")
DB_HOST = os.getenv("localhost")
DB_PORT = os.getenv("5432")

def get_db_connection():
    """Establishes and returns a database connection."""
    conn = None
    try:
        conn = psycopg2.connect(
            dbname=DB_NAME,
            user=DB_USER,
            password=DB_PASSWORD,
            host=DB_HOST,
            port=DB_PORT
        )
        return conn
    except psycopg2.Error as e:
        print(f"Error connecting to the database: {e}")
        return None

def create_table():
    """Creates the transactions table if it doesn't exist."""
    conn = get_db_connection()
    if conn:
        with conn.cursor() as cur:
            cur.execute("""
                CREATE TABLE IF NOT EXISTS transactions (
                    transaction_id VARCHAR(255) PRIMARY KEY,
                    transaction_date DATE NOT NULL,
                    description TEXT,
                    amount DECIMAL(10, 2) NOT NULL,
                    type VARCHAR(20) -- 'Revenue' or 'Expense'
                );
            """)
            conn.commit()
            cur.close()
        conn.close()

def create_transaction(transaction):
    """Inserts a new transaction record."""
    conn = get_db_connection()
    if conn:
        with conn.cursor() as cur:
            cur.execute("""
                INSERT INTO transactions (transaction_id, transaction_date, description, amount, type)
                VALUES (%s, %s, %s, %s, %s)
            """, (transaction['id'], transaction['date'], transaction['description'], transaction['amount'], transaction['type']))
            conn.commit()
            cur.close()
        conn.close()

def read_transactions(transaction_type=None, sort_by=None, sort_order='ASC'):
    """Reads transactions with optional filtering and sorting."""
    conn = get_db_connection()
    if conn:
        with conn.cursor() as cur:
            query = "SELECT * FROM transactions"
            params = []
            if transaction_type:
                query += " WHERE type = %s"
                params.append(transaction_type)
            
            if sort_by in ['amount', 'transaction_date']:
                query += f" ORDER BY {sort_by} {sort_order}"
            
            cur.execute(query, tuple(params))
            transactions = cur.fetchall()
            cur.close()
        conn.close()
        return transactions

def update_transaction(transaction_id, new_data):
    """Updates an existing transaction."""
    conn = get_db_connection()
    if conn:
        with conn.cursor() as cur:
            cur.execute("""
                UPDATE transactions
                SET transaction_date = %s, description = %s, amount = %s, type = %s
                WHERE transaction_id = %s
            """, (new_data['date'], new_data['description'], new_data['amount'], new_data['type'], transaction_id))
            conn.commit()
            cur.close()
        conn.close()

def delete_transaction(transaction_id):
    """Deletes a transaction record."""
    conn = get_db_connection()
    if conn:
        with conn.cursor() as cur:
            cur.execute("DELETE FROM transactions WHERE transaction_id = %s", (transaction_id,))
            conn.commit()
            cur.close()
        conn.close()

def get_aggregates():
    """Calculates and returns various aggregates for business insights."""
    conn = get_db_connection()
    if conn:
        with conn.cursor() as cur:
            # Total count
            cur.execute("SELECT COUNT(*) FROM transactions")
            total_count = cur.fetchone()[0]

            # Total revenue
            cur.execute("SELECT COALESCE(SUM(amount), 0) FROM transactions WHERE type = 'Revenue'")
            total_revenue = cur.fetchone()[0]

            # Total expenses
            cur.execute("SELECT COALESCE(SUM(amount), 0) FROM transactions WHERE type = 'Expense'")
            total_expenses = cur.fetchone()[0]

            cur.close()
        conn.close()
        return {
            'total_count': total_count,
            'total_revenue': total_revenue,
            'total_expenses': total_expenses
        }
    return None

def get_net_income():
    """Calculates and returns the net income."""
    conn = get_db_connection()
    if conn:
        with conn.cursor() as cur:
            cur.execute("""
                SELECT 
                    COALESCE(SUM(CASE WHEN type = 'Revenue' THEN amount ELSE 0 END), 0) - 
                    COALESCE(SUM(CASE WHEN type = 'Expense' THEN amount ELSE 0 END), 0) 
                FROM transactions;
            """)
            net_income = cur.fetchone()[0]
            cur.close()
        conn.close()
        return net_income
    return None# Thanisha
