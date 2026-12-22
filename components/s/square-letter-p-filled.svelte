<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tu-yry1nz.css';
import '../../css/s/s00uwo3lk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tu-yry1nz"/><path clip-rule="evenodd" class="s00uwo3lk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:square-letter-p-filled" {...props}></Icon>
