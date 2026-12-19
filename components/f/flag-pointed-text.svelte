<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mpx80okrx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mpx80okrx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:flag-pointed-text" {...props}></Icon>
