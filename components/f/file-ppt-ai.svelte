<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wugzz1lqs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wugzz1lqs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-ppt-ai" {...props}></Icon>
