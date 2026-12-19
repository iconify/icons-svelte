<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l-a72e5ej.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l-a72e5ej"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:map-pin-plus" {...props}></Icon>
