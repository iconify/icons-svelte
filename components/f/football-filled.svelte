<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mt70r0aoq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mt70r0aoq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:football-filled" {...props}></Icon>
