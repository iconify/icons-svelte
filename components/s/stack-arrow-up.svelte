<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gm8y2vbvi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gm8y2vbvi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:stack-arrow-up" {...props}></Icon>
