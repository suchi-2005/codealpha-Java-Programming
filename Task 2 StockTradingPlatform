import java.io.*;
import java.nio.file.*;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.util.*;

public class StockTradingPlatform {
    private static final Scanner sc = new Scanner(System.in);
    private static final Map<String, Stock> market = new LinkedHashMap<>();
    private static final Map<String, Integer> portfolio = new TreeMap<>();
    private static final Path DATA_DIR = Paths.get("data");
    private static final Path PORTFOLIO_FILE = DATA_DIR.resolve("portfolio.txt");
    private static final Path HISTORY_FILE = DATA_DIR.resolve("transactions.txt");
    private static double cash = 100000.00;

    private static class Stock {
        String symbol, company;
        double price;
        Stock(String symbol, String company, double price) {
            this.symbol = symbol; this.company = company; this.price = price;
        }
    }

    private static void initializeMarket() {
        market.put("TCS", new Stock("TCS", "Tata Consultancy Services", 3850.00));
        market.put("INFY", new Stock("INFY", "Infosys", 1580.00));
        market.put("RELIANCE", new Stock("RELIANCE", "Reliance Industries", 2920.00));
        market.put("HDFCBANK", new Stock("HDFCBANK", "HDFC Bank", 1740.00));
        market.put("ITC", new Stock("ITC", "ITC Limited", 465.00));
    }

    private static void loadPortfolio() {
        try {
            Files.createDirectories(DATA_DIR);
            if (Files.exists(PORTFOLIO_FILE)) {
                List<String> lines = Files.readAllLines(PORTFOLIO_FILE);
                if (!lines.isEmpty()) cash = Double.parseDouble(lines.get(0));
                for (int i = 1; i < lines.size(); i++) {
                    String[] p = lines.get(i).split(",", -1);
                    if (p.length == 2 && market.containsKey(p[0]))
                        portfolio.put(p[0], Integer.parseInt(p[1]));
                }
            }
        } catch (Exception e) {
            System.out.println("Could not load saved portfolio; starting with a new portfolio.");
            cash = 100000.00;
            portfolio.clear();
        }
    }

    private static void savePortfolio() {
        try {
            Files.createDirectories(DATA_DIR);
            List<String> lines = new ArrayList<>();
            lines.add(Double.toString(cash));
            for (Map.Entry<String, Integer> e : portfolio.entrySet())
                lines.add(e.getKey() + "," + e.getValue());
            Files.write(PORTFOLIO_FILE, lines);
        } catch (IOException e) {
            System.out.println("Warning: portfolio could not be saved: " + e.getMessage());
        }
    }

