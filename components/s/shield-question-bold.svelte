<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sy0swybqs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="sy0swybqs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:shield-question-bold" {...props}></Icon>
