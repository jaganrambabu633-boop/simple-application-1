import java.net.HttpURLConnection;
import java.net.URL;

public class SimpleJenkinsTrigger {
    public static void main(String[] args) {
        try {
            // Replace with your Jenkins URL and Job Name
            String jenkinsUrl = "http://localhost:8080/job/YOUR_JOB_NAME/build?token=MY_SECRET_TOKEN";
            
            URL url = new URL(jenkinsUrl);
            HttpURLConnection connection = (HttpURLConnection) url.openConnection();
            connection.setRequestMethod("POST");

            // Get the response code to verify it worked
            int responseCode = connection.getResponseCode();
            System.out.println("Jenkins Response Code: " + responseCode);
            
            if (responseCode == 201 || responseCode == 200) {
                System.out.println("✅ Build triggered successfully!");
            }

        } catch (Exception e) {
            System.out.println("❌ Error: " + e.getMessage());
        }
    }
