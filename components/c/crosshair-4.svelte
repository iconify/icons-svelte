<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xp20fx47f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xp20fx47f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:crosshair-4" {...props}></Icon>
