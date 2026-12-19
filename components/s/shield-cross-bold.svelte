<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rxx7m6b1a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rxx7m6b1a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:shield-cross-bold" {...props}></Icon>
