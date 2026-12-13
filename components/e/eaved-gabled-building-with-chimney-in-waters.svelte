<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oz07bp22l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="oz07bp22l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:eaved-gabled-building-with-chimney-in-waters" {...props}></Icon>
