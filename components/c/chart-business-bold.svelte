<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/ni3bv5bwz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ni3bv5bwz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:chart-business-bold" {...props}></Icon>
