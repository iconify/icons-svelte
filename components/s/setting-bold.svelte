<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pcoi37b9z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pcoi37b9z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:setting-bold" {...props}></Icon>
