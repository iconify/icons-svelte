<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xyf-2wb9f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xyf-2wb9f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:svelte-solid" {...props}></Icon>
