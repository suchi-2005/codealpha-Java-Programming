import java.io.*;
import java.nio.file.*;
import java.time.LocalDate;
import java.time.format.DateTimeParseException;
import java.util.*;

public class HotelReservationSystem {
    private static final Scanner sc = new Scanner(System.in);
    private static final Path DATA_DIR = Paths.get("data");
    private static final Path BOOKING_FILE = DATA_DIR.resolve("bookings.txt");
    private static final Map<Integer, Room> rooms = new LinkedHashMap<>();
    private static final ArrayList<Booking> bookings = new ArrayList<>();
    private static int nextBookingId = 1001;

    private static class Room {
        int number;
        String category;
        double pricePerNight;
        Room(int number, String category, double price) {
            this.number = number; this.category = category; this.pricePerNight = price;
        }
    }

    private static class Booking {
        int id, roomNumber;
        String guestName, phone, checkIn, checkOut, paymentStatus;
        double amount;
        Booking(int id, int roomNumber, String guestName, String phone,
                String checkIn, String checkOut, double amount, String paymentStatus) {
            this.id=id; this.roomNumber=roomNumber; this.guestName=guestName; this.phone=phone;
            this.checkIn=checkIn; this.checkOut=checkOut; this.amount=amount; this.paymentStatus=paymentStatus;
        }
    }

    private static void initializeRooms() {
        for (int i=1; i<=5; i++) rooms.put(i, new Room(i, "Standard", 1500));
        for (int i=6; i<=9; i++) rooms.put(i, new Room(i, "Deluxe", 2500));
        for (int i=10; i<=11; i++) rooms.put(i, new Room(i, "Suite", 4000));
    }

    private static void loadBookings() {
        try {
            Files.createDirectories(DATA_DIR);
            if (!Files.exists(BOOKING_FILE)) return;
            for (String line : Files.readAllLines(BOOKING_FILE)) {
                String[] p = line.split("\\|", -1);
                if (p.length != 9) continue;
                Booking b = new Booking(Integer.parseInt(p[0]), Integer.parseInt(p[1]), p[2], p[3],
                        p[4], p[5], Double.parseDouble(p[6]), p[7]);
                // p[8] is reserved for format version / future extension.
                bookings.add(b);
                nextBookingId = Math.max(nextBookingId, b.id + 1);
            }
        } catch (Exception e) {
            System.out.println("Warning: saved bookings could not be fully loaded.");
        }
    }

    private static void saveBookings() {
        try {
            Files.createDirectories(DATA_DIR);
            List<String> lines = new ArrayList<>();
            for (Booking b : bookings) {
                lines.add(b.id+"|"+b.roomNumber+"|"+safe(b.guestName)+"|"+safe(b.phone)+"|"+
                        b.checkIn+"|"+b.checkOut+"|"+b.amount+"|"+b.paymentStatus+"|v1");
            }
            Files.write(BOOKING_FILE, lines);
        } catch (IOException e) {
            System.out.println("Warning: bookings could not be saved: " + e.getMessage());
        }
    }

    private static String safe(String value) {
        return value.replace("|", " ").replace("\\n", " ");
    }

    private static LocalDate readDate(String prompt) {
        while (true) {
            System.out.print(prompt + " (YYYY-MM-DD): ");
            try { return LocalDate.parse(sc.nextLine().trim()); }
            catch (DateTimeParseException e) { System.out.println("Invalid date. Example: 2026-12-15"); }
        }
    }

    private static boolean datesOverlap(LocalDate aStart, LocalDate aEnd, LocalDate bStart, LocalDate bEnd) {
        return aStart.isBefore(bEnd) && bStart.isBefore(aEnd);
    }

    private static boolean isAvailable(Room room, LocalDate start, LocalDate end) {
        for (Booking b : bookings) {
            if (b.roomNumber != room.number) continue;
            LocalDate bookedStart = LocalDate.parse(b.checkIn);
            LocalDate bookedEnd = LocalDate.parse(b.checkOut);
            if (datesOverlap(start, end, bookedStart, bookedEnd)) return false;
        }
        return true;
    }

    private static long nights(LocalDate start, LocalDate end) {
        return java.time.temporal.ChronoUnit.DAYS.between(start, end);
    }

    private static void searchRooms() {
        LocalDate start = readDate("Check-in date");
        LocalDate end = readDate("Check-out date");
        if (!end.isAfter(start)) { System.out.println("Check-out must be after check-in."); return; }
        System.out.println("\nAvailable rooms for " + start + " to " + end + ":");
        System.out.printf("%-8s %-12s %15s%n", "Room", "Category", "Price/night");
        boolean found = false;
        for (Room room : rooms.values()) {
            if (isAvailable(room, start, end)) {
                System.out.printf("%-8d %-12s Rs.%12.2f%n", room.number, room.category, room.pricePerNight);
                found = true;
            }
        }
        if (!found) System.out.println("No rooms available for those dates.");
    }

