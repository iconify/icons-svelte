<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zxnluabzc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zxnluabzc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:monitor-code" {...props}></Icon>
