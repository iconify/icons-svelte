<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bl_upfbnr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bl_upfbnr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:paas" {...props}></Icon>
