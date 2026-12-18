<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o8lji-b6x.css';
import '../../css/c/ce_xqmfrz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o8lji-b6x"/><path class="ce_xqmfrz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:smart-contract-contrast" {...props}></Icon>
