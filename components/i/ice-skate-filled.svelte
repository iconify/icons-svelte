<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rjn4x-40w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="rjn4x-40w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:ice-skate-filled" {...props}></Icon>
