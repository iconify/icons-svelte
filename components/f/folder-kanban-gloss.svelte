<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pdf6qsb9b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pdf6qsb9b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:folder-kanban-gloss" {...props}></Icon>
