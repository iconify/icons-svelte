<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l0gvh2bft.css';
import '../../css/c/cuipfccnq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l0gvh2bft"/><path class="cuipfccnq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:whatsapp-duo-solid" {...props}></Icon>
