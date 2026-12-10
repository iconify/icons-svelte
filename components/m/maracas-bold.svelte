<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lfdpl5t9g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="lfdpl5t9g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:maracas-bold" {...props}></Icon>