    private static void logTransaction(String type, String symbol, int quantity, double total) {
        String timestamp = LocalDateTime.now().format(DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss"));
        String line = timestamp + " | " + type + " | " + symbol + " | Qty: " + quantity
                + " | Total: Rs." + String.format(Locale.US, "%.2f", total);
        try {
            Files.createDirectories(DATA_DIR);
            Files.writeString(HISTORY_FILE, line + System.lineSeparator(),
                    StandardOpenOption.CREATE, StandardOpenOption.APPEND);
        } catch (IOException e) {
            System.out.println("Warning: transaction history could not be saved.");
        }
    }

    private static int readPositiveInt(String prompt) {
        while (true) {
            System.out.print(prompt);
            try {
                int n = Integer.parseInt(sc.nextLine().trim());
                if (n > 0) return n;
            } catch (NumberFormatException ignored) { }
            System.out.println("Enter a positive whole number.");
        }
    }

    private static void showMarket() {
        System.out.println("\n--------------- MARKET DATA ---------------");
        System.out.printf("%-12s %-32s %12s%n", "Symbol", "Company", "Price (Rs.)");
        for (Stock s : market.values())
            System.out.printf("%-12s %-32s %12.2f%n", s.symbol, s.company, s.price);
    }

    private static void buyStock() {
        showMarket();
        System.out.print("Enter stock symbol: ");
        String symbol = sc.nextLine().trim().toUpperCase(Locale.ROOT);
        Stock stock = market.get(symbol);
        if (stock == null) { System.out.println("Stock symbol not found."); return; }
        int quantity = readPositiveInt("Quantity to buy: ");
        double total = stock.price * quantity;
        if (total > cash) {
            System.out.printf("Insufficient cash. Required Rs.%.2f, available Rs.%.2f%n", total, cash);
            return;
        }
        cash -= total;
        portfolio.merge(symbol, quantity, Integer::sum);
        savePortfolio();
        logTransaction("BUY", symbol, quantity, total);
        System.out.printf("Purchase successful. %d shares of %s bought for Rs.%.2f%n", quantity, symbol, total);
    }

    private static void sellStock() {
        System.out.print("Enter stock symbol to sell: ");
        String symbol = sc.nextLine().trim().toUpperCase(Locale.ROOT);
        Stock stock = market.get(symbol);
        int owned = portfolio.getOrDefault(symbol, 0);
        if (stock == null) { System.out.println("Stock symbol not found."); return; }
        if (owned == 0) { System.out.println("You do not own this stock."); return; }
        int quantity = readPositiveInt("Quantity to sell (owned: " + owned + "): ");
        if (quantity > owned) { System.out.println("You cannot sell more shares than you own."); return; }
        double total = stock.price * quantity;
        cash += total;
        if (quantity == owned) portfolio.remove(symbol);
        else portfolio.put(symbol, owned - quantity);
        savePortfolio();
        logTransaction("SELL", symbol, quantity, total);
        System.out.printf("Sale successful. %d shares of %s sold for Rs.%.2f%n", quantity, symbol, total);
    }

    private static void showPortfolio() {
        System.out.println("\n================ PORTFOLIO ================");
        System.out.printf("Available cash: Rs.%.2f%n", cash);
        double investedValue = 0;
        if (portfolio.isEmpty()) System.out.println("No stocks owned yet.");
        else {
            System.out.printf("%-12s %10s %14s %14s%n", "Symbol", "Quantity", "Market Price", "Current Value");
            for (Map.Entry<String, Integer> e : portfolio.entrySet()) {
                Stock s = market.get(e.getKey());
                double value = s.price * e.getValue();
                investedValue += value;
                System.out.printf("%-12s %10d %14.2f %14.2f%n", e.getKey(), e.getValue(), s.price, value);
            }
        }
        System.out.printf("Portfolio market value: Rs.%.2f%n", investedValue);
        System.out.printf("Total account value   : Rs.%.2f%n", cash + investedValue);
        System.out.println("============================================");
    }

    private static void showHistory() {
        System.out.println("\n------------- TRANSACTION HISTORY -------------");
        if (!Files.exists(HISTORY_FILE)) { System.out.println("No transactions recorded."); return; }
        try {
            List<String> lines = Files.readAllLines(HISTORY_FILE);
            if (lines.isEmpty()) System.out.println("No transactions recorded.");
            else lines.forEach(System.out::println);
        } catch (IOException e) {
            System.out.println("Unable to read transaction history.");
        }
    }

    public static void main(String[] args) {
        initializeMarket();
        loadPortfolio();
        while (true) {
            System.out.println("\n========== STOCK TRADING PLATFORM ==========");
            System.out.println("1. View market data");
            System.out.println("2. Buy stocks");
            System.out.println("3. Sell stocks");
            System.out.println("4. View portfolio");
            System.out.println("5. View transaction history");
            System.out.println("6. Exit");
            System.out.print("Choose an option: ");
            String choice = sc.nextLine().trim();
            switch (choice) {
                case "1" -> showMarket();
                case "2" -> buyStock();
                case "3" -> sellStock();
                case "4" -> showPortfolio();
                case "5" -> showHistory();
                case "6" -> { savePortfolio(); System.out.println("Portfolio saved. Goodbye!"); return; }
                default -> System.out.println("Invalid option. Choose 1-6.");
            }
        }
    }
}
