<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/f9wvr8_rl.css';
import '../../css/z/zgr9jebxr.css';
import '../../css/h/hcfwadbfm.css';
import '../../css/n/nsz_hisoh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="f9wvr8_rl"/><circle class="zgr9jebxr"/><path class="hcfwadbfm"/><line x1="7.75" x2="13.34" y1="12.5" y2="14.29"/><circle class="nsz_hisoh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:horse-carriage" {...props}></Icon>
