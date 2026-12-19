<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dz13lcdwl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dz13lcdwl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-chevron-double-down-right" {...props}></Icon>
