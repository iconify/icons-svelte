<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/slcuu8bfh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="slcuu8bfh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:align-horiz-distribute-end" {...props}></Icon>
