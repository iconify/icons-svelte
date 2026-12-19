<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/klpatrehb.css';
import '../../css/t/t-007b-3c.css';
import '../../css/n/nuft6k_mb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="klpatrehb"/><path class="t-007b-3c"/><path class="nuft6k_mb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:receipt" {...props}></Icon>
