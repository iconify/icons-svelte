<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/q/q9ehcrb4a.css';
import '../../css/l/l8-zwrtvm.css';
import '../../css/w/w_gzu9bub.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="q9ehcrb4a"/><path class="l8-zwrtvm"/><path class="w_gzu9bub"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:clipboard-tick" {...props}></Icon>
