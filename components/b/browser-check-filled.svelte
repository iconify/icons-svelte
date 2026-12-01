<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rt0_ebqjf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rt0_ebqjf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:browser-check-filled" {...props}></Icon>
