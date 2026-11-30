<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n2dhr9aus.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n2dhr9aus"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:sanic-logo-filled" {...props}></Icon>
