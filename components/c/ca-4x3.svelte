<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mcv9-ibkg.css';
import '../../css/i/id927zb3e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="mcv9-ibkg"/><path class="id927zb3e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:ca-4x3" {...props}></Icon>
