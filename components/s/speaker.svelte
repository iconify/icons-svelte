<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xsy1t8r1z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xsy1t8r1z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:speaker" {...props}></Icon>
