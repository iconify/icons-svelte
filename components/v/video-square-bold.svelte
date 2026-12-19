<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vewk2n-xo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vewk2n-xo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:video-square-bold" {...props}></Icon>
