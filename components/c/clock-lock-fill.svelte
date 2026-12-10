<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/trpuzfb5b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="trpuzfb5b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:clock-lock-fill" {...props}></Icon>
