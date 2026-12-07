<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f2y5ulbap.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="f2y5ulbap"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:pencil-with-line" {...props}></Icon>
