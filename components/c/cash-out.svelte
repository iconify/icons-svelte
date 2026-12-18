<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/edjv6vb5r.css';
import '../../css/m/mmysfpbgj.css';
import '../../css/b/bskiqbbud.css';
import '../../css/v/vz3a3-bkk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="edjv6vb5r"/><path class="mmysfpbgj"/><path class="bskiqbbud"/><path class="vz3a3-bkk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:cash-out" {...props}></Icon>
