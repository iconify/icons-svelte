<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fwdoxtbes.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fwdoxtbes"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:emoji-happy-bold" {...props}></Icon>
