<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/xl8yw1b3p.css';
import '../../css/n/n4kvwgnll.css';
import '../../css/c/cxv88q8eh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xl8yw1b3p"/><path class="n4kvwgnll"/><path class="cxv88q8eh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:backward-item-twotone" {...props}></Icon>
