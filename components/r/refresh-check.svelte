<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/c9_0_lq5t.css';
import '../../css/y/y49yrbbtf.css';
import '../../css/e/ezp1t-boy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="c9_0_lq5t"/><path class="y49yrbbtf"/><path class="ezp1t-boy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:refresh-check" {...props}></Icon>
