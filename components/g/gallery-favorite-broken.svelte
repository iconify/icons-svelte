<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/z/zjq7qj9jz.css';
import '../../css/t/t0ci6tboq.css';
import '../../css/a/ayz9frbon.css';
import '../../css/m/mydt7cn4c.css';
import '../../css/g/gjl19fbpb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zjq7qj9jz"/><path class="t0ci6tboq"/><path class="ayz9frbon"/><path class="mydt7cn4c"/><path class="gjl19fbpb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:gallery-favorite-broken" {...props}></Icon>
