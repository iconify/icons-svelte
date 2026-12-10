<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/at764bcrp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="at764bcrp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:guitar-electric" {...props}></Icon>
