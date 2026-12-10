<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mmq8mq9bl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="mmq8mq9bl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:clock-x" {...props}></Icon>
