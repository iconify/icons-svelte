<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/otxocxbhy.css';
import '../../css/i/ivabj7jhk.css';
import '../../css/r/rzztwf_zz.css';
import '../../css/m/m8yn2mbzr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="otxocxbhy"/><path class="ivabj7jhk"/><path class="rzztwf_zz"/><path class="m8yn2mbzr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:airdrop-twotone" {...props}></Icon>
