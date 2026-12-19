<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/uqaf1ibwn.css';
import '../../css/c/clndewbrl.css';
import '../../css/b/b4jl2ebaz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="uqaf1ibwn"/><path class="clndewbrl"/><path class="b4jl2ebaz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:triangle-broken" {...props}></Icon>
