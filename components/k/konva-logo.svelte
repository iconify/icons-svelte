<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rga8anbpk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rga8anbpk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:konva-logo" {...props}></Icon>
