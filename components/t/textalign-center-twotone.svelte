<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/kaneucc_s.css';
import '../../css/k/kd6fwzeep.css';
import '../../css/x/xcja4qb9i.css';
import '../../css/z/z5r515bkv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="kaneucc_s"/><path class="kd6fwzeep"/><path class="xcja4qb9i"/><path class="z5r515bkv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:textalign-center-twotone" {...props}></Icon>
