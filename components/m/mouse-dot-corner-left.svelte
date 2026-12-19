<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/muis5nm3f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="muis5nm3f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:mouse-dot-corner-left" {...props}></Icon>
