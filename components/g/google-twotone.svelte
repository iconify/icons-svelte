<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v0_j0cbqg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v0_j0cbqg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:google-twotone" {...props}></Icon>
