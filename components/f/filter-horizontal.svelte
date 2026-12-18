<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/imcxe4byz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="imcxe4byz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:filter-horizontal" {...props}></Icon>
