<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jtixnbbza.css';
import '../../css/d/dnossusjh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jtixnbbza"/><path class="dnossusjh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:user-round-star-filled" {...props}></Icon>
