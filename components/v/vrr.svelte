<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dv_s_ycxf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dv_s_ycxf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg:vrr" {...props}></Icon>
