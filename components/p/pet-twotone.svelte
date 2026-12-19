<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/wrn231b_g.css';
import '../../css/e/ehhk81bsp.css';
import '../../css/t/tj_25abfb.css';
import '../../css/q/qtbwgnbxs.css';
import '../../css/b/br15trb9d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="wrn231b_g"/><path class="ehhk81bsp"/><path class="tj_25abfb"/><path class="qtbwgnbxs"/><path class="br15trb9d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:pet-twotone" {...props}></Icon>
