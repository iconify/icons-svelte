<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dd_6u9bgj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dd_6u9bgj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:object-storage" {...props}></Icon>
