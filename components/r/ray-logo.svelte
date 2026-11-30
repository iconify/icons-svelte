<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/spw16m3ro.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="spw16m3ro"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:ray-logo" {...props}></Icon>
