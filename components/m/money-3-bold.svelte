<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l54w2iqcr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l54w2iqcr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:money-3-bold" {...props}></Icon>
