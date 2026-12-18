<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y9tr6bcfx.css';
import '../../css/v/vsk0alb7r.css';
import '../../css/l/lw_wcd47w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="y9tr6bcfx"><path class="vsk0alb7r"/><path transform="matrix(.52 0 0 .52 5.76 5.76)" class="lw_wcd47w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:circle-chevron-right" {...props}></Icon>
