<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b788xw1mu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b788xw1mu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:road" {...props}></Icon>
