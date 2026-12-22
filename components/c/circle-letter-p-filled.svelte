<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tu-yry1nz.css';
import '../../css/l/lorzwl_tq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tu-yry1nz"/><path clip-rule="evenodd" class="lorzwl_tq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:circle-letter-p-filled" {...props}></Icon>
