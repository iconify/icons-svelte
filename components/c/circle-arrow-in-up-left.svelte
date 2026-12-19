<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tg8c0o6ml.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tg8c0o6ml"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-arrow-in-up-left" {...props}></Icon>
