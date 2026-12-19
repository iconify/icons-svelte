<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/av1mecckt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="av1mecckt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:align-vert-distribute-start" {...props}></Icon>
