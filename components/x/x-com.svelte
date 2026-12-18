<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gek_vbcda.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gek_vbcda"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:x-com" {...props}></Icon>
