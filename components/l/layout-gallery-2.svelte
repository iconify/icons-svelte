<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rv5cq4ywi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rv5cq4ywi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-gallery-2" {...props}></Icon>
