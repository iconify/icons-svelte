<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x2k1fdbyx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x2k1fdbyx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-audio" {...props}></Icon>
