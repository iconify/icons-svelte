<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x-e95-b1k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x-e95-b1k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:server-link" {...props}></Icon>
