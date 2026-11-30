<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dc-tqjb8b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="dc-tqjb8b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:square-text-align-bottom-right-filled" {...props}></Icon>
