<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n88jdizcl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n88jdizcl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:flag-bold" {...props}></Icon>
