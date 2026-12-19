<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ow1dymmsg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ow1dymmsg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:menu-bold" {...props}></Icon>
