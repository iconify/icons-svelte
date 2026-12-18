<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y9tr6bcfx.css';
import '../../css/k/kmnr8jx4o.css';
import '../../css/s/sn50avbau.css';
import '../../css/g/gcfh-bjar.css';
import '../../css/l/lq0cj6bcf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="y9tr6bcfx"><circle class="kmnr8jx4o"/><path class="sn50avbau"/><path class="gcfh-bjar"/><path class="lq0cj6bcf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:bowling" {...props}></Icon>
