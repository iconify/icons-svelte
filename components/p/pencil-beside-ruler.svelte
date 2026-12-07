<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rc89x6b4n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="rc89x6b4n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:pencil-beside-ruler" {...props}></Icon>
