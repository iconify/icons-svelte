<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dq6vrsc3l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dq6vrsc3l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:outlet-type-g-solid" {...props}></Icon>
