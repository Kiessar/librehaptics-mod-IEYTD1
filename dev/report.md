# EventForge extraction report - ieytd1

source: dump/ieytd1\dump.cs
generated: 2026-12-19T09:45:32 by eventforge 0.1.0

types: 9857   methods: 55591   candidates: 1506   kept: 1416

## Categories

| category | events | best |
|---|---|---|
| impact | 500 | ONSPReflectionZone.OnTriggerEnter (0.99) |
| progression | 199 | SchellGames.Spectre.Assets.Scripts.Interactables.Office.Projector.ProjectorEntity.DoLevelLoadMissionBriefingPostSocket (0.74) |
| ui | 197 | SchellGames.Spectre.Assets.Scripts.InputManagement.VRRig.OnGamePause (0.78) |
| item | 129 | SchellGames.Spectre.Assets.Scripts.Interactables.Player.PlayerEntity.Heal (0.82) |
| combat | 115 | SchellGames.Spectre.Assets.Scripts.Interactables.SharedStates.HandGunState.OverrideGunFireDirection (0.73) |
| death | 80 | SchellGames.Spectre.Assets.Scripts.Interactables.Player.States.PlayerAliveState.DoDeath (0.77) |
| movement | 76 | SchellGames.Spectre.Assets.Scripts.Interactables.Office.Tutorial.TutorialState.JumpToStep (0.82) |
| signal | 75 | InteractionObject.InteractionEvent.unityEvent (0.45) |
| damage | 27 | SchellGames.Spectre.Assets.Scripts.Interactables.InteractableEntityState.ApplyBreakDamage (0.89) |
| status | 18 | SchellGames.Spectre.Assets.Scripts.Prototype.PrototypeBehaviour.OnFreeze (0.78) |

## Player candidates

- **SchellGames.Spectre.Assets.Scripts.Interactables.Player.PlayerEntity** (Assembly-CSharp.dll) score 0.72: hp fields ['_health'], damage methods ['Damage', 'ApplyDamageEffect', 'RemoveDamageEffect']

## Top 60 events overall

