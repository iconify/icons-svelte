<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rltj6ebhv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rltj6ebhv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:celsius-cel-bold" {...props}></Icon>
