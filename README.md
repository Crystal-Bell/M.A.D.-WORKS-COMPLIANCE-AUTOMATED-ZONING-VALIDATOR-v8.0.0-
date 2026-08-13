// ============================================================================
// M.A.D. WORKS: COMPLIANCE & AUTOMATED ZONING VALIDATOR (v8.0.0)
// Resolves Regulatory & Legal Friction by Converting Municipal Ordinances
// into Deterministic, Automated Pre-Build Compliance Gates.
// ============================================================================

use std::collections::HashMap;

/// Representation of local zoning regulations and setback constraints
#[derive(Debug, Clone)]
pub struct ZoningOrdinance {
    pub jurisdiction_code: String,
    pub min_front_setback_meters: f64,
    pub min_side_setback_meters: f64,
    pub max_building_height_meters: f64,
    pub required_wastewater_capacity_gpd: f64,
    pub eco_overlay_compliance_required: bool,
}

/// Proposed prototype physical specifications for site placement
#[derive(Debug, Clone)]
pub struct PhysicalSiteBlueprint {
    pub site_id: String,
    pub proposed_front_setback_meters: f64,
    pub proposed_side_setback_meters: f64,
    pub proposed_height_meters: f64,
    pub septic_capacity_gpd: f64,
    pub contains_eco_mitigation_plan: bool,
}

pub struct ComplianceEngine {
    ordinances: HashMap<String, ZoningOrdinance>,
}

impl ComplianceEngine {
    pub fn new() -> Self {
        Self {
            ordinances: HashMap::new(),
        }
    }

    pub fn register_jurisdiction(&mut self, ordinance: ZoningOrdinance) {
        println!(
            "[COMPLIANCE REGISTRY] Indexing zoning rulebook for jurisdiction: {}",
            ordinance.jurisdiction_code
        );
        self.ordinances.insert(ordinance.jurisdiction_code.clone(), ordinance);
    }

    /// Validates proposed physical construction parameters against jurisdictional codes
    pub fn validate_site_compliance(
        &self,
        jurisdiction: &str,
        blueprint: &PhysicalSiteBlueprint,
    ) -> Result<(), Vec<String>> {
        let mut errors = Vec::new();

        if let Some(rule) = self.ordinances.get(jurisdiction) {
            println!(
                "\n[AUDIT START] Evaluating Site `{}` against Jurisdiction `{}`...",
                blueprint.site_id, jurisdiction
            );

            if blueprint.proposed_front_setback_meters < rule.min_front_setback_meters {
                errors.push(format!(
                    "Front setback violation: Proposed {:.2}m is less than minimum required {:.2}m.",
                    blueprint.proposed_front_setback_meters, rule.min_front_setback_meters
                ));
            }

            if blueprint.proposed_side_setback_meters < rule.min_side_setback_meters {
                errors.push(format!(
                    "Side setback violation: Proposed {:.2}m is less than minimum required {:.2}m.",
                    blueprint.proposed_side_setback_meters, rule.min_side_setback_meters
                ));
            }

            if blueprint.proposed_height_meters > rule.max_building_height_meters {
                errors.push(format!(
                    "Height breach: Proposed {:.2}m exceeds maximum allowed height {:.2}m.",
                    blueprint.proposed_height_meters, rule.max_building_height_meters
                ));
            }

            if blueprint.septic_capacity_gpd < rule.required_wastewater_capacity_gpd {
                errors.push(format!(
                    "Wastewater deficiency: Capacity {:.1} GPD falls short of required {:.1} GPD.",
                    blueprint.septic_capacity_gpd, rule.required_wastewater_capacity_gpd
                ));
            }

            if rule.eco_overlay_compliance_required && !blueprint.contains_eco_mitigation_plan {
                errors.push(
                    "Environmental overlay breach: Eco-mitigation plan missing from blueprint."
                        .to_string(),
                );
            }

            if errors.is_empty() {
                println!(
                    "[COMPLIANCE PASS] Site `{}` fully complies with all local zoning ordinances.",
                    blueprint.site_id
                );
                Ok(())
            } else {
                Err(errors)
            }
        } else {
            Err(vec![format!(
                "Jurisdiction `{}` not found in active compliance registry.",
                jurisdiction
            )])
        }
    }
}

fn main() {
    let mut engine = ComplianceEngine::new();

    // Register Siskiyou County / Montague Rural Residential Zoning Rules
    engine.register_jurisdiction(ZoningOrdinance {
        jurisdiction_code: "CA-SISKIYOU-RRB".to_string(),
        min_front_setback_meters: 6.1,  // ~20 feet
        min_side_setback_meters: 3.0,   // ~10 feet
        max_building_height_meters: 10.6, // ~35 feet
        required_wastewater_capacity_gpd: 360.0,
        eco_overlay_compliance_required: true,
    });

    // Valid Cenote Core Prototype Blueprint
    let valid_blueprint = PhysicalSiteBlueprint {
        site_id: "JADE-AVE-CENOTE-01".to_string(),
        proposed_front_setback_meters: 8.5,
        proposed_side_setback_meters: 4.2,
        proposed_height_meters: 7.8,
        septic_capacity_gpd: 500.0,
        contains_eco_mitigation_plan: true,
    };

    // Execute compliance audit
    match engine.validate_site_compliance("CA-SISKIYOU-RRB", &valid_blueprint) {
        Ok(()) => println!("[DEPLOYMENT CLEARED] Permitting pipeline approved for construction."),
        Err(violations) => {
            eprintln!("[PERMIT DENIED] Proposed structure failed compliance gate:");
            for v in violations {
                eprintln!("  -> {}", v);
            }
        }
    }
}
# M.A.D.-WORKS-COMPLIANCE-AUTOMATED-ZONING-VALIDATOR-v8.0.0-