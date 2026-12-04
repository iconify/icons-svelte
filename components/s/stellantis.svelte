<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d62rfr6qe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":1180.5,"height":250};
const content = `<path class="d62rfr6qe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:stellantis" {...props}></Icon>
