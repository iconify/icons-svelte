<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ibxc2vb6d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ibxc2vb6d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-image-arrow-left" {...props}></Icon>
