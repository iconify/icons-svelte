<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rt06tnbkz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rt06tnbkz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-corner-u-down-left" {...props}></Icon>