| score | id | category | signature |
|---|---|---|---|
| 0.99 | `ONSPReflectionZone.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `ONSPReflectionZone.OnTriggerExit` | impact | `private void OnTriggerExit(Collider other)` |
| 0.99 | `OVR.AmbienceEmitter.OnTriggerEnter` | impact | `public void OnTriggerEnter(Collider col)` |
| 0.99 | `OculusSampleFramework.BoneCapsuleTriggerLogic.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `OculusSampleFramework.BoneCapsuleTriggerLogic.OnTriggerExit` | impact | `private void OnTriggerExit(Collider other)` |
| 0.99 | `OculusSampleFramework.GrabManager.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider otherCollider)` |
| 0.99 | `OculusSampleFramework.GrabManager.OnTriggerExit` | impact | `private void OnTriggerExit(Collider otherCollider)` |
| 0.99 | `RootMotion.Demos.MotionAbsorb.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision c)` |
| 0.99 | `RootMotion.Demos.PlatformRotator.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `RootMotion.Demos.PlatformRotator.OnCollisionExit` | impact | `private void OnCollisionExit(Collision collision)` |
| 0.99 | `RootMotion.FinalIK.InteractionSystem.OnTriggerEnter` | impact | `public void OnTriggerEnter(Collider c)` |
| 0.99 | `RootMotion.FinalIK.InteractionSystem.OnTriggerExit` | impact | `public void OnTriggerExit(Collider c)` |
| 0.99 | `RootMotion.TriggerEventBroadcaster.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider collider)` |
| 0.99 | `RootMotion.TriggerEventBroadcaster.OnTriggerExit` | impact | `private void OnTriggerExit(Collider collider)` |
| 0.99 | `RootMotion.TriggerEventBroadcaster.OnTriggerStay` | impact | `private void OnTriggerStay(Collider collider)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Achievements.AchievementTrigger.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.InputManagement.HandTrigger.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.InputManagement.HandTrigger.OnTriggerExit` | impact | `private void OnTriggerExit(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.InputManagement.VRHandInput.OnTriggerEnter` | impact | `protected virtual void OnTriggerEnter(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.InputManagement.VRHandInput.OnTriggerExit` | impact | `protected virtual void OnTriggerExit(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.InputManagement.VRHandInput.OnTriggerStay` | impact | `protected virtual void OnTriggerStay(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.ActiveInteractableEntity.OnCollisionEnter` | impact | `public virtual void OnCollisionEnter(Collision collision)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.ActiveInteractableEntity.OnTriggerEnter` | impact | `protected virtual void OnTriggerEnter(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.ActiveInteractableEntity.OnTriggerExit` | impact | `protected virtual void OnTriggerExit(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.AntlerChandelier.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.BlindVolume.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.BlindVolume.OnTriggerExit` | impact | `private void OnTriggerExit(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.CarLevel.Cannon.Cannon.OnCollisionEnter` | impact | `public override void OnCollisionEnter(Collision collision)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.CarLevel.Cannon.Cannon.OnCollisionExit` | impact | `public void OnCollisionExit(Collision collision)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.CarLevel.Cannon.Cannon.OnTriggerEnter` | impact | `protected override void OnTriggerEnter(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.CarLevel.CarHitTrigger.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.CarLevel.CargoDoor.CargoDoorEntity.OnCollisionEnter` | impact | `public void OnCollisionEnter(Collision col)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.CarLevel.CargoDoor.InsideOutsideSensor.OnTriggerEnter` | impact | `public void OnTriggerEnter(Collider col)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.CarLevel.CargoDoor.InsideOutsideSensor.OnTriggerExit` | impact | `public void OnTriggerExit(Collider col)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.CarLevel.FlyingProp.OnCollisionEnter` | impact | `public void OnCollisionEnter(Collision col)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.CarLevel.PlaneHull.PlaneHullEntity.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.CarLevel.Scorpion.Scorpion.OnCollisionEnter` | impact | `public override void OnCollisionEnter(Collision collision)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.CollisionMessenger.OnCollisionEnter` | impact | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.CompoundTrigger.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.CompoundTrigger.OnTriggerExit` | impact | `private void OnTriggerExit(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.ContainerVolume.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.ContainerVolume.OnTriggerExit` | impact | `private void OnTriggerExit(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.CoreCrystal.OnTriggerExit` | impact | `private void OnTriggerExit(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.CoreCrystal.OnTriggerStay` | impact | `private void OnTriggerStay(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.CoreLaserTrap.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.CreditsInitialize.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.EjectLeverTrigger.OnTriggerEnter` | impact | `public void OnTriggerEnter(Collider collider)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.GearLeverTrigger.OnTriggerEnter` | impact | `public void OnTriggerEnter(Collider collider)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.GlobeStand.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.GlobeStand.OnTriggerExit` | impact | `private void OnTriggerExit(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.HiddenVolume.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.HiddenVolume.OnTriggerExit` | impact | `private void OnTriggerExit(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.HoleReturn.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.HunterLodgeLevel.CrossbowBear.BearAttackState.OnCollisionEnterInvoked` | impact | `public override void OnCollisionEnterInvoked(Collision collision)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.HunterLodgeLevel.CrossbowBear.BearAttackState.OnExplosionImpact` | impact | `protected override void OnExplosionImpact(Explosive explosiveProperty)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.HunterLodgeLevel.CrossbowBear.BearInActiveState.OnCollisionEnterInvoked` | impact | `public override void OnCollisionEnterInvoked(Collision collision)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.HunterLodgeLevel.DialLockInteraction.DialNeedleTrigger.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.HunterLodgeLevel.MysteryMachineInteraction.MysteryMachineCore.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.HunterLodgeLevel.MysteryMachineInteraction.MysteryMachineCore.OnTriggerExit` | impact | `private void OnTriggerExit(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.IndicatorLight.OnTriggerEnter` | impact | `private void OnTriggerEnter(Collider other)` |

## combat (115)

| score | id | signature |
|---|---|---|
| 0.73 | `SchellGames.Spectre.Assets.Scripts.Interactables.SharedStates.HandGunState.OverrideGunFireDirection` | `public void OverrideGunFireDirection(Vector3 direction)` |
| 0.73 | `SchellGames.Spectre.Assets.Scripts.Interactables.SharedStates.HandGunState.ResetGunFireDirection` | `public void ResetGunFireDirection()` |
| 0.70 | `SG.Spectre.Assets.Scripts.SceneLoader.ReloadScene` | `public void ReloadScene()` |
| 0.68 | `LocomotionTeleport.OnUpdateAimData` | `public void OnUpdateAimData(LocomotionTeleport.AimData aimData)` |
| 0.66 | `SchellGames.Spectre.Assets.Scripts.Interactables.CoreBrain.startBombBoobyTrap` | `public void startBombBoobyTrap()` |
| 0.65 | `SchellGames.Spectre.Assets.Scripts.Interactables.SubLevel.GrenadePickUpState.RequestGrenadeActivation` | `public void RequestGrenadeActivation()` |
| 0.65 | `SchellGames.Spectre.Assets.Scripts.Interactables.TrainLevel.SpearAssassin.SpearAssassinState.SpearAttack` | `public void SpearAttack()` |
| 0.65 | `Valve.VR.CVRChaperone.ReloadInfo` | `public void ReloadInfo()` |
| 0.65 | `Valve.VR.CVRChaperoneSetup.ReloadFromDisk` | `public void ReloadFromDisk(EChaperoneConfigFile configFile)` |
| 0.62 | `SchellGames.Spectre.Assets.Scripts.Interactables.CarLevel.DriverVisorStates.DriverVisorScannerState.FireGun` | `private IEnumerator FireGun()` |
| 0.62 | `SchellGames.Spectre.Assets.Scripts.Interactables.HunterLodgeLevel.CrossbowBear.BearAttackState.BeginAttack` | `private IEnumerator BeginAttack()` |
| 0.62 | `SchellGames.Spectre.Assets.Scripts.Interactables.HunterLodgeLevel.CrossbowBear.BearAttackState.BeginRandomAttack` | `private IEnumerator BeginRandomAttack()` |
| 0.62 | `SchellGames.Spectre.Assets.Scripts.Interactables.HunterLodgeLevel.CrossbowBear.BearAttackState.BeginScriptedAttack` | `private IEnumerator BeginScriptedAttack(ScriptedBearAttackData attackData)` |
| 0.62 | `SchellGames.Spectre.Assets.Scripts.Interactables.TrainLevel.ArmoredCarAssassin.ArmoredCarAssassinState.BeginAttackSequence` | `private IEnumerator BeginAttackSequence()` |
| 0.62 | `SchellGames.Spectre.Assets.Scripts.Interactables.TrainLevel.GunAssassin.GunAssassinState.BeginAttackSequence` | `private IEnumerator BeginAttackSequence(bool enablePlayerTargetting = False)` |
| 0.62 | `SchellGames.Spectre.Assets.Scripts.Interactables.TrainLevel.GunAssassin.GunAssassinState.FireGun` | `private IEnumerator FireGun(bool fireAtPlayer = False)` |
| 0.62 | `SchellGames.Spectre.Assets.Scripts.Interactables.TrainLevel.SpearAssassin.SpearAssassinState.PlaySpearAttackSequence` | `private IEnumerator PlaySpearAttackSequence(float retrieveDelay = 2)` |
| 0.61 | `SchellGames.Spectre.Assets.Scripts.DecalSystem.DecalManager.BulletRaycast` | `public bool BulletRaycast(Vector3 origin, Vector3 direction, out RaycastHit hitInfo, float maxDistance)` |
| 0.61 | `SchellGames.Spectre.Assets.Scripts.Interactables.TrainLevel.GunAssassin.GunAssassinState.onGunAssassinShotWithClocheEvent` | (UnityEvent field) |
| 0.60 | `SchellGames.Spectre.Assets.Scripts.Interactables.TrainLevel.GunAssassin.GunAssassinState.AimGun` | `private IEnumerator AimGun()` |
| 0.60 | `SchellGames.Spectre.Assets.Scripts.Interactables.TrainLevel.GunAssassin.GunAssassinState.AimGunAtPlayer` | `private IEnumerator AimGunAtPlayer()` |
| 0.60 | `Steamworks.NativeMethods.ISteamHTMLSurface_Reload` | `public static extern void ISteamHTMLSurface_Reload(HHTMLBrowser unBrowserHandle)` |
| 0.60 | `Steamworks.SteamHTMLSurface.Reload` | `public static void Reload(HHTMLBrowser unBrowserHandle)` |
| 0.59 | `SchellGames.Spectre.Assets.Scripts.Interactables.HunterLodgeLevel.CrossbowBear.BearAttackState.DisableBearAttack` | `private void DisableBearAttack()` |
| 0.59 | `SchellGames.Spectre.Assets.Scripts.Interactables.HunterLodgeLevel.CrossbowBear.BearInActiveState.DisableBearAttack` | `private void DisableBearAttack()` |
| 0.59 | `SchellGames.Spectre.Assets.Scripts.Interactables.TrainLevel.ArmoredCarAssassin.ArmoredCarAssassinState.Attack` | `private void Attack()` |
| 0.59 | `SchellGames.Spectre.Assets.Scripts.Interactables.TrainLevel.GunAssassin.GunAssassinState.Attack` | `private void Attack()` |
| 0.59 | `SchellGames.Spectre.Assets.Scripts.Interactables.WindowLevel.SecurityGuards.SniperState.Shoot` | `private void Shoot()` |
| 0.59 | `IKMapping.BoneMap.Swing(Vector3,Vector3,float)` | `public void Swing(Vector3 pos1, Vector3 pos2, float weight)` |
| 0.59 | `IKMapping.BoneMap.Swing(Vector3,float)` | `public void Swing(Vector3 swingTarget, float weight)` |
| 0.59 | `IKSolver.Bone.Swing` | `public void Swing(Vector3 swingTarget, float weight = 1)` |
| 0.59 | `IKSolver.Bone.Swing2D` | `public void Swing2D(Vector3 swingTarget, float weight = 1)` |
| 0.58 | `RootMotion.Demos.MotionAbsorbCharacter.SwingStart` | `private void SwingStart()` |
| 0.57 | `RootMotion.FinalIK.Recoil.Fire` | `public void Fire(float magnitude)` |
| 0.57 | `SchellGames.Spectre.Assets.Scripts.Interactables.WindowLevel.VirusVat.VirusRocketState.FireBoosters` | `public void FireBoosters()` |
| 0.56 | `HoloToolkit.UI.Keyboard.KeyboardKeyFunc.FireFunctionKey` | `private void FireFunctionKey()` |
| 0.56 | `HoloToolkit.UI.Keyboard.KeyboardValueKey.FireAppendValue` | `private void FireAppendValue()` |
| 0.56 | `Valve.VR.InteractionSystem.ArcheryTarget.FireExposure` | `private void FireExposure()` |
| 0.56 | `Valve.VR.InteractionSystem.ArrowHand.FireArrow` | `private void FireArrow()` |
| 0.56 | `Valve.VR.InteractionSystem.FireSource.FireExposure` | `private void FireExposure()` |
| 0.56 | `SchellGames.Spectre.Assets.Scripts.InputManagement.VRGamePad.DoFocusedObjectRayCast` | `private float DoFocusedObjectRayCast(Ray reticleRay)` |
| 0.56 | `SchellGames.Spectre.Assets.Scripts.InputManagement.VRGamePad.DoReticleRayCast` | `private float DoReticleRayCast(Ray reticleRay)` |
| 0.55 | `OVR.OpenVR.CVRChaperone.ReloadInfo` | `public void ReloadInfo()` |
| 0.55 | `OVR.OpenVR.CVRChaperoneSetup.ReloadFromDisk` | `public void ReloadFromDisk(EChaperoneConfigFile configFile)` |
| 0.55 | `Turret.Part.AimAt` | `public void AimAt(Transform target)` |
| 0.54 | `RootMotion.Demos.SimpleAimingSystem.LimitAimTarget` | `private void LimitAimTarget()` |
| 0.54 | `SchellGames.Spectre.Assets.Scripts.GameManager.ReloadProgressAndRequestState` | `private IEnumerator ReloadProgressAndRequestState(IState state)` |
| 0.54 | `SchellGames.Spectre.Assets.Scripts.Interactables.HunterLodgeLevel.CrossbowBear.BearAttackState.ReloadArrow` | `protected IEnumerator ReloadArrow()` |
| 0.54 | `SchellGames.Spectre.Assets.Scripts.Interactables.SubLevel.SubDriveState.TriggerControlPanelFire` | `private IEnumerator TriggerControlPanelFire()` |
| 0.54 | `SchellGames.Spectre.Assets.Scripts.Interactables.SubLevel.SubDriveState.TriggerEngineFire` | `private IEnumerator TriggerEngineFire()` |
| 0.54 | `SchellGames.Spectre.Assets.Scripts.Interactables.TrainLevel.ArmoredCarAssassin.ArmoredCarAssassinState.Reload` | `private IEnumerator Reload()` |
| 0.54 | `SchellGames.Spectre.Assets.Scripts.Interactables.WindowLevel.VirusVat.VirusRocketState.DoFireBoosters` | `private IEnumerator DoFireBoosters()` |
| 0.54 | `IKSolver.Bone.SolverSwing` | `public static void SolverSwing(IKSolver.Bone[] bones, int index, Vector3 swingTarget, float weight = 1)` |
| 0.54 | `IKSolverVR.VirtualBone.SwingRotation` | `public static void SwingRotation(IKSolverVR.VirtualBone[] bones, int index, Vector3 swingTarget, float weight = 1)` |
| 0.54 | `JsonFx.Json.JsonConverter.CastDouble` | `public double CastDouble(object o)` |
| 0.54 | `JsonFx.Json.JsonConverter.CastFloat` | `public float CastFloat(object o)` |
| 0.54 | `RootMotion.FinalIK.RotationLimitSpline.LimitSwing` | `public Quaternion LimitSwing(Quaternion rotation)` |
| 0.53 | `SchellGames.Spectre.Assets.Scripts.InputManagement.VRHandCalibrationManager.ThrowCastException` | `private void ThrowCastException(VRInput input, int index)` |
| 0.51 | `OculusSampleFramework.ButtonController.FireInteractionEventsOnDepth` | `private void FireInteractionEventsOnDepth(InteractableCollisionDepth oldDepth, InteractableTool collidingTool, InteractionType interactionType)` |
| 0.51 | `SchellGames.Spectre.Assets.Scripts.Interactables.HunterLodgeLevel.CrossbowBear.BearAttackState.FireArrow` | `protected void FireArrow()` |
| ... | 55 more | |

## damage (27)

| score | id | signature |
|---|---|---|
| 0.89 | `SchellGames.Spectre.Assets.Scripts.Interactables.InteractableEntityState.ApplyBreakDamage` | `protected virtual bool ApplyBreakDamage(Collision collision)` |
| 0.87 | `SchellGames.Spectre.Assets.Scripts.Interactables.Player.PlayerEntity.Damage` | `public void Damage(float amount)` |
| 0.84 | `SchellGames.Spectre.Assets.Scripts.Interactables.WindowLevel.BreakableWindow.BreakableWindowState.ApplyBreakDamage` | `protected override bool ApplyBreakDamage(Collision collision)` |
| 0.83 | `SchellGames.Spectre.Assets.Scripts.Interactables.Player.PlayerEntity.ApplyDamageEffect` | `public void ApplyDamageEffect(PlayerDamageData effect)` |
| 0.83 | `Valve.VR.InteractionSystem.ArcheryTarget.onTakeDamage` | (UnityEvent field) |
| 0.82 | `Valve.VR.InteractionSystem.ArcheryTarget.ApplyDamage` | `private void ApplyDamage()` |
| 0.82 | `Valve.VR.InteractionSystem.ArcheryTarget.OnDamageTaken` | `private void OnDamageTaken()` |
| 0.82 | `Valve.VR.InteractionSystem.Balloon.ApplyDamage` | `private void ApplyDamage()` |
| 0.81 | `SchellGames.Spectre.Assets.Scripts.Interactables.CarLevel.PlaneHull.PlaneHullEntity.OnCarHit` | `public void OnCarHit(Collider other, CarHitTriggerPosition side)` |
| 0.73 | `RootMotion.FinalIK.HitReaction.Hit` | `public void Hit(Collider collider, Vector3 force, Vector3 point)` |
| 0.73 | `RootMotion.FinalIK.HitReactionVRIK.Hit` | `public void Hit(Collider collider, Vector3 force, Vector3 point)` |
| 0.64 | `SchellGames.Spectre.Assets.Scripts.Interactables.WindowLevel.VirusVat.VirusVatState.DelayedApplyDamage` | `private IEnumerator DelayedApplyDamage()` |
| 0.61 | `FocusManager.PointerData.UpdateHit(RaycastHit)` | `public void UpdateHit(RaycastHit hit)` |
| 0.61 | `FocusManager.PointerData.UpdateHit(RaycastResult,RaycastHit)` | `public void UpdateHit(RaycastResult result, RaycastHit hit)` |
| 0.61 | `FocusManager.PointerData.UpdateHit(float)` | `public void UpdateHit(float extent)` |
| 0.61 | `HitReaction.HitPoint.Hit` | `public void Hit(Vector3 force, Vector3 point)` |
| 0.61 | `HitReactionVRIK.Offset.Hit` | `public void Hit(Vector3 force, AnimationCurve[] curves, Vector3 point)` |
| 0.61 | `HoloToolkit.Unity.InputModule.GazeManager.UpdateHitDetails` | `public void UpdateHitDetails(FocusDetails focusDetails, RaycastHit hitInfo, bool isRegisteredForFocus)` |
| 0.59 | `SchellGames.Spectre.Assets.Scripts.Interactables.TrainLevel.SecureBox.SecureBoxClosedState.OnStrikeOut` | `private void OnStrikeOut()` |
| 0.57 | `SchellGames.Spectre.Assets.Scripts.Interactables.TrainLevel.SecureBox.SecureBoxClosedState.onStrikeOutEvent` | (UnityEvent field) |
| 0.56 | `Valve.VR.CVRScreenshots.TakeStereoScreenshot` | `public EVRScreenshotError TakeStereoScreenshot(ref uint pOutScreenshotHandle, string pchPreviewFilename, string pchVRFilename)` |
| 0.56 | `SteamVR_Utils.TakeStereoScreenshot` | `public static void TakeStereoScreenshot(uint screenshotHandle, GameObject target, int cellSize, float ipd, ref string previewFilename, ref string VRFilename)` |
| 0.55 | `HoloToolkit.Unity.InputModule.GazeManager.UpdateHitPosition` | `private void UpdateHitPosition()` |
| 0.54 | `SchellGames.Spectre.Assets.Scripts.Interactables.TrainLevel.SpearAssassin.SpearAssassinState.PlaySpearStrikeAnimation` | `private IEnumerator PlaySpearStrikeAnimation()` |
| 0.50 | `OculusSampleFramework.RayTool.FindPrimaryRaycastHit` | `private Interactable FindPrimaryRaycastHit(Vector3 rayOrigin, Vector3 rayDirection)` |
| 0.46 | `OVR.OpenVR.CVRScreenshots.TakeStereoScreenshot` | `public EVRScreenshotError TakeStereoScreenshot(ref uint pOutScreenshotHandle, string pchPreviewFilename, string pchVRFilename)` |
| 0.45 | `OculusSampleFramework.DistanceGrabber.HitInfoToGrabbable` | `private static DistanceGrabbable HitInfoToGrabbable(RaycastHit hitInfo)` |

## death (80)

| score | id | signature |
|---|---|---|
| 0.77 | `SchellGames.Spectre.Assets.Scripts.Interactables.Player.States.PlayerAliveState.DoDeath` | `private void DoDeath(PlayerDamageData killingBlow)` |
| 0.70 | `SchellGames.Spectre.Assets.Scripts.GameManager.RequestDeathState` | `public bool RequestDeathState()` |
| 0.70 | `SchellGames.Spectre.Assets.Scripts.Interactables.Player.PlayerEntity.Kill` | `public void Kill()` |
| 0.69 | `OculusSampleFramework.BoneCapsuleTriggerLogic.CleanUpDeadColliders` | `private void CleanUpDeadColliders()` |
| 0.64 | `HoloToolkit.Unity.UAudioManager.KillOldestInstance` | `private void KillOldestInstance(string eventName)` |
| 0.64 | `SG.Spectre.Assets.Scripts.Analytics.LevelAnalyticsTracker.IsSceneDeathRoom` | `private bool IsSceneDeathRoom(string scenename)` |
| 0.64 | `SchellGames.Spectre.Assets.Scripts.Interactables.GlobeStand.KillPlayer` | `private IEnumerator KillPlayer()` |
| 0.64 | `SchellGames.Spectre.Assets.Scripts.Interactables.Player.States.PlayerAliveState.DeathByExplosion` | `private IEnumerator DeathByExplosion(Explosive explosiveProperty)` |
| 0.64 | `SchellGames.Spectre.Assets.Scripts.Interactables.TrainLevel.SpearAssassin.SpearAssassinInActiveState.KillAssassin` | `private void KillAssassin()` |
| 0.64 | `SchellGames.Spectre.Assets.Scripts.Interactables.TrainLevel.SpearAssassin.SpearAssassinState.KillAssassin` | `private void KillAssassin()` |
| 0.64 | `SchellGames.Spectre.Assets.Scripts.Interactables.TrainLevel.SpearAssassin.SpearAssassinState.KillPlayer` | `private void KillPlayer()` |
| 0.62 | `ONSPPropagationMaterial.DestroyInternal` | `public void DestroyInternal()` |
| 0.62 | `OvrAvatar.DestroyHelperObjects` | `public void DestroyHelperObjects()` |
| 0.62 | `SG.Pooling.Pool.Destroy` | `public void Destroy()` |
| 0.62 | `SG.Pooling.PoolManager.Destroy` | `public void Destroy()` |
| 0.62 | `SG.Pooling.PoolManager.DestroyAllPools` | `public void DestroyAllPools(bool forceDestroy = True)` |
| 0.62 | `SG.Pooling.PoolManager.DestroyPool` | `public void DestroyPool(GameObject prefab, bool forceDestroy = True)` |
| 0.62 | `SchellGames.Spectre.Assets.Scripts.Interactables.WindowLevel.Chemicals.VialLimiter.DestroyVialImmediately` | `public void DestroyVialImmediately(ChemicalVialState vial)` |
| 0.60 | `System.Diagnostics.Process.Kill` | `public void Kill()` |
| 0.59 | `SchellGames.Spectre.Assets.Scripts.Interactables.WindowLevel.Chemicals.ChemicalVialState.DoDestroySelf` | `private void DoDestroySelf()` |
| 0.57 | `SG.GlobalEvents.UnityEventRaiser.OnDestroyEvents` | (UnityEvent field) |
| 0.57 | `SchellGames.Spectre.Assets.Scripts.Interactables.WindowLevel.Chemicals.ChemicalVialState.DestroySelf` | `public void DestroySelf(float delay = 0)` |
| 0.57 | `TouchWalls.EffectorLink.Destroy` | `public void Destroy(InteractionSystem interactionSystem)` |
| 0.55 | `UnityEngine.Playables.PlayableBehaviour.OnPlayableDestroy` | `public virtual void OnPlayableDestroy(Playable playable)` |
| 0.54 | `SchellGames.Spectre.Assets.Scripts.Interactables.WindowLevel.Chemicals.ChemicalVialState.DoDelayedDestroySelf` | `private IEnumerator DoDelayedDestroySelf(float delay)` |
| 0.52 | `ONSPPropagation.FMODPluginInterface.DestroyAudioGeometry` | `public int DestroyAudioGeometry(IntPtr geometry)` |
| 0.52 | `ONSPPropagation.FMODPluginInterface.DestroyAudioMaterial` | `public int DestroyAudioMaterial(IntPtr material)` |
| 0.52 | `ONSPPropagation.UnityNativeInterface.DestroyAudioGeometry` | `public int DestroyAudioGeometry(IntPtr geometry)` |
| 0.52 | `ONSPPropagation.UnityNativeInterface.DestroyAudioMaterial` | `public int DestroyAudioMaterial(IntPtr material)` |
| 0.52 | `ONSPPropagation.WwisePluginInterface.DestroyAudioGeometry` | `public int DestroyAudioGeometry(IntPtr geometry)` |
| 0.52 | `ONSPPropagation.WwisePluginInterface.DestroyAudioMaterial` | `public int DestroyAudioMaterial(IntPtr material)` |
| 0.52 | `OVRLipSync.DestroyContext` | `public static OVRLipSync.Result DestroyContext(uint context)` |
| 0.52 | `TMPro.TMP_SubMesh.DestroySelf` | `public void DestroySelf()` |
| 0.52 | `Valve.VR.CVROverlay.DestroyOverlay` | `public EVROverlayError DestroyOverlay(ulong ulOverlayHandle)` |
| 0.52 | `Oculus.Avatar.CAPI.ovrAvatarSpecificationRequest_Destroy` | `public static extern void ovrAvatarSpecificationRequest_Destroy(IntPtr specificationRequest)` |
| 0.52 | `Oculus.Avatar.CAPI.ovrAvatar_Destroy` | `public static extern void ovrAvatar_Destroy(IntPtr avatar)` |
| 0.52 | `SG.Pooling.PoolManagerExtensions.DestroyPool` | `public static void DestroyPool(GameObject prefab, PoolManager manager, bool forceDestroy = True)` |
| 0.52 | `SchellGames.Spectre.Assets.Scripts.Framework.Utility.UnityHelper.DestroyChildren` | `public static void DestroyChildren(Transform parent)` |
| 0.52 | `Steamworks.SteamGameServerInventory.DestroyResult` | `public static void DestroyResult(SteamInventoryResult_t resultHandle)` |
| 0.52 | `Steamworks.SteamInventory.DestroyResult` | `public static void DestroyResult(SteamInventoryResult_t resultHandle)` |
| 0.51 | `RootMotion.FinalIK.GrounderQuadruped.DestroyLegs` | `private void DestroyLegs(IK[] ikComponents)` |
| 0.51 | `SG.Pooling.Pool.CheckAndDestroyIllegalData` | `private bool CheckAndDestroyIllegalData(PoolInstanceData data)` |
| 0.51 | `SchellGames.Spectre.Assets.Scripts.Interactables.HunterLodgeLevel.MysteryMachineInteraction.MysteryMachineCore.DestroyCore` | `private void DestroyCore()` |
| 0.51 | `UnityStandardAssets.ImageEffects.ScreenSpaceAmbientOcclusion.DestroyMaterial` | `private static void DestroyMaterial(Material mat)` |
| 0.47 | `Steamworks.NativeMethods.ISteamGameServerNetworking_DestroyListenSocket` | `public static extern bool ISteamGameServerNetworking_DestroyListenSocket(SNetListenSocket_t hSocket, bool bNotifyRemoteEnd)` |
| 0.47 | `Steamworks.NativeMethods.ISteamGameServerNetworking_DestroySocket` | `public static extern bool ISteamGameServerNetworking_DestroySocket(SNetSocket_t hSocket, bool bNotifyRemoteEnd)` |
| 0.47 | `Steamworks.NativeMethods.ISteamNetworking_DestroyListenSocket` | `public static extern bool ISteamNetworking_DestroyListenSocket(SNetListenSocket_t hSocket, bool bNotifyRemoteEnd)` |
| 0.47 | `Steamworks.NativeMethods.ISteamNetworking_DestroySocket` | `public static extern bool ISteamNetworking_DestroySocket(SNetSocket_t hSocket, bool bNotifyRemoteEnd)` |
| 0.47 | `Steamworks.SteamGameServerNetworking.DestroyListenSocket` | `public static bool DestroyListenSocket(SNetListenSocket_t hSocket, bool bNotifyRemoteEnd)` |
| 0.47 | `Steamworks.SteamGameServerNetworking.DestroySocket` | `public static bool DestroySocket(SNetSocket_t hSocket, bool bNotifyRemoteEnd)` |
| 0.47 | `Steamworks.SteamNetworking.DestroyListenSocket` | `public static bool DestroyListenSocket(SNetListenSocket_t hSocket, bool bNotifyRemoteEnd)` |
| 0.47 | `Steamworks.SteamNetworking.DestroySocket` | `public static bool DestroySocket(SNetSocket_t hSocket, bool bNotifyRemoteEnd)` |
| 0.46 | `OVRLipSync.ovrLipSyncDll_DestroyContext` | `private static extern int ovrLipSyncDll_DestroyContext(uint context)` |
| 0.46 | `OVROverlay.DestroyLayer` | `private void DestroyLayer()` |
| 0.46 | `OVROverlay.DestroyLayerTextures` | `private void DestroyLayerTextures()` |
| 0.46 | `OVRSceneLoader.DestroyAllGameObjects` | `private void DestroyAllGameObjects()` |
| 0.46 | `SchellGames.Spectre.Assets.Scripts.Interactables.SubLevel.FlareGun.FlareProjectileState.CleanUpAndDestroy` | `private IEnumerator CleanUpAndDestroy(float delay)` |
| 0.42 | `OVR.OpenVR.CVROverlay.DestroyOverlay` | `public EVROverlayError DestroyOverlay(ulong ulOverlayHandle)` |
| 0.42 | `OVRCompositionUtil.SafeDestroy(GameObject)` | `public static void SafeDestroy(GameObject obj)` |
| 0.42 | `OVRCompositionUtil.SafeDestroy(GameObject)` | `public static void SafeDestroy(ref GameObject obj)` |
| ... | 20 more | |

## impact (500)

| score | id | signature |
|---|---|---|
| 0.99 | `ONSPReflectionZone.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `ONSPReflectionZone.OnTriggerExit` | `private void OnTriggerExit(Collider other)` |
| 0.99 | `OVR.AmbienceEmitter.OnTriggerEnter` | `public void OnTriggerEnter(Collider col)` |
| 0.99 | `OculusSampleFramework.BoneCapsuleTriggerLogic.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `OculusSampleFramework.BoneCapsuleTriggerLogic.OnTriggerExit` | `private void OnTriggerExit(Collider other)` |
| 0.99 | `OculusSampleFramework.GrabManager.OnTriggerEnter` | `private void OnTriggerEnter(Collider otherCollider)` |
| 0.99 | `OculusSampleFramework.GrabManager.OnTriggerExit` | `private void OnTriggerExit(Collider otherCollider)` |
| 0.99 | `RootMotion.Demos.MotionAbsorb.OnCollisionEnter` | `private void OnCollisionEnter(Collision c)` |
| 0.99 | `RootMotion.Demos.PlatformRotator.OnCollisionEnter` | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `RootMotion.Demos.PlatformRotator.OnCollisionExit` | `private void OnCollisionExit(Collision collision)` |
| 0.99 | `RootMotion.FinalIK.InteractionSystem.OnTriggerEnter` | `public void OnTriggerEnter(Collider c)` |
| 0.99 | `RootMotion.FinalIK.InteractionSystem.OnTriggerExit` | `public void OnTriggerExit(Collider c)` |
| 0.99 | `RootMotion.TriggerEventBroadcaster.OnTriggerEnter` | `private void OnTriggerEnter(Collider collider)` |
| 0.99 | `RootMotion.TriggerEventBroadcaster.OnTriggerExit` | `private void OnTriggerExit(Collider collider)` |
| 0.99 | `RootMotion.TriggerEventBroadcaster.OnTriggerStay` | `private void OnTriggerStay(Collider collider)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Achievements.AchievementTrigger.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.InputManagement.HandTrigger.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.InputManagement.HandTrigger.OnTriggerExit` | `private void OnTriggerExit(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.InputManagement.VRHandInput.OnTriggerEnter` | `protected virtual void OnTriggerEnter(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.InputManagement.VRHandInput.OnTriggerExit` | `protected virtual void OnTriggerExit(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.InputManagement.VRHandInput.OnTriggerStay` | `protected virtual void OnTriggerStay(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.ActiveInteractableEntity.OnCollisionEnter` | `public virtual void OnCollisionEnter(Collision collision)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.ActiveInteractableEntity.OnTriggerEnter` | `protected virtual void OnTriggerEnter(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.ActiveInteractableEntity.OnTriggerExit` | `protected virtual void OnTriggerExit(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.AntlerChandelier.OnCollisionEnter` | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.BlindVolume.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.BlindVolume.OnTriggerExit` | `private void OnTriggerExit(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.CarLevel.Cannon.Cannon.OnCollisionEnter` | `public override void OnCollisionEnter(Collision collision)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.CarLevel.Cannon.Cannon.OnCollisionExit` | `public void OnCollisionExit(Collision collision)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.CarLevel.Cannon.Cannon.OnTriggerEnter` | `protected override void OnTriggerEnter(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.CarLevel.CarHitTrigger.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.CarLevel.CargoDoor.CargoDoorEntity.OnCollisionEnter` | `public void OnCollisionEnter(Collision col)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.CarLevel.CargoDoor.InsideOutsideSensor.OnTriggerEnter` | `public void OnTriggerEnter(Collider col)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.CarLevel.CargoDoor.InsideOutsideSensor.OnTriggerExit` | `public void OnTriggerExit(Collider col)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.CarLevel.FlyingProp.OnCollisionEnter` | `public void OnCollisionEnter(Collision col)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.CarLevel.PlaneHull.PlaneHullEntity.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.CarLevel.Scorpion.Scorpion.OnCollisionEnter` | `public override void OnCollisionEnter(Collision collision)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.CollisionMessenger.OnCollisionEnter` | `private void OnCollisionEnter(Collision collision)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.CompoundTrigger.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.CompoundTrigger.OnTriggerExit` | `private void OnTriggerExit(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.ContainerVolume.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.ContainerVolume.OnTriggerExit` | `private void OnTriggerExit(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.CoreCrystal.OnTriggerExit` | `private void OnTriggerExit(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.CoreCrystal.OnTriggerStay` | `private void OnTriggerStay(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.CoreLaserTrap.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.CreditsInitialize.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.EjectLeverTrigger.OnTriggerEnter` | `public void OnTriggerEnter(Collider collider)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.GearLeverTrigger.OnTriggerEnter` | `public void OnTriggerEnter(Collider collider)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.GlobeStand.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.GlobeStand.OnTriggerExit` | `private void OnTriggerExit(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.HiddenVolume.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.HiddenVolume.OnTriggerExit` | `private void OnTriggerExit(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.HoleReturn.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.HunterLodgeLevel.CrossbowBear.BearAttackState.OnCollisionEnterInvoked` | `public override void OnCollisionEnterInvoked(Collision collision)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.HunterLodgeLevel.CrossbowBear.BearAttackState.OnExplosionImpact` | `protected override void OnExplosionImpact(Explosive explosiveProperty)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.HunterLodgeLevel.CrossbowBear.BearInActiveState.OnCollisionEnterInvoked` | `public override void OnCollisionEnterInvoked(Collision collision)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.HunterLodgeLevel.DialLockInteraction.DialNeedleTrigger.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.HunterLodgeLevel.MysteryMachineInteraction.MysteryMachineCore.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.HunterLodgeLevel.MysteryMachineInteraction.MysteryMachineCore.OnTriggerExit` | `private void OnTriggerExit(Collider other)` |
| 0.99 | `SchellGames.Spectre.Assets.Scripts.Interactables.IndicatorLight.OnTriggerEnter` | `private void OnTriggerEnter(Collider other)` |
| ... | 440 more | |

## item (129)

| score | id | signature |
|---|---|---|
| 0.82 | `SchellGames.Spectre.Assets.Scripts.Interactables.Player.PlayerEntity.Heal` | `public void Heal(float amount)` |
| 0.80 | `Steamworks.NativeMethods.ISteamGameServerInventory_ConsumeItem` | `public static extern bool ISteamGameServerInventory_ConsumeItem(out SteamInventoryResult_t pResultHandle, SteamItemInstanceID_t itemConsume, uint unQuantity)` |
| 0.80 | `Steamworks.NativeMethods.ISteamGameServerInventory_SendItemDropHeartbeat` | `public static extern void ISteamGameServerInventory_SendItemDropHeartbeat()` |
| 0.80 | `Steamworks.NativeMethods.ISteamInventory_ConsumeItem` | `public static extern bool ISteamInventory_ConsumeItem(out SteamInventoryResult_t pResultHandle, SteamItemInstanceID_t itemConsume, uint unQuantity)` |
| 0.80 | `Steamworks.NativeMethods.ISteamInventory_SendItemDropHeartbeat` | `public static extern void ISteamInventory_SendItemDropHeartbeat()` |
| 0.75 | `Valve.VR.InteractionSystem.ItemPackageSpawner.pickupEvent` | (UnityEvent field) |
| 0.75 | `Steamworks.NativeMethods.ISteamGameServerInventory_TriggerItemDrop` | `public static extern bool ISteamGameServerInventory_TriggerItemDrop(out SteamInventoryResult_t pResultHandle, SteamItemDef_t dropListDefinition)` |
| 0.75 | `Steamworks.NativeMethods.ISteamInventory_TriggerItemDrop` | `public static extern bool ISteamInventory_TriggerItemDrop(out SteamInventoryResult_t pResultHandle, SteamItemDef_t dropListDefinition)` |
| 0.70 | `SG.Vignettitor.VignetteData.VignetteGraph.CollectConnectedNodes` | `public virtual void CollectConnectedNodes()` |
| 0.69 | `HoloToolkit.UI.Keyboard.UICollection.CollectItems` | `private void CollectItems()` |
| 0.68 | `SchellGames.Spectre.Assets.Scripts.Interactables.HunterLodgeLevel.HelicopterInteraction.EscapeRopeBarState.BeginRopeDrop` | `public void BeginRopeDrop()` |
| 0.68 | `Steamworks.SteamGameServerInventory.TriggerItemDrop` | `public static bool TriggerItemDrop(out SteamInventoryResult_t pResultHandle, SteamItemDef_t dropListDefinition)` |
| 0.68 | `Steamworks.SteamInventory.TriggerItemDrop` | `public static bool TriggerItemDrop(out SteamInventoryResult_t pResultHandle, SteamItemDef_t dropListDefinition)` |
| 0.67 | `Localization.Transcriber.ObjectTranscriberCard.OnDropObject` | `private void OnDropObject(ActiveInteractableEntity entity)` |
| 0.67 | `RootMotion.Demos.PickUp2Handed.OnDrop` | `private void OnDrop(FullBodyBipedEffector effectorType, InteractionObject interactionObject)` |
| 0.65 | `Steamworks.SteamGameServerInventory.ConsumeItem` | `public static bool ConsumeItem(out SteamInventoryResult_t pResultHandle, SteamItemInstanceID_t itemConsume, uint unQuantity)` |
| 0.65 | `Steamworks.SteamGameServerInventory.SendItemDropHeartbeat` | `public static void SendItemDropHeartbeat()` |
| 0.65 | `Steamworks.SteamInventory.ConsumeItem` | `public static bool ConsumeItem(out SteamInventoryResult_t pResultHandle, SteamItemInstanceID_t itemConsume, uint unQuantity)` |
| 0.65 | `Steamworks.SteamInventory.SendItemDropHeartbeat` | `public static void SendItemDropHeartbeat()` |
| 0.63 | `UnityEngine.EventSystems.EventTrigger.OnDrop` | `public virtual void OnDrop(PointerEventData eventData)` |
| 0.62 | `SchellGames.UGUIFramework.UGUIGroupItem.OnItemClicked` | `protected void OnItemClicked()` |
| 0.62 | `Valve.VR.InteractionSystem.ItemPackageSpawner.TakeBackItem` | `private void TakeBackItem(Hand hand)` |
| 0.60 | `SchellGames.UGUIFramework.UGUIGroup.InsertItem` | `public virtual void InsertItem(UGUIGroupItem item, int index)` |
| 0.60 | `SG.Vignettitor.Runtime.RuntimeVignettitorDataController.UpgradeDataIfNecessary` | `public override void UpgradeDataIfNecessary()` |
| 0.60 | `SchellGames.Spectre.Assets.Scripts.InputManagement.VRHandInput.DropObject` | `public override void DropObject()` |
| 0.60 | `SchellGames.Spectre.Assets.Scripts.InputManagement.VRHandInputStates.VRHandLocalState.DropObject` | `public override void DropObject()` |
| 0.60 | `SchellGames.Spectre.Assets.Scripts.InputManagement.VRHandInputStates.VRHandState.DropObject` | `public virtual void DropObject()` |
| 0.60 | `SchellGames.Spectre.Assets.Scripts.InputManagement.VRHandInputStates.VRHandTKState.DropObject` | `public override void DropObject()` |
| 0.60 | `SchellGames.Spectre.Assets.Scripts.InputManagement.VRPointerDevice.DropObject` | `public override void DropObject()` |
| 0.60 | `SchellGames.Spectre.Assets.Scripts.InputManagement.ViveHandInput.DropObject` | `public override void DropObject()` |
| 0.60 | `Steamworks.NativeMethods.ISteamGameServerInventory_LoadItemDefinitions` | `public static extern bool ISteamGameServerInventory_LoadItemDefinitions()` |
| 0.60 | `Steamworks.NativeMethods.ISteamGameServerInventory_TransferItemQuantity` | `public static extern bool ISteamGameServerInventory_TransferItemQuantity(out SteamInventoryResult_t pResultHandle, SteamItemInstanceID_t itemIdSource, uint unQuantity, SteamItemInstanceID_t itemIdDest)` |
| 0.60 | `Steamworks.NativeMethods.ISteamInventory_LoadItemDefinitions` | `public static extern bool ISteamInventory_LoadItemDefinitions()` |
| 0.60 | `Steamworks.NativeMethods.ISteamInventory_TransferItemQuantity` | `public static extern bool ISteamInventory_TransferItemQuantity(out SteamInventoryResult_t pResultHandle, SteamItemInstanceID_t itemIdSource, uint unQuantity, SteamItemInstanceID_t itemIdDest)` |
| 0.60 | `Valve.VR.InteractionSystem.ItemPackageSpawner.dropEvent` | (UnityEvent field) |
| 0.57 | `SchellGames.Spectre.Assets.Scripts.Interactables.TrainLevel.PneumaticTubeSystem.PneumaticTubeControllerState.OnItemAdded` | `private void OnItemAdded()` |
| 0.57 | `SchellGames.Spectre.Assets.Scripts.Interactables.TrainLevel.PneumaticTubeSystem.PneumaticTubeControllerState.OnItemRemoved` | `private void OnItemRemoved()` |
| 0.56 | `Localization.Transcriber.ObjectTranscriberCard.CalculateCardOffset` | `private void CalculateCardOffset()` |
| 0.56 | `Localization.Transcriber.ObjectTranscriberCard.CardRotateViaButton` | `private void CardRotateViaButton(float xInput)` |
| 0.56 | `Localization.Transcriber.ObjectTranscriberCard.HideCard` | `private void HideCard()` |
| 0.56 | `Localization.Transcriber.ObjectTranscriberCard.ShowCard` | `private void ShowCard()` |
| 0.56 | `Localization.Transcriber.ObjectTranscriberCard.StopRotatingCard` | `private void StopRotatingCard()` |
| 0.55 | `SchellGames.Spectre.Assets.Scripts.InputManagement.VRHandInput.ProcessItemScroll` | `public virtual void ProcessItemScroll()` |
| 0.55 | `SchellGames.Spectre.Assets.Scripts.InputManagement.ViveHandInput.ProcessItemScroll` | `public override void ProcessItemScroll()` |
| 0.55 | `SchellGames.Spectre.Assets.Scripts.Interactables.ActiveInteractableEntity.Drop` | `public bool Drop()` |
| 0.55 | `SchellGames.Spectre.Assets.Scripts.Interactables.TrainLevel.PneumaticTubeSystem.PneumaticTubeControllerState.SendItem()` | `public void SendItem()` |
| 0.55 | `SchellGames.UGUIFramework.UGUIScrollGroup.InsertItem` | `public override void InsertItem(UGUIGroupItem item, int index)` |
| 0.55 | `SteamVR_FloatHistoryBuffer.IsDropSignificant` | `public bool IsDropSignificant(int atFrame = -1)` |
| 0.55 | `System.GC.Collect` | `public static void Collect()` |
| 0.55 | `Steamworks.NativeMethods.ISteamGameServerInventory_DestroyResult` | `public static extern void ISteamGameServerInventory_DestroyResult(SteamInventoryResult_t resultHandle)` |
| 0.55 | `Steamworks.NativeMethods.ISteamInventory_DestroyResult` | `public static extern void ISteamInventory_DestroyResult(SteamInventoryResult_t resultHandle)` |
| 0.54 | `SchellGames.Spectre.Assets.Scripts.Interactables.CarLevel.Bomb.States.RiggedBombPickUpState.DropDynamites` | `private void DropDynamites()` |
| 0.54 | `SchellGames.Spectre.Assets.Scripts.Interactables.HoleReturn.launchItem` | `private void launchItem(GameObject go)` |
| 0.54 | `Valve.VR.InteractionSystem.ItemPackageSpawner.ItemPackageNotValid` | `private void ItemPackageNotValid()` |
| 0.54 | `Valve.VR.InteractionSystem.ItemPackageSpawner.VerifyItemPackage` | `private void VerifyItemPackage()` |
| 0.53 | `TMPro.TMPro_EventManager.ON_DRAG_AND_DROP_MATERIAL_CHANGED` | `public static void ON_DRAG_AND_DROP_MATERIAL_CHANGED(GameObject sender, Material currentMaterial, Material newMaterial)` |
| 0.50 | `Steamworks.NativeMethods.ISteamGameServerInventory_CheckResultSteamID` | `public static extern bool ISteamGameServerInventory_CheckResultSteamID(SteamInventoryResult_t resultHandle, CSteamID steamIDExpected)` |
| 0.50 | `Steamworks.NativeMethods.ISteamGameServerInventory_DeserializeResult` | `public static extern bool ISteamGameServerInventory_DeserializeResult(out SteamInventoryResult_t pOutResultHandle, [In] [Out] byte[] pBuffer, uint unBufferSize, bool bRESERVED_MUST_BE_FALSE)` |
| 0.50 | `Steamworks.NativeMethods.ISteamGameServerInventory_ExchangeItems` | `public static extern bool ISteamGameServerInventory_ExchangeItems(out SteamInventoryResult_t pResultHandle, [In] [Out] SteamItemDef_t[] pArrayGenerate, [In] [Out] uint[] punArrayGenerateQuantity, uint unArrayGenerateLength, [In] [Out] SteamItemInstanceID_t[] pArrayDestroy, [In] [Out] uint[] punArrayDestroyQuantity, uint unArrayDestroyLength)` |
| 0.50 | `Steamworks.NativeMethods.ISteamGameServerInventory_GenerateItems` | `public static extern bool ISteamGameServerInventory_GenerateItems(out SteamInventoryResult_t pResultHandle, [In] [Out] SteamItemDef_t[] pArrayItemDefs, [In] [Out] uint[] punArrayQuantity, uint unArrayLength)` |
| ... | 69 more | |

## movement (76)

| score | id | signature |
|---|---|---|
| 0.82 | `SchellGames.Spectre.Assets.Scripts.Interactables.Office.Tutorial.TutorialState.JumpToStep` | `public void JumpToStep(TutorialStep step)` |
| 0.78 | `LocomotionTeleport.DoTeleport` | `public void DoTeleport()` |
| 0.78 | `LocomotionTeleport.OnUpdateTeleportDestination` | `public void OnUpdateTeleportDestination(bool isValidDestination, Nullable<Vector3> position, Nullable<Quaternion> rotation, Nullable<Quaternion> landingRotation)` |
| 0.73 | `SG.Vignettitor.Graph.States.AnimatePanState.OnDashMouseDown` | `public override void OnDashMouseDown(Vector2 position)` |
| 0.73 | `SG.Vignettitor.Graph.States.AnimatePanState.OnDashMouseMove` | `public override void OnDashMouseMove(Vector2 position)` |
| 0.73 | `SG.Vignettitor.Graph.States.AnimatePanState.OnDashMouseUp` | `public override void OnDashMouseUp(Vector2 position)` |
| 0.73 | `SG.Vignettitor.Graph.States.ConnectionEditState.OnDashMouseDown` | `public override void OnDashMouseDown(Vector2 position)` |
| 0.73 | `SG.Vignettitor.Graph.States.EditAnnotationState.OnDashMouseDown` | `public override void OnDashMouseDown(Vector2 position)` |
| 0.73 | `SG.Vignettitor.Graph.States.EditAnnotationState.OnDashMouseMove` | `public override void OnDashMouseMove(Vector2 position)` |
| 0.73 | `SG.Vignettitor.Graph.States.EditAnnotationState.OnDashMouseUp` | `public override void OnDashMouseUp(Vector2 position)` |
| 0.73 | `SG.Vignettitor.Graph.States.EditNodeState.OnDashMouseDown` | `public override void OnDashMouseDown(Vector2 position)` |
| 0.73 | `SG.Vignettitor.Graph.States.GraphEditorState.OnDashMouseDown` | `public virtual void OnDashMouseDown(Vector2 position)` |
| 0.73 | `SG.Vignettitor.Graph.States.GraphEditorState.OnDashMouseMove` | `public virtual void OnDashMouseMove(Vector2 position)` |
| 0.73 | `SG.Vignettitor.Graph.States.GraphEditorState.OnDashMouseUp` | `public virtual void OnDashMouseUp(Vector2 position)` |
| 0.73 | `SG.Vignettitor.Graph.States.SelectedNodeState.OnDashMouseDown` | `public override void OnDashMouseDown(Vector2 position)` |
| 0.73 | `SG.Vignettitor.VignettitorCore.States.ConnectDragState.OnDashMouseDown` | `public override void OnDashMouseDown(Vector2 position)` |
| 0.73 | `SG.Vignettitor.VignettitorCore.States.ConnectDragState.OnDashMouseMove` | `public override void OnDashMouseMove(Vector2 position)` |
| 0.73 | `SG.Vignettitor.VignettitorCore.States.ConnectDragState.OnDashMouseUp` | `public override void OnDashMouseUp(Vector2 position)` |
| 0.70 | `LocomotionTeleport.RecycleTeleportDestination` | `public void RecycleTeleportDestination(TeleportDestination oldDestination)` |
| 0.70 | `SchellGames.Spectre.Assets.Scripts.Interactables.Office.MissionBriefing.MissionBriefingState.JumpToSlide` | `public void JumpToSlide(int index)` |
| 0.70 | `TeleportDestination.UpdateTeleportDestination` | `public virtual void UpdateTeleportDestination(bool isValidDestination, Nullable<Vector3> position, Nullable<Quaternion> rotation, Nullable<Quaternion> landingRotation)` |
| 0.70 | `Valve.VR.InteractionSystem.Teleport.CancelTeleportHint` | `public void CancelTeleportHint()` |
| 0.70 | `Valve.VR.InteractionSystem.Teleport.HideTeleportPointer` | `public void HideTeleportPointer()` |
| 0.70 | `Valve.VR.InteractionSystem.Teleport.ShowTeleportHint` | `public void ShowTeleportHint()` |
| 0.70 | `Valve.VR.InteractionSystem.TeleportMarkerBase.TeleportPlayer` | `public virtual void TeleportPlayer(Vector3 pointedAtPosition)` |
| 0.70 | `IKSolverVR.Locomotion.onLeftFootstep` | (UnityEvent field) |
| 0.70 | `IKSolverVR.Locomotion.onRightFootstep` | (UnityEvent field) |
| 0.67 | `HoloToolkit.Unity.InputModule.MixedRealityTeleport.FinishTeleport` | `private void FinishTeleport()` |
| 0.65 | `HoloToolkit.Unity.InputModule.MixedRealityTeleport.StartTeleport` | `public void StartTeleport()` |
| 0.65 | `Valve.VR.InteractionSystem.Teleport.IsEligibleForTeleport` | `public bool IsEligibleForTeleport(Hand hand)` |
| 0.65 | `Valve.VR.InteractionSystem.TeleportPoint.TeleportToScene` | `public void TeleportToScene()` |
| 0.64 | `LocomotionSampleSupport.SetupLeftStrafeRightTeleport` | `private void SetupLeftStrafeRightTeleport()` |
| 0.64 | `LocomotionSampleSupport.SetupNodeTeleport` | `private void SetupNodeTeleport()` |
| 0.64 | `LocomotionSampleSupport.SetupTeleportDefaults` | `private void SetupTeleportDefaults()` |
| 0.64 | `LocomotionSampleSupport.SetupTwoStickTeleport` | `private void SetupTwoStickTeleport()` |
| 0.64 | `LocomotionTeleport.CreateNewTeleportDestination` | `protected void CreateNewTeleportDestination()` |
| 0.64 | `Valve.VR.InteractionSystem.Teleport.InitiateTeleportFade` | `private void InitiateTeleportFade()` |
| 0.64 | `Valve.VR.InteractionSystem.Teleport.TeleportPlayer` | `private void TeleportPlayer()` |
| 0.64 | `Valve.VR.InteractionSystem.Teleport.TryTeleportPlayer` | `private void TryTeleportPlayer()` |
| 0.64 | `Valve.VR.InteractionSystem.Teleport.UpdateTeleportColors` | `private void UpdateTeleportColors()` |
| 0.60 | `OVRPlayerController.Jump` | `public bool Jump()` |
| 0.60 | `SchellGames.Spectre.Assets.Scripts.Interactables.CarLevel.PlaneHull.PlaneHullEntity.Brake` | `public void Brake()` |
| 0.59 | `LocomotionTeleport.CancelTeleportStateCoroutine` | `protected IEnumerator CancelTeleportStateCoroutine()` |
| 0.59 | `LocomotionTeleport.PostTeleportStateCoroutine` | `protected IEnumerator PostTeleportStateCoroutine()` |
| 0.59 | `LocomotionTeleport.PreTeleportStateCoroutine` | `protected IEnumerator PreTeleportStateCoroutine()` |
| 0.59 | `RootMotion.Demos.CharacterThirdPerson.Jump` | `protected virtual bool Jump()` |
| 0.59 | `TeleportOrientationHandler360.InitializeTeleportDestination` | `protected override void InitializeTeleportDestination()` |
| 0.59 | `TeleportOrientationHandler360.UpdateTeleportDestination` | `protected override void UpdateTeleportDestination()` |
| 0.59 | `TeleportOrientationHandlerHMD.InitializeTeleportDestination` | `protected override void InitializeTeleportDestination()` |
| 0.59 | `TeleportOrientationHandlerHMD.UpdateTeleportDestination` | `protected override void UpdateTeleportDestination()` |
| 0.59 | `TeleportOrientationHandlerThumbstick.InitializeTeleportDestination` | `protected override void InitializeTeleportDestination()` |
| 0.59 | `TeleportOrientationHandlerThumbstick.UpdateTeleportDestination` | `protected override void UpdateTeleportDestination()` |
| 0.59 | `TeleportTransitionBlink.LocomotionTeleportOnEnterStateTeleporting` | `protected override void LocomotionTeleportOnEnterStateTeleporting()` |
| 0.59 | `TeleportTransitionInstant.LocomotionTeleportOnEnterStateTeleporting` | `protected override void LocomotionTeleportOnEnterStateTeleporting()` |
| 0.59 | `TeleportTransitionWarp.LocomotionTeleportOnEnterStateTeleporting` | `protected override void LocomotionTeleportOnEnterStateTeleporting()` |
| 0.59 | `Valve.VR.InteractionSystem.Teleport.IsTeleportButtonDown` | `private bool IsTeleportButtonDown(Hand hand)` |
| 0.59 | `Valve.VR.InteractionSystem.Teleport.TeleportHintCoroutine` | `private IEnumerator TeleportHintCoroutine()` |
| 0.59 | `Valve.VR.InteractionSystem.Teleport.WasTeleportButtonPressed` | `private bool WasTeleportButtonPressed(Hand hand)` |
| 0.59 | `Valve.VR.InteractionSystem.Teleport.WasTeleportButtonReleased` | `private bool WasTeleportButtonReleased(Hand hand)` |
| 0.57 | `IKSolverVR.Footstep.StepTo` | `public void StepTo(Vector3 p, Quaternion rootRotation)` |
| ... | 16 more | |

## progression (199)

| score | id | signature |
|---|---|---|
| 0.74 | `SchellGames.Spectre.Assets.Scripts.Interactables.Office.Projector.ProjectorEntity.DoLevelLoadMissionBriefingPostSocket` | `private void DoLevelLoadMissionBriefingPostSocket()` |
| 0.73 | `SchellGames.Spectre.Assets.Scripts.Credits.CreditsAnimation.OnCreditsAnimationComplete` | `public void OnCreditsAnimationComplete()` |
| 0.73 | `SchellGames.Spectre.Assets.Scripts.Prototype.PrototypeBehaviour.OnUnlock` | `public virtual void OnUnlock(ActiveInteractableEntity entity)` |
| 0.73 | `SchellGames.UGUIFramework.UGUIPanel.OnInTransitionComplete` | `public void OnInTransitionComplete()` |
| 0.73 | `SchellGames.UGUIFramework.UGUIPanel.OnOutTransitionComplete` | `public void OnOutTransitionComplete()` |
| 0.72 | `SchellGames.Spectre.Assets.Scripts.Interactables.WindowLevel.VirusVat.VirusRocketState.AwardLevelComplete` | `public void AwardLevelComplete()` |
| 0.72 | `SchellGames.Spectre.Assets.Scripts.Levels.LevelManager.LevelComplete` | `public void LevelComplete()` |
| 0.71 | `SchellGames.Spectre.Assets.Scripts.Interactables.SubLevel.ControlPanel.SubControlPanelState.OnOxygenLevelChanged` | `private void OnOxygenLevelChanged(float value)` |
| 0.71 | `SchellGames.Spectre.Assets.Scripts.Interactables.SubLevel.ControlPanel.SubControlPanelState.OnWaterLevelChanged` | `private void OnWaterLevelChanged(float value)` |
| 0.71 | `SchellGames.Spectre.Assets.Scripts.Interactables.SubLevel.SubDriveState.OnDepthLevelChanged` | `private void OnDepthLevelChanged(float value)` |
| 0.70 | `Oculus.Platform.Samples.VrHoops.RemotePlayer.ReceiveRemoteScore` | `public void ReceiveRemoteScore(uint score)` |
| 0.69 | `Oculus.Platform.Samples.SimplePlatformSample.DataEntry.achievementUnlockCallback` | `private void achievementUnlockCallback(Message msg)` |
| 0.69 | `Oculus.Platform.Samples.SimplePlatformSample.DataEntry.unlockAchievement` | `private void unlockAchievement(string achievementName)` |
| 0.69 | `SchellGames.Spectre.Assets.Scripts.Interactables.WindowLevel.VirusVat.VirusRocketState.DoAwardLevelComplete` | `private IEnumerator DoAwardLevelComplete()` |
| 0.69 | `SchellGames.Spectre.Assets.Scripts.Interactables.WindowLevel.VirusVat.VirusRocketState.PlayLoseFX` | `public void PlayLoseFX()` |
| 0.69 | `SchellGames.Spectre.Assets.Scripts.Interactables.WindowLevel.VirusVat.VirusRocketState.PlayLoseSound` | `public void PlayLoseSound()` |
| 0.69 | `SchellGames.Spectre.Assets.Scripts.Interactables.WindowLevel.VirusVat.VirusRocketState.PlayWinFX` | `public void PlayWinFX()` |
| 0.69 | `SchellGames.Spectre.Assets.Scripts.Interactables.WindowLevel.VirusVat.VirusRocketState.PlayWinSound` | `public void PlayWinSound()` |
| 0.69 | `SchellGames.Spectre.Assets.Scripts.States.LevelSubStates.LevelRunningState.OnPlayerWin` | `public void OnPlayerWin()` |
| 0.68 | `HoloToolkit.Sharing.RoomManagerAdapter.OnAnchorUploadComplete` | `public override void OnAnchorUploadComplete(bool successful, XString failureReason)` |
| 0.68 | `HoloToolkit.Sharing.RoomManagerListener.OnAnchorUploadComplete` | `public virtual void OnAnchorUploadComplete(bool successful, XString failureReason)` |
| 0.68 | `HoloToolkit.Unity.InputModule.InputManager.RaiseDictationComplete` | `public void RaiseDictationComplete(IInputSource source, uint sourceId, string dictationResult, AudioClip dictationAudioClip, object[] tags)` |
| 0.68 | `SchellGames.Spectre.Assets.Scripts.Achievements.AchievementItem.DoUnlock` | `public void DoUnlock()` |
| 0.68 | `SchellGames.Spectre.Assets.Scripts.GameManager.OnVivePortLicenseCheckComplete` | `public void OnVivePortLicenseCheckComplete(bool isSuccess)` |
| 0.68 | `SchellGames.Spectre.Assets.Scripts.Prototype.Hand_P.OnUnlock` | `public override void OnUnlock(ActiveInteractableEntity entity)` |
| 0.67 | `SG.Pooling.PoolObject.OnPreSpawn` | `protected virtual void OnPreSpawn()` |
| 0.67 | `SG.Pooling.PoolObject.OnSpawn` | `protected virtual void OnSpawn()` |
| 0.67 | `SG.Spectre.Assets.Scripts.SceneLoader.OnSceneFadeOutCompleteEvent` | `private void OnSceneFadeOutCompleteEvent()` |
| 0.65 | `SG.Pooling.PoolObject.Spawn` | `public void Spawn()` |
| 0.65 | `Valve.VR.InteractionSystem.BalloonSpawner.SpawnBalloonFromEvent` | `public void SpawnBalloonFromEvent(int color)` |
| 0.65 | `Valve.VR.InteractionSystem.SpawnAndAttachToHand.SpawnAndAttach` | `public void SpawnAndAttach(Hand passedInhand)` |
| 0.64 | `SG.Vignettitor.VignettePlayerExecutor.OnLevelStateExit` | `private void OnLevelStateExit()` |
| 0.64 | `SchellGames.Spectre.Assets.Scripts.EventHelpers.OneOffHeadObject.OnLevelStateExit` | `private void OnLevelStateExit()` |
| 0.64 | `SchellGames.Spectre.Assets.Scripts.EventHelpers.RecycleSmartClipsOnSceneChange.OnLevelStateExit` | `private void OnLevelStateExit()` |
| 0.63 | `SG.Core.SgMath.RoundTo` | `public static float RoundTo(float value, float increment)` |
| 0.63 | `SchellGames.Spectre.Assets.Scripts.Framework.Utility.MathHelper.RoundTo` | `public static float RoundTo(float value, float increment)` |
| 0.62 | `Oculus.Platform.Samples.VrHoops.P2PManager.SendScoreUpdate` | `public void SendScoreUpdate(uint score)` |
| 0.62 | `RoomManager.OnLaunchInviteWorkflowComplete` | `private void OnLaunchInviteWorkflowComplete(Message msg)` |
| 0.62 | `SG.Vignettitor.VignettitorCore.Vignettitor.CompletePaste` | `private void CompletePaste(VignettePasteResult result, Vector2 offset)` |
| 0.62 | `SchellGames.Spectre.Assets.Scripts.Framework.PopUpSystem.PopUpManager.OnFadeInComplete` | `private void OnFadeInComplete()` |
| 0.62 | `SchellGames.Spectre.Assets.Scripts.GameManager.OnOculusEntitlementsCheckComplete` | `private void OnOculusEntitlementsCheckComplete(Message msg)` |
| 0.62 | `SchellGames.Spectre.Assets.Scripts.GameManager.OnOculusInitializedComplete` | `private void OnOculusInitializedComplete(Message msg)` |
| 0.62 | `SchellGames.Spectre.Assets.Scripts.Interactables.HunterLodgeLevel.DeskTerminalInteraction.DeskTerminalActivatedState.OnUnlock` | `protected override void OnUnlock()` |
| 0.62 | `SchellGames.Spectre.Assets.Scripts.Interactables.InteractableEntityAnimationRequest.OnAnimationRequestComplete` | `private void OnAnimationRequestComplete()` |
| 0.62 | `SchellGames.Spectre.Assets.Scripts.Interactables.PassiveInteractableEntity.OnActionAnimationComplete` | `private void OnActionAnimationComplete()` |
| 0.62 | `SchellGames.Spectre.Assets.Scripts.Interactables.SharedStates.LockState.OnUnlock` | `protected virtual void OnUnlock()` |
| 0.62 | `SchellGames.Spectre.Assets.Scripts.Interactables.SharedStates.LockState.OnUnlockOnExit` | `protected void OnUnlockOnExit()` |
| 0.62 | `SchellGames.Spectre.Assets.Scripts.States.LevelSubStates.LevelPausedState.OnFadeInTransitionComplete` | `private void OnFadeInTransitionComplete()` |
| 0.62 | `SchellGames.Spectre.Assets.Scripts.States.LevelSubStates.LevelPausedState.OnQuitFadeOutComplete` | `private void OnQuitFadeOutComplete()` |
| 0.62 | `SchellGames.Spectre.Assets.Scripts.States.LevelSubStates.LevelRunningState.OnFadeInTransitionComplete` | `private void OnFadeInTransitionComplete()` |
| 0.62 | `SchellGames.Spectre.Assets.Scripts.States.SpectreGameState.OnFadeInComplete` | `protected virtual void OnFadeInComplete()` |
| 0.62 | `SchellGames.Spectre.Assets.Scripts.States.WinState.OnFadeInComplete` | `protected override void OnFadeInComplete()` |
| 0.61 | `SchellGames.Spectre.Assets.Scripts.EventHelpers.WinThisLevel.Win` | `public void Win()` |
| 0.60 | `HoloToolkit.Unity.InputModule.MotionControllerVisualizer.SpawnTouchpadVisualizer` | `public GameObject SpawnTouchpadVisualizer(Transform parentTransform)` |
| 0.60 | `SG.Pooling.Pool.Spawn(Vector3,Quaternion,GameObject,Action<GameObject>)` | `public GameObject Spawn(Vector3 position, Quaternion rotation, GameObject parent, Action<GameObject> preSpawnCallback)` |
| 0.60 | `SG.Pooling.Pool.Spawn(bool,bool,Vector3,Quaternion,GameObject,Action<GameObject>)` | `public GameObject Spawn(out bool newInstance, out bool recycledInstance, Vector3 position, Quaternion rotation, GameObject parent, Action<GameObject> preSpawnCallback)` |
| 0.60 | `SG.Pooling.PoolManager.Spawn` | `public GameObject Spawn(GameObject prefab, Vector3 position, Quaternion rotation, GameObject parent, Action<GameObject> preSpawnCallback)` |
| 0.60 | `Valve.VR.InteractionSystem.BalloonSpawner.SpawnBalloon` | `public GameObject SpawnBalloon(Balloon.BalloonColor color = 0)` |
| 0.60 | `SG.DebugConsole.UGUI.InputFieldExtended.GraphicUpdateComplete` | `public void GraphicUpdateComplete()` |
| 0.60 | `SG.DebugConsole.UGUI.InputFieldExtended.LayoutComplete` | `public void LayoutComplete()` |
| ... | 139 more | |

## signal (75)

| score | id | signature |
|---|---|---|
| 0.45 | `InteractionObject.InteractionEvent.unityEvent` | (UnityEvent field) |
| 0.45 | `LanguageSelectionMenuUI.CollapseEvent.unityEvent` | (UnityEvent field) |
| 0.45 | `LevelDebuggingHelper.DebugButtonInfo.OnButtonPressedEvent` | (UnityEvent field) |
| 0.45 | `SG.Audio.AudioSmartClipEvent.OnRaiseAlways` | (UnityEvent field) |
| 0.45 | `SG.Audio.AudioSmartClipEvent.OnRaiseAudioSuccess` | (UnityEvent field) |
| 0.45 | `SG.GlobalEvents.GlobalEventListener.Response` | (UnityEvent field) |
| 0.45 | `SG.GlobalEvents.UnityEventRaiser.AwakeEvents` | (UnityEvent field) |
| 0.45 | `SG.GlobalEvents.UnityEventRaiser.OnDisableEvents` | (UnityEvent field) |
| 0.45 | `SG.GlobalEvents.UnityEventRaiser.OnEnableEvents` | (UnityEvent field) |
| 0.45 | `SG.GlobalEvents.UnityEventRaiser.StartEvents` | (UnityEvent field) |
| 0.45 | `SG.PlayStation4.PlayStationVRManager._onDeviceStarted` | (UnityEvent field) |
| 0.45 | `SG.PlayStation4.PlayStationVRManager._onDeviceStopped` | (UnityEvent field) |
| 0.45 | `SG.PlayStation4.PlayStationVRManager._onRecenterCamera` | (UnityEvent field) |
| 0.45 | `SG.UserInterface.RepeatButton._onRepeat` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.InteractableEntityState.onBreakEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.InteractableEntityState.onCutEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.InteractableEntityState.onDissolveEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.InteractableEntityState.onExtinguishEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.InteractableEntityState.onIgniteEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.InteractableEntityState.onLaunchEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.InteractableEntityState.onPenetrateEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.InteractableEntityState.onPreBreakEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.InteractableEntityState.onShotEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.InteractableEntityState.onUseEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.Office.Radio.ToggleButtonNoAnimatorState.onToggleDownEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.Office.Radio.ToggleButtonNoAnimatorState.onToggleUpEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.Office.Radio.ToggleButtonState.onToggleDownEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.Office.Radio.ToggleButtonState.onToggleUpEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.PassiveInteractableEntity.onActionAnimationBeginEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.PickUpSocket.onSocketEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.PickUpSocket.onSocketingBeginsEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.PickUpSocket.onUnSocketEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.SharedStates.GenericButtonNoAnimatorState.onButtonPressedEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.SharedStates.GenericButtonState.onButtonPressedEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.SharedStates.GenericToggleButtonState.onButtonPressedEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.SharedStates.GenericToggleButtonState.onButtonReleasedEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.SharedStates.LinearAttachState.onGrabBegin` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.SharedStates.LinearAttachState.onGrabEnd` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.SharedStates.PickUpState.onEatEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.SharedStates.PickUpState.onFirstTimePickedUpEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.SharedStates.PickUpState.onPickedUpEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.SharedStates.PickUpState.onReleasedEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.SharedStates.PickUpState.onSocketedEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.SharedStates.PickUpState.onUnsocketedEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.SharedStates.PickUpState.onWearEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.SharedStates.PickUpState.onWearRemovedEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.SharedStates.RotationalAttachState.onGrabBegin` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.SharedStates.RotationalAttachState.onGrabEnd` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.SocketData.specificSocketEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.SocketData.specificSocketingBeginsEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.SocketData.specificUnSocketEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.SpaceLevel.FixedScrewState.onUnscrewedEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.SpaceLevel.FlushReaction.reactionEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.SpaceLevel.PowerDrillState.onUnscrewBegins` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.SpaceLevel.SpaceToilet.onEjectEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.SpaceLevel.SpaceToilet.onFlushEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.TrainLevel.Phone.TrainPhoneState.onRoomServiceButtonPressedDuringPlaneAssassin` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.TrainLevel.PlaneAssassin.PlaneAssassinState.onPlaneDestroyedEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.TrainLevel.SecureBox.SecureBoxClosedState.onValidCombinationEnteredEvent` | (UnityEvent field) |
| 0.45 | `SchellGames.Spectre.Assets.Scripts.Interactables.TrainLevel.SpearAssassin.SpearAssassinInActiveState.onAssassinKilledEvent` | (UnityEvent field) |
| ... | 15 more | |

## status (18)

| score | id | signature |
|---|---|---|
| 0.78 | `SchellGames.Spectre.Assets.Scripts.Prototype.PrototypeBehaviour.OnFreeze` | `public virtual void OnFreeze(ActiveInteractableEntity entity)` |
| 0.67 | `SchellGames.Spectre.Assets.Scripts.Interactables.TrainLevel.SpearAssassin.SpearAssassinInActiveState.onAssassinStunKilledEvent` | (UnityEvent field) |
| 0.67 | `SchellGames.Spectre.Assets.Scripts.Interactables.TrainLevel.SpearAssassin.SpearAssassinState.onAssassinStunKilledEvent` | (UnityEvent field) |
| 0.65 | `SchellGames.Spectre.Assets.Scripts.Interactables.CarLevel.PoisonousGas.DisablePoisonGas` | `public void DisablePoisonGas()` |
| 0.65 | `SchellGames.Spectre.Assets.Scripts.Interactables.SharedStates.PickUpState.RequestFreezeState` | `public void RequestFreezeState()` |
| 0.64 | `Valve.VR.InteractionSystem.CircularDrive.Freeze` | `private void Freeze(Hand hand)` |
| 0.64 | `Valve.VR.InteractionSystem.CircularDrive.UnFreeze` | `private void UnFreeze()` |
| 0.61 | `SchellGames.Spectre.Assets.Scripts.Interactables.Player.States.PlayerAliveState.Stun` | `private void Stun()` |
| 0.60 | `SchellGames.Spectre.Assets.Scripts.Interactables.ActiveInteractableEntity.DisableBlindVolume` | `public void DisableBlindVolume()` |
| 0.60 | `SchellGames.Spectre.Assets.Scripts.Interactables.ActiveInteractableEntity.EnableBlindVolume` | `public void EnableBlindVolume()` |
| 0.60 | `Valve.VR.InteractionSystem.CircularDrive.onFrozenDistanceThreshold` | (UnityEvent field) |
| 0.56 | `SchellGames.Spectre.Assets.Scripts.Interactables.Player.States.PlayerAliveState.StunSequence` | `private IEnumerator StunSequence()` |
| 0.55 | `SchellGames.Spectre.Assets.Scripts.Levels.LevelManager.IsObjectFrozenEntity` | `public bool IsObjectFrozenEntity(GameObject obj)` |
| 0.55 | `System.Runtime.Remoting.Contexts.Context.Freeze` | `public virtual void Freeze()` |
| 0.54 | `RootMotion.Demos.SlowMo.IsSlowMotion` | `private bool IsSlowMotion()` |
| 0.51 | `SteamVR_RenderModel.Sleep` | `private static void Sleep()` |
| 0.47 | `UnityEngine.Rigidbody.Sleep` | `public void Sleep()` |
| 0.42 | `System.Threading.Thread.Sleep` | `public static void Sleep(int millisecondsTimeout)` |

## ui (197)

| score | id | signature |
|---|---|---|
| 0.78 | `SchellGames.Spectre.Assets.Scripts.InputManagement.VRRig.OnGamePause` | `public void OnGamePause(bool paused)` |
| 0.78 | `SchellGames.Spectre.Assets.Scripts.Interactables.InteractableEntityState.OnVRInputButton1Click` | `public virtual void OnVRInputButton1Click(VRInput vrInput)` |
| 0.78 | `SchellGames.Spectre.Assets.Scripts.Interactables.InteractableEntityState.OnVRInputButton2Click` | `public virtual void OnVRInputButton2Click(VRInput vrInput)` |
| 0.78 | `SchellGames.Spectre.Assets.Scripts.Interactables.InteractableEntityState.OnVRInputPrimaryClick` | `public virtual void OnVRInputPrimaryClick(VRInput vrInput)` |
| 0.78 | `SchellGames.Spectre.Assets.Scripts.Interactables.InteractableEntityState.OnVRInputSecondaryClick` | `public virtual void OnVRInputSecondaryClick(VRInput vrInput)` |
| 0.78 | `SchellGames.Spectre.Assets.Scripts.Interactables.PuzzleEntity.OnEntityPause` | `public virtual void OnEntityPause()` |
| 0.78 | `SteamVR_TrackedController.OnMenuClicked` | `public virtual void OnMenuClicked(ClickedEventArgs e)` |
| 0.78 | `SteamVR_TrackedController.OnMenuUnclicked` | `public virtual void OnMenuUnclicked(ClickedEventArgs e)` |
| 0.73 | `HoloToolkit.UI.Keyboard.KeyboardInputField.OnPointerClick` | `public override void OnPointerClick(PointerEventData eventData)` |
| 0.73 | `SG.DebugConsole.UGUI.InputFieldExtended.OnPointerClick` | `public virtual void OnPointerClick(PointerEventData eventData)` |
| 0.73 | `SchellGames.Spectre.Assets.Scripts.Interactables.ActiveInteractableEntity.OnVRInputButton1Click` | `public virtual void OnVRInputButton1Click(VRInput vrInput)` |
| 0.73 | `SchellGames.Spectre.Assets.Scripts.Interactables.ActiveInteractableEntity.OnVRInputButton2Click` | `public virtual void OnVRInputButton2Click(VRInput vrInput)` |
| 0.73 | `SchellGames.Spectre.Assets.Scripts.Interactables.ActiveInteractableEntity.OnVRInputPrimaryClick` | `public virtual void OnVRInputPrimaryClick(VRInput vrInput)` |
| 0.73 | `SchellGames.Spectre.Assets.Scripts.Interactables.ActiveInteractableEntity.OnVRInputSecondaryClick` | `public virtual void OnVRInputSecondaryClick(VRInput vrInput)` |
| 0.73 | `SchellGames.Spectre.Assets.Scripts.Interactables.PuzzleEntity.OnEntityResume` | `public virtual void OnEntityResume()` |
| 0.73 | `SchellGames.Spectre.Assets.Scripts.Interactables.SharedStates.TriggerDisabledState.OnVRInputPrimaryClick` | `public override void OnVRInputPrimaryClick(VRInput vrInput)` |
| 0.73 | `SchellGames.Spectre.Assets.Scripts.Interactables.SharedStates.TriggerEnabledState.OnVRInputPrimaryClick` | `public override void OnVRInputPrimaryClick(VRInput vrInput)` |
| 0.73 | `SchellGames.Spectre.Assets.Scripts.Interactables.SharedStates.TriggerOnceState.OnVRInputPrimaryClick` | `public override void OnVRInputPrimaryClick(VRInput vrInput)` |
| 0.73 | `SchellGames.Spectre.Assets.Scripts.Interactables.WindowLevel.BunsenBurner.BunsenBurnerState.OnVRInputPrimaryClick` | `public override void OnVRInputPrimaryClick(VRInput vrInput)` |
| 0.73 | `SchellGames.UGUIFramework.UGUIRadioButton.OnPointerClick` | `public override void OnPointerClick(PointerEventData eventData)` |
| 0.72 | `MoviePlayerSampleControls.OnPlayPauseClicked` | `private void OnPlayPauseClicked()` |
| 0.72 | `RootMotion.Demos.PickUp2Handed.OnPause` | `private void OnPause(FullBodyBipedEffector effectorType, InteractionObject interactionObject)` |
| 0.72 | `SG.Core.NotifyMenu.NotifyMenuWindow` | `private void NotifyMenuWindow(bool expanded, Rect innerRect)` |
| 0.72 | `SteamVR_Teleporter.DoClick` | `private void DoClick(object sender, ClickedEventArgs e)` |
| 0.72 | `Valve.VR.InteractionSystem.UIElement.OnButtonClick` | `private void OnButtonClick()` |
| 0.70 | `MoviePlayerSample.Pause` | `public void Pause()` |
| 0.70 | `OVR.SoundEmitter.Pause` | `public void Pause()` |
| 0.70 | `RootMotion.FinalIK.InteractionSystem.PauseAll` | `public void PauseAll()` |
| 0.70 | `SG.Core.NotifyHelper.ToggleMenu` | `public void ToggleMenu()` |
| 0.70 | `SchellGames.Spectre.Assets.Scripts.Framework.Audio.GameSoundSource.PauseSound` | `public void PauseSound()` |
| 0.70 | `SchellGames.Spectre.Assets.Scripts.Framework.Audio.GameSoundSource.UnPauseSound` | `public void UnPauseSound()` |
| 0.70 | `SchellGames.Spectre.Assets.Scripts.InputManagement.VRRig.PauseConnectionDetection` | `public void PauseConnectionDetection()` |
| 0.70 | `SteamVR_Menu.HideMenu` | `public void HideMenu()` |
| 0.70 | `SteamVR_Menu.ShowMenu` | `public void ShowMenu()` |
| 0.70 | `Valve.VR.InteractionSystem.SoundPlayOneshot.Pause` | `public void Pause()` |
| 0.70 | `Valve.VR.InteractionSystem.SoundPlayOneshot.UnPause` | `public void UnPause()` |
| 0.68 | `TMPro.TMP_ScrollbarEventHandler.OnPointerClick` | `public void OnPointerClick(PointerEventData eventData)` |
| 0.68 | `UnityEngine.EventSystems.EventTrigger.OnPointerClick` | `public virtual void OnPointerClick(PointerEventData eventData)` |
| 0.67 | `SG.DebugConsole.UGUI.CommandBarButton.OnClick` | `private void OnClick()` |
| 0.67 | `SG.DebugConsole.UGUI.ConsoleHistoryButton.OnClick` | `private void OnClick()` |
| 0.67 | `Valve.VR.InteractionSystem.CircularDrive.OnHandHoverBegin` | `private void OnHandHoverBegin(Hand hand)` |
| 0.67 | `Valve.VR.InteractionSystem.CircularDrive.OnHandHoverEnd` | `private void OnHandHoverEnd(Hand hand)` |
| 0.67 | `Valve.VR.InteractionSystem.ComplexThrowable.OnHandHoverBegin` | `private void OnHandHoverBegin(Hand hand)` |
| 0.67 | `Valve.VR.InteractionSystem.ComplexThrowable.OnHandHoverEnd` | `private void OnHandHoverEnd(Hand hand)` |
| 0.67 | `Valve.VR.InteractionSystem.ControllerHoverHighlight.OnParentHandHoverBegin` | `private void OnParentHandHoverBegin(Interactable other)` |
| 0.67 | `Valve.VR.InteractionSystem.ControllerHoverHighlight.OnParentHandHoverEnd` | `private void OnParentHandHoverEnd(Interactable other)` |
| 0.67 | `Valve.VR.InteractionSystem.HapticRack.OnHandHoverBegin` | `private void OnHandHoverBegin(Hand hand)` |
| 0.67 | `Valve.VR.InteractionSystem.HapticRack.OnHandHoverEnd` | `private void OnHandHoverEnd(Hand hand)` |
| 0.67 | `Valve.VR.InteractionSystem.InteractableExample.OnHandHoverBegin` | `private void OnHandHoverBegin(Hand hand)` |
| 0.67 | `Valve.VR.InteractionSystem.InteractableExample.OnHandHoverEnd` | `private void OnHandHoverEnd(Hand hand)` |
| 0.67 | `Valve.VR.InteractionSystem.InteractableHoverEvents.OnHandHoverBegin` | `private void OnHandHoverBegin()` |
| 0.67 | `Valve.VR.InteractionSystem.InteractableHoverEvents.OnHandHoverEnd` | `private void OnHandHoverEnd()` |
| 0.67 | `Valve.VR.InteractionSystem.ItemPackageSpawner.OnHandHoverBegin` | `private void OnHandHoverBegin(Hand hand)` |
| 0.67 | `Valve.VR.InteractionSystem.ItemPackageSpawner.OnHandHoverEnd` | `private void OnHandHoverEnd(Hand hand)` |
| 0.67 | `Valve.VR.InteractionSystem.Throwable.OnHandHoverBegin` | `protected virtual void OnHandHoverBegin(Hand hand)` |
| 0.67 | `Valve.VR.InteractionSystem.Throwable.OnHandHoverEnd` | `protected virtual void OnHandHoverEnd(Hand hand)` |
| 0.67 | `Valve.VR.InteractionSystem.UIElement.OnHandHoverBegin` | `private void OnHandHoverBegin(Hand hand)` |
| 0.67 | `Valve.VR.InteractionSystem.UIElement.OnHandHoverEnd` | `private void OnHandHoverEnd(Hand hand)` |
| 0.65 | `HoloToolkit.Unity.InputModule.MotionControllerInfo.AnimateMenu` | `public void AnimateMenu(bool isMenuPressed)` |
| 0.65 | `RootMotion.FinalIK.InteractionSystem.PauseInteraction` | `public bool PauseInteraction(FullBodyBipedEffector effectorType)` |
| ... | 137 more | |

