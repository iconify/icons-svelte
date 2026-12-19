<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m3i9crb0v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m3i9crb0v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-corner-u-up-left" {...props}></Icon>
