<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oo908rbjo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oo908rbjo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:stairs-arrow-down-left" {...props}></Icon>
