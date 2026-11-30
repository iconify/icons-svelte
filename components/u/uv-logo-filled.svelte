<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pzwf-rbcy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pzwf-rbcy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:uv-logo-filled" {...props}></Icon>
