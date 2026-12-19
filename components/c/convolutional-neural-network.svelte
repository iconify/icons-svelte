<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l1rvn7bdi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l1rvn7bdi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:convolutional-neural-network" {...props}></Icon>
