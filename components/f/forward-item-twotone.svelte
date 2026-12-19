<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/ly5-os_2r.css';
import '../../css/j/jess_dncc.css';
import '../../css/s/skad7fb9c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ly5-os_2r"/><path class="jess_dncc"/><path class="skad7fb9c"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:forward-item-twotone" {...props}></Icon>
