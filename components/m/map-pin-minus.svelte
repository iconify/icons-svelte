<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ioyns_83d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ioyns_83d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:map-pin-minus" {...props}></Icon>
