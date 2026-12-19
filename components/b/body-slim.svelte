<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/seg61ehoz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="seg61ehoz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:body-slim" {...props}></Icon>
