<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bdcoz9mee.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="bdcoz9mee"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:vase" {...props}></Icon>
