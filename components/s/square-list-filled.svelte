<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qgpm27b8h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="qgpm27b8h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:square-list-filled" {...props}></Icon>
