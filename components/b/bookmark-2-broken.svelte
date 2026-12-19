<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/unfvwdbgz.css';
import '../../css/p/pukyptemi.css';
import '../../css/p/peeybkbwv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="unfvwdbgz"/><path class="pukyptemi"/><path class="peeybkbwv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:bookmark-2-broken" {...props}></Icon>
