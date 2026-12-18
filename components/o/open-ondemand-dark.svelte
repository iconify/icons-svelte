<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jfr4_ybyr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="jfr4_ybyr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:open-ondemand-dark" {...props}></Icon>
