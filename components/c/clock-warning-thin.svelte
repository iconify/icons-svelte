<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/th1cvgb9x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="th1cvgb9x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:clock-warning-thin" {...props}></Icon>
