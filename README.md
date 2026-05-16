// Patient Entity
public class Patient {
    public int Id { get; set; }
    public string PatientName { get; set; }
    public int Age { get; set; }
    public string Gender { get; set; }
    public string Contact { get; set; }
    public string Problem { get; set; }
    public ICollection<Visit> Visits { get; set; }
}

// Doctor Entity
public class Doctor {
    public int Id { get; set; }
    public string DoctorName { get; set; }
    public ICollection<Visit> Visits { get; set; }
}

// Visit Entity
public class Visit {
    public int Id { get; set; }
    public int PatientId { get; set; }
    public Patient Patient { get; set; }
    public int DoctorId { get; set; }
    public Doctor Doctor { get; set; }
    public DateTime VisitDate { get; set; }
}# ClinicPatientRecordSystem
