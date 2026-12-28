<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dxpgh9bda.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dxpgh9bda"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:stroke-line-join-miter" {...props}></Icon>
