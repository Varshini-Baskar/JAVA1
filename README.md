import java.util.*;

// ---------------- Property Base Class ----------------
abstract class Property {
    protected int propertyId;
    protected String address;
    protected String type;
    protected double rent;
    protected String status; // Available, Occupied

    public Property(int propertyId, String address, String type, double rent) {
        this.propertyId = propertyId;
        this.address = address;
        this.type = type;
        this.rent = rent;
        this.status = "Available";
    }

    public int getPropertyId() { return propertyId; }
    public String getStatus() { return status; }
    public void setStatus(String status) { this.status = status; }

    public abstract double maintenanceCharge();
    public abstract void displayDetails();
}

// ---------------- Apartment (Inheritance + Overriding) ----------------
class Apartment extends Property {
    private double maintenanceFee;

    public Apartment(int propertyId, String address, double rent, double maintenanceFee) {
        super(propertyId, address, "Apartment", rent);
        this.maintenanceFee = maintenanceFee;
    }

    @Override
    public double maintenanceCharge() {
        return maintenanceFee;
    }

    @Override
    public void displayDetails() {
        System.out.println("Apartment ID: " + propertyId + " | Address: " + address + " | Rent: " + rent + " | Status: " + status);
    }
}

// ---------------- House (Inheritance + Overriding) ----------------
class House extends Property {
    private double gardenFee;

    public House(int propertyId, String address, double rent, double gardenFee) {
        super(propertyId, address, "House", rent);
        this.gardenFee = gardenFee;
    }

    @Override
    public double maintenanceCharge() {
        return gardenFee;
    }

    @Override
    public void displayDetails() {
        System.out.println("House ID: " + propertyId + " | Address: " + address + " | Rent: " + rent + " | Status: " + status);
    }
}

// ---------------- Tenant Class ----------------
class Tenant {
    private int tenantId;
    private String name;
    private String contact;
    private double deposit;
    private List<Integer> activeLeases;

    public Tenant(int tenantId, String name, String contact, double deposit) {
        this.tenantId = tenantId;
        this.name = name;
        this.contact = contact;
        this.deposit = deposit;
        this.activeLeases = new ArrayList<>();
    }

    public int getTenantId() { return tenantId; }
    public void addLease(int leaseId) { activeLeases.add(leaseId); }
    public void removeLease(int leaseId) { activeLeases.remove(Integer.valueOf(leaseId)); }
    public double getDeposit() { return deposit; }
    public void setDeposit(double deposit) { this.deposit = deposit; }

    public void displayTenant() {
        System.out.println("Tenant ID: " + tenantId + " | Name: " + name + " | Contact: " + contact + " | Deposit: " + deposit);
    }
}

// ---------------- Lease Class ----------------
class Lease {
    private int leaseId;
    private int propertyId;
    private int tenantId;
    private String startDate;
    private String endDate;
    private String rentCycle; // Monthly, Weekly
    private String status; // Active, Terminated

    public Lease(int leaseId, int propertyId, int tenantId, String startDate, String endDate, String rentCycle) {
        this.leaseId = leaseId;
        this.propertyId = propertyId;
        this.tenantId = tenantId;
        this.startDate = startDate;
        this.endDate = endDate;
        this.rentCycle = rentCycle;
        this.status = "Active";
    }

    public int getLeaseId() { return leaseId; }
    public int getPropertyId() { return propertyId; }
    public int getTenantId() { return tenantId; }
    public String getStatus() { return status; }
    public void terminate() { this.status = "Terminated"; }

    public void displayLease() {
        System.out.println("Lease ID: " + leaseId + " | Property: " + propertyId + " | Tenant: " + tenantId +
                " | Status: " + status + " | Cycle: " + rentCycle);
    }
}

// ---------------- RentalService Class ----------------
class RentalService {
    private List<Property> properties = new ArrayList<>();
    private List<Tenant> tenants = new ArrayList<>();
    private List<Lease> leases = new ArrayList<>();
    private double totalIncome = 0;

    // Add property
    public void addProperty(Property property) {
        properties.add(property);
    }

    // Add tenant
    public void addTenant(Tenant tenant) {
        tenants.add(tenant);
    }

    // List properties
    public void listProperties() {
        for (Property p : properties) {
            p.displayDetails();
        }
    }

    // Create Lease
    public void leaseProperty(int leaseId, int propertyId, int tenantId, String startDate, String endDate, String rentCycle) {
        for (Property p : properties) {
            if (p.getPropertyId() == propertyId && p.getStatus().equals("Available")) {
                Lease lease = new Lease(leaseId, propertyId, tenantId, startDate, endDate, rentCycle);
                leases.add(lease);
                p.setStatus("Occupied");

                for (Tenant t : tenants) {
                    if (t.getTenantId() == tenantId) {
                        t.addLease(leaseId);
                    }
                }
                System.out.println("Lease created successfully.");
                return;
            }
        }
        System.out.println("Property not available!");
    }

    // Method Overloading for rent collection
    public void collectRent(int leaseId, double amount) {
        totalIncome += amount;
        System.out.println("Collected rent: " + amount + " for Lease ID: " + leaseId);
    }

    public void collectRent(int leaseId, double amount, boolean lateFee) {
        if (lateFee) {
            amount += 100; // flat late fee
        }
        totalIncome += amount;
        System.out.println("Collected rent with late fee: " + amount + " for Lease ID: " + leaseId);
    }

    // Terminate Lease
    public void terminateLease(int leaseId) {
        for (Lease l : leases) {
            if (l.getLeaseId() == leaseId && l.getStatus().equals("Active")) {
                l.terminate();
                for (Property p : properties) {
                    if (p.getPropertyId() == l.getPropertyId()) {
                        p.setStatus("Available");
                    }
                }
                for (Tenant t : tenants) {
                    if (t.getTenantId() == l.getTenantId()) {
                        t.removeLease(leaseId);
                    }
                }
                System.out.println("Lease terminated successfully.");
                return;
            }
        }
    }

    // Report
    public void generateReport() {
        System.out.println("===== Monthly Report =====");
        System.out.println("Total Income: " + totalIncome);
        System.out.println("Occupancy:");
        for (Property p : properties) {
            System.out.println("Property ID: " + p.getPropertyId() + " | Status: " + p.getStatus());
        }
    }
}

// ---------------- Main Class ----------------
public class RentalAppMain {
    public static void main(String[] args) {
        RentalService service = new RentalService();

        // Add Properties
        service.addProperty(new Apartment(1, "MG Road, Bangalore", 15000, 2000));
        service.addProperty(new House(2, "Whitefield, Bangalore", 25000, 3000));

        // Add Tenants
        service.addTenant(new Tenant(1, "Arjun", "9999999999", 20000));
        service.addTenant(new Tenant(2, "Meera", "8888888888", 25000));

        // List Properties
        service.listProperties();

        // Create Lease
        service.leaseProperty(101, 1, 1, "2025-09-01", "2026-09-01", "Monthly");

        // Collect Rent
        service.collectRent(101, 15000);
        service.collectRent(101, 15000, true);

        // Terminate Lease
        service.terminateLease(101);

        // Report
        service.generateReport();
    }
}
