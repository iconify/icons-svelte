<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/dpgj43pgm.css';
import '../../css/b/bv0a3_a2t.css';
import '../../css/x/xltv5l6oc.css';
import '../../css/a/arfq5cg_l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="dpgj43pgm"/><path class="bv0a3_a2t"/><path class="xltv5l6oc"/><path class="arfq5cg_l"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:profile-2user-twotone" {...props}></Icon>
