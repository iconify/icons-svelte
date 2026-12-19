<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xp73k1bjo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xp73k1bjo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:monitor-smartphone" {...props}></Icon>
