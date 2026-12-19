<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/afd-7jrnn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="afd-7jrnn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:gamepad-tall" {...props}></Icon>
