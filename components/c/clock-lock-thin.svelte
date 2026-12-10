<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ezc3vbq_c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="ezc3vbq_c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:clock-lock-thin" {...props}></Icon>
