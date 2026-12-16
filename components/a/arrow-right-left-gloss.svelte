<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b00g_2btr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b00g_2btr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:arrow-right-left-gloss" {...props}></Icon>
