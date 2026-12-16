<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jzwy7wbqy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jzwy7wbqy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:folder-archive-gloss" {...props}></Icon>
