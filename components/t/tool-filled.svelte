<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hd5k8tzkd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hd5k8tzkd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:tool-filled" {...props}></Icon>
