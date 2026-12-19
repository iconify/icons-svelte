<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hpgl-obuw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hpgl-obuw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:album-disc" {...props}></Icon>
