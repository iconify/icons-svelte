<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/j6u0hp_mo.css';
import '../../css/f/fluf7fb9x.css';
import '../../css/y/yi7wlb5cx.css';
import '../../css/j/j1h7dtbmp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="j6u0hp_mo"/><path class="fluf7fb9x"/><path class="yi7wlb5cx"/><path class="j1h7dtbmp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:book-2-twotone" {...props}></Icon>
