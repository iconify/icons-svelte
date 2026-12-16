<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bo8h47brl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bo8h47brl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:folder-kanban-solid" {...props}></Icon>
