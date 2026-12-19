<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g-bo470yh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g-bo470yh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:laptop-2" {...props}></Icon>
