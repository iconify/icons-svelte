<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ioht6eadn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ioht6eadn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:text-auto-height" {...props}></Icon>
