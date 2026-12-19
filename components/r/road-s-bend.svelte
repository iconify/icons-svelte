<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/slwi2fbys.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="slwi2fbys"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:road-s-bend" {...props}></Icon>
