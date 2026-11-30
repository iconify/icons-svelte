<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/gss4jmb-l.css';
import '../../css/h/h01re3bap.css';
import '../../css/b/b3ltdsnmg.css';
import '../../css/d/dxymttntu.css';
import '../../css/f/fwgmdib4c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="gss4jmb-l"/><path class="h01re3bap"/><path class="b3ltdsnmg"/><path class="dxymttntu"/><path class="fwgmdib4c"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:align-horizontal-justify-start-filled" {...props}></Icon>
