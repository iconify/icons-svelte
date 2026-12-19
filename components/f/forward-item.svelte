<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/ly5-os_2r.css';
import '../../css/g/gp_6r3pkm.css';
import '../../css/c/c6y022u1m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ly5-os_2r"/><path class="gp_6r3pkm"/><path class="c6y022u1m"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:forward-item" {...props}></Icon>
