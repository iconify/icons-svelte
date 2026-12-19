<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l4773bbkh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l4773bbkh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:earth-cursor" {...props}></Icon>