    private static void makeBooking() {
        LocalDate start = readDate("Check-in date");
        LocalDate end = readDate("Check-out date");
        if (!end.isAfter(start)) { System.out.println("Check-out must be after check-in."); return; }

        System.out.println("Available rooms:");
        for (Room room : rooms.values()) {
            if (isAvailable(room, start, end))
                System.out.printf("Room %d | %-8s | Rs.%.2f per night%n",
                        room.number, room.category, room.pricePerNight);
        }
        System.out.print("Enter room number: ");
        int roomNo;
        try { roomNo = Integer.parseInt(sc.nextLine().trim()); }
        catch (NumberFormatException e) { System.out.println("Invalid room number."); return; }
        Room room = rooms.get(roomNo);
        if (room == null || !isAvailable(room, start, end)) {
            System.out.println("That room is invalid or unavailable for the selected dates."); return;
        }

        System.out.print("Guest name: ");
        String name = sc.nextLine().trim();
        System.out.print("Phone number: ");
        String phone = sc.nextLine().trim();
        if (name.isEmpty() || phone.isEmpty()) {
            System.out.println("Guest name and phone number are required."); return;
        }

        long stay = nights(start, end);
        double amount = stay * room.pricePerNight;
        System.out.printf("Stay: %d night(s) | Total: Rs.%.2f%n", stay, amount);
        System.out.print("Simulate payment? (Y/N): ");
        String payment = sc.nextLine().trim();
        if (!payment.equalsIgnoreCase("Y")) {
            System.out.println("Booking cancelled because payment was not completed."); return;
        }

        Booking booking = new Booking(nextBookingId++, roomNo, name, phone,
                start.toString(), end.toString(), amount, "PAID");
        bookings.add(booking);
        saveBookings();
        System.out.println("Payment successful. Booking confirmed!");
        printBooking(booking);
    }

    private static void printBooking(Booking b) {
        System.out.println("\n============= BOOKING DETAILS =============");
        System.out.println("Booking ID    : " + b.id);
        System.out.println("Guest         : " + b.guestName);
        System.out.println("Phone         : " + b.phone);
        System.out.println("Room          : " + b.roomNumber + " (" + rooms.get(b.roomNumber).category + ")");
        System.out.println("Check-in      : " + b.checkIn);
        System.out.println("Check-out     : " + b.checkOut);
        System.out.printf("Amount        : Rs.%.2f%n", b.amount);
        System.out.println("Payment       : " + b.paymentStatus);
        System.out.println("===========================================");
    }

    private static void viewBooking() {
        System.out.print("Enter booking ID: ");
        int id;
        try { id = Integer.parseInt(sc.nextLine().trim()); }
        catch (NumberFormatException e) { System.out.println("Invalid booking ID."); return; }
        for (Booking b : bookings) {
            if (b.id == id) { printBooking(b); return; }
        }
        System.out.println("Booking not found.");
    }

    private static void cancelBooking() {
        System.out.print("Enter booking ID to cancel: ");
        int id;
        try { id = Integer.parseInt(sc.nextLine().trim()); }
        catch (NumberFormatException e) { System.out.println("Invalid booking ID."); return; }
        for (Iterator<Booking> it = bookings.iterator(); it.hasNext();) {
            Booking b = it.next();
            if (b.id == id) {
                it.remove();
                saveBookings();
                System.out.println("Booking " + id + " cancelled. (Demo system: payment refund is simulated.)");
                return;
            }
        }
        System.out.println("Booking not found.");
    }

    private static void listBookings() {
        if (bookings.isEmpty()) { System.out.println("No active bookings."); return; }
        System.out.printf("%-10s %-18s %-8s %-12s %-12s %12s%n",
                "Booking", "Guest", "Room", "Check-in", "Check-out", "Amount");
        for (Booking b : bookings)
            System.out.printf("%-10d %-18s %-8d %-12s %-12s Rs.%9.2f%n",
                    b.id, b.guestName, b.roomNumber, b.checkIn, b.checkOut, b.amount);
    }

    public static void main(String[] args) {
        initializeRooms();
        loadBookings();
        while (true) {
            System.out.println("\n========== HOTEL RESERVATION SYSTEM ==========");
            System.out.println("1. Search available rooms");
            System.out.println("2. Book a room");
            System.out.println("3. View booking details");
            System.out.println("4. Cancel booking");
            System.out.println("5. View all active bookings");
            System.out.println("6. Exit");
            System.out.print("Choose an option: ");
            String choice = sc.nextLine().trim();
            switch (choice) {
                case "1" -> searchRooms();
                case "2" -> makeBooking();
                case "3" -> viewBooking();
                case "4" -> cancelBooking();
                case "5" -> listBookings();
                case "6" -> { saveBookings(); System.out.println("Data saved. Goodbye!"); return; }
                default -> System.out.println("Invalid option. Choose 1-6.");
            }
        }
    }
}
