<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/amdur6b9s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="amdur6b9s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:3-circles-connect" {...props}></Icon>
