<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vt8ovdbwy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vt8ovdbwy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:video-circle-bold" {...props}></Icon>
