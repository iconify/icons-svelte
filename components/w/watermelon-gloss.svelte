<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/ware4nbvx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ware4nbvx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:watermelon-gloss" {...props}></Icon>
