<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ezxcxrbyz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="ezxcxrbyz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:opennutrition-dark" {...props}></Icon>
