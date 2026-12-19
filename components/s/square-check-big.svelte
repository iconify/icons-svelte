<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tmq0xv8un.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tmq0xv8un"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-check-big" {...props}></Icon>
