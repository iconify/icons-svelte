<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/k/kcgar2bmj.css';
import '../../css/c/cpcnp2b9c.css';
import '../../css/q/qjjdblbts.css';
import '../../css/h/hre1_1b1a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="kcgar2bmj"/><path class="cpcnp2b9c"/><path class="qjjdblbts"/><path class="hre1_1b1a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:wallet-3-outline" {...props}></Icon>
