<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ud6rayb-f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="ud6rayb-f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:violin-fill" {...props}></Icon>
