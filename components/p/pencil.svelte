<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mh6cjhbsl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="mh6cjhbsl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:pencil" {...props}></Icon>
