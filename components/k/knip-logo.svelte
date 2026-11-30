<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pynnjt47a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pynnjt47a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:knip-logo" {...props}></Icon>
