<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yaafaxbhg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yaafaxbhg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:logo" {...props}></Icon>
