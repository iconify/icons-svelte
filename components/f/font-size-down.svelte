<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yhz0kgb0j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yhz0kgb0j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:font-size-down" {...props}></Icon>
