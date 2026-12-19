<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wifqw30yv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wifqw30yv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:bezier-ease-in-out" {...props}></Icon>
