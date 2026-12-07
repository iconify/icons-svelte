<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ih_isfb8w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ih_isfb8w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:hands-folded-filled" {...props}></Icon>
