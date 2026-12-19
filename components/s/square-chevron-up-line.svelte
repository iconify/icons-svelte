<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f0m8zwbar.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f0m8zwbar"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-chevron-up-line" {...props}></Icon>
