<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lidtm5bjt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="lidtm5bjt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:peace-sign" {...props}></Icon>
