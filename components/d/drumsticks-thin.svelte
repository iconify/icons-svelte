<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/awofk4bkm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="awofk4bkm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:drumsticks-thin" {...props}></Icon>
