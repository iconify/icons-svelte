<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q96m5-bia.css';
import '../../css/s/syh4mcczy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q96m5-bia"/><path clip-rule="evenodd" class="syh4mcczy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:wardrobe-filled" {...props}></Icon>
