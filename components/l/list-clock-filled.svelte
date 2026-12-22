<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cud023o3i.css';
import '../../css/h/h76-i1bxp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="cud023o3i"/><path class="h76-i1bxp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:list-clock-filled" {...props}></Icon>
