use anchor_lang::prelude::*;

declare_id!("8sG9h7XjQ7bZQ9gH1V2k8K4n6c1p5J2x3L4m5N6o7P8");

#[program]
pub mod guardar_numero {
    use super::*;

    pub fn guardar(ctx: Context<Guardar>, numero: u64) -> Result<()> {
        let cuenta = &mut ctx.accounts.cuenta;
        cuenta.numero = numero;
        Ok(())
    }
}

#[derive(Accounts)]
pub struct Guardar<'info> {
    #[account(init, payer = usuario, space = 8 + 8)]
    pub cuenta: Account<'info, Datos>,
    
    #[account(mut)]
    pub usuario: Signer<'info>,
    
    pub system_program: Program<'info, System>,
}

#[account]
pub struct Datos {
    pub numero: u64,
}
