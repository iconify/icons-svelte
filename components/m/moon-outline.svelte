<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p28vembjk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p28vembjk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:moon-outline" {...props}></Icon>
