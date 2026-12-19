<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nccq71bns.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nccq71bns"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:headphone-twotone" {...props}></Icon>
