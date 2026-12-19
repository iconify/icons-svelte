<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mpfklxzej.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mpfklxzej"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rectangle-image-2-plus" {...props}></Icon>
