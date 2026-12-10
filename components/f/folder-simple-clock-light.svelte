<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qyiy5iyff.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="qyiy5iyff"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:folder-simple-clock-light" {...props}></Icon>
