<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/monnteryg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="monnteryg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chevron-down-line" {...props}></Icon>
