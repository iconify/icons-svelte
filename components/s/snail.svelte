<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/gak_orf9g.css';
import '../../css/w/wvshffb1c.css';
import '../../css/q/qinp7gpoh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="gak_orf9g"/><path class="wvshffb1c"/><path class="qinp7gpoh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:snail" {...props}></Icon>
