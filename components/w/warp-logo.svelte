<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vyx97_d9a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vyx97_d9a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:warp-logo" {...props}></Icon>
