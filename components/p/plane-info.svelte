<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/ddsfyjbao.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ddsfyjbao"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:plane-info" {...props}></Icon>
