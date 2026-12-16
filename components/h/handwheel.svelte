<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p54v12bco.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="p54v12bco"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:handwheel" {...props}></Icon>
