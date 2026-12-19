<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oly64d57t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oly64d57t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-euro" {...props}></Icon>
