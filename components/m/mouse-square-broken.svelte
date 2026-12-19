<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/bhw7iybis.css';
import '../../css/q/qapithofq.css';
import '../../css/h/hagf1_bsa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bhw7iybis"/><path class="qapithofq"/><path class="hagf1_bsa"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:mouse-square-broken" {...props}></Icon>
