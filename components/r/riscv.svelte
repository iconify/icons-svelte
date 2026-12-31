<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vf-y34ueg.css';
import '../../css/q/qlty2hjpv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="vf-y34ueg"/><path class="qlty2hjpv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:riscv" {...props}></Icon>
