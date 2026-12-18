<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hsnaqvbxv.css';
import '../../css/j/j05ziqbbn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hsnaqvbxv"/><path class="j05ziqbbn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:airplane-contrast" {...props}></Icon>
