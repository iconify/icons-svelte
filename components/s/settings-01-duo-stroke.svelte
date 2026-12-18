<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s0xwi_tfl.css';
import '../../css/g/ggah5onun.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s0xwi_tfl"/><path class="ggah5onun"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:settings-01-duo-stroke" {...props}></Icon>
