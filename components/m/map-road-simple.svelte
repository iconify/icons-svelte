<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bphw0abab.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bphw0abab"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:map-road-simple" {...props}></Icon>
